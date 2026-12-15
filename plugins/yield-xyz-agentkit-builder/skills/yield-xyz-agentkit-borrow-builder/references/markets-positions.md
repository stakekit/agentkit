# Markets and Positions

How markets are modeled, how to read a user's risk on each market type, and what the
position endpoints return. Confirm field names against `https://borrow.yield.xyz/docs.json`.

---

## Market Types

A market is one loan token with its accepted collateral, on one network, in one
integration. `type` is one of two values:

| `type` | Integrations | Collateral | Risk scope |
|---|---|---|---|
| `pool` | `aave-borrow`, `sparklend-borrow` | Every eligible asset in the pool, listed in `collateralTokens[]`. One Aave market per loan token. | The whole account: all collateral backs all debt. |
| `isolated` | `morpho-blue-borrow`, `lista-borrow` | Exactly one entry in `collateralTokens[]`. One market per collateral and loan token pair. | That market only. |

Write code that branches on `market.type` (or on the integration) rather than on protocol
names, so pool and isolated markets each get the right fields.

## Market Fields

| Field | Notes |
|---|---|
| `id` | The `marketId` for every action. Opaque: the format differs by integration, and isolated ids carry an on-chain market key. Always take it from the API. |
| `integrationId`, `network`, `type`, `poolAddress` | Where the market lives. |
| `loanToken` | `address`, `symbol`, `name`, `decimals`, and `logoURI` when available. |
| `collateralTokens[]` | Each with `token`, `priceUsd`, `maxLtv`, `liquidationThreshold`, `liquidationPenalty` and `supplyRate`. |
| `borrowRate`, `utilizationRate`, `loanTokenPriceUsd` | Decimal strings. `"0.0567"` is 5.67%. |
| `totalSupply`, `totalBorrow`, `availableLiquidity` | Human-readable token units, each with a `...Raw` twin in base units. |
| `isBorrowEnabled` | Check it, and `availableLiquidity`, before offering a market for new borrows. |
| `minLoan` | Minimum outstanding debt in loan-token units, or `null`. Only Lista sets it. |
| Fee fields | `supplyCollateralFeeBps`, `feeWrapperAddress`, `originationFeeBps`, `originationFeeWrapperAddress`. See [`fees.md`](./fees.md). |

Every rate, LTV, threshold and penalty is a decimal string, not a percentage. Market data
can lag the chain by a few minutes; the action endpoints read live state when they build
transactions.

Rates move with utilization. `maxLtv` is the most a user can borrow against a collateral.
`liquidationThreshold` is the LTV at which the position can be liquidated. It is at or
above `maxLtv`; on Morpho Blue the two are equal, so a borrow at `maxLtv` is already at the
liquidation line. `liquidationPenalty` is the share of seized collateral liquidators
receive. On pool markets supplied collateral earns `supplyRate`. Ignore
`collateralTokens[].supplyRate` on isolated markets; on Morpho Blue it is the lenders'
supply APY, not a yield on collateral.

## Enabled Markets vs. All Markets

- `GET /v1/markets` defaults to `scope=enabled`: the project's default market list, which
  the Yield.xyz team (hello@yield.xyz) sets. With none enabled yet, it returns an empty
  list (`total: 0`), not an error.
- `scope=all` returns every market the API supports. Use it to browse and to pick the ids
  to have enabled (through the Yield.xyz team).
- **Enabling a market only changes what the list returns. It does not gate actions.**
  `POST /v1/actions` accepts any active market. If the product must restrict users to
  certain markets, enforce that in your own UI and backend.
- `GET /v1/markets/{marketId}` returns `404` for an unknown or inactive market.

There is no server-side filter by token. Fetch pages and filter on your side, matching
`loanToken.address` rather than the symbol, because symbols repeat across tokens (USDC,
USDbC, USDC.e):

```typescript
import type { BorrowApi } from "./borrow-api";

type Market = {
  id: string;
  type: "pool" | "isolated";
  loanToken: { symbol: string; address: string; decimals: number };
  collateralTokens: { token: { symbol: string; address: string }; maxLtv: string }[];
  borrowRate: string;
  availableLiquidity: string;
  isBorrowEnabled: boolean;
  minLoan: string | null;
};
type Page<T> = { items: T[]; total: number; offset: number; limit: number };

/** Markets that lend `loanTokenAddress`. Match the address: symbols repeat (USDC, USDbC, USDC.e). */
export async function findMarkets(
  api: BorrowApi,
  integrationId: string,
  network: string,
  loanTokenAddress: string,
  scope: "enabled" | "all" = "enabled",
): Promise<Market[]> {
  const found: Market[] = [];
  for (let offset = 0; ; offset += 100) {
    const params = new URLSearchParams({ integrationId, network, scope, offset: `${offset}`, limit: "100" });
    const page = await api<Page<Market>>(`/markets?${params}`);
    found.push(
      ...page.items.filter(
        (m) => m.loanToken.address.toLowerCase() === loanTokenAddress.toLowerCase() && m.isBorrowEnabled,
      ),
    );
    if (page.items.length === 0 || offset + page.limit >= page.total) return found;
  }
}
```

For a user-facing list, page with `offset`/`limit` in the UI instead of loading every page.
Markets change slowly, so caching the list for a few minutes on your side is reasonable.

---

## Positions

`GET /v1/positions?integrationId=<id>&network=<network>&address=<0x…>`. All three
parameters are required, and one call covers one integration on one network. To show a
user's full borrow portfolio, call it once per integration and network the product
supports.

Top-level fields: `address`, `integrationId`, `network`, `totalSuppliedUsd`,
`totalCollateralUsd`, `totalBorrowedUsd`, `netWorthUsd`, `healthFactor`, `currentLtv`,
`maxLtv`, `liquidationThreshold`, `availableToBorrowUsd`, `netApy`, `supplyBalances[]` and
`debtBalances[]`.

- `supplyBalances[]`: `marketId`, `tokenAddress`, `tokenSymbol`, `balance`, `balanceRaw`,
  `balanceUsd`, `apy`, `isCollateral`, `positionState` (isolated only) and
  `pendingActions[]`.
- `debtBalances[]`: `marketId`, `tokenAddress`, `tokenSymbol`, `balance`, `balanceRaw`,
  `balanceUsd`, `apy` and `pendingActions[]`.

Balance `apy` and the top-level `netApy` are decimals, like every other rate: `"0.0312"` is
3.12%.

On pool markets, risk is account-wide. Supply rows carry the supplied token's market id
and debt rows the loan token's, so don't group collateral and debt by `marketId`. On
isolated markets, a supply row and a debt row with the same `marketId` belong to one
position.

### Health Factor

`healthFactor = Σ(collateralUsd × liquidationThreshold) / totalBorrowedUsd`. Above 1 the
position is safe; below 1 it can be liquidated. Health factors are `null` when there is no
debt. Warn users well before 1 (the widget turns amber at 1.1).

### Reading Risk on Pool vs. Isolated Markets

| | Pool (`aave-borrow`, `sparklend-borrow`) | Isolated (`morpho-blue-borrow`, `lista-borrow`) |
|---|---|---|
| Health factor | top-level `healthFactor` | `supplyBalances[].positionState.healthFactor` per market |
| Borrow headroom | top-level `availableToBorrowUsd` | `supplyBalances[].positionState.availableToBorrowUsd` |
| Current LTV, threshold | top-level `currentLtv`, `liquidationThreshold` (blended, includes e-mode) | `positionState.currentLtv`, `positionState.liquidationThreshold` |
| `positionState` | absent | present on each supply balance |

On isolated markets the top-level `healthFactor` and `availableToBorrowUsd` are
always `null`, and the top-level `maxLtv` and `liquidationThreshold` are a roll-up across
markets that must not be used to size one market. Code that reads only the top-level
fields silently shows nothing on Morpho Blue and Lista.

```typescript
type PositionState = {
  currentLtv: string;
  liquidationThreshold: string;
  healthFactor: string | null;
  availableToBorrowUsd: string;
};
type SupplyBalance = { marketId: string; tokenSymbol: string; balance: string; positionState?: PositionState };
type Position = {
  healthFactor: string | null;
  currentLtv: string;
  liquidationThreshold: string;
  availableToBorrowUsd: string | null;
  supplyBalances: SupplyBalance[];
};

/** One risk row per market on isolated integrations, one for the account on pool ones. */
export function riskRows(position: Position) {
  const isolated = position.supplyBalances.filter((b) => b.positionState !== undefined);
  if (isolated.length > 0) {
    return isolated.map((b) => ({ marketId: b.marketId, ...b.positionState! }));
  }
  return [{
    marketId: null,
    currentLtv: position.currentLtv,
    liquidationThreshold: position.liquidationThreshold,
    healthFactor: position.healthFactor,
    availableToBorrowUsd: position.availableToBorrowUsd,
  }];
}
```

### Which Markets Appear

- **Pool integrations** return the account's full state on that network, including
  positions opened outside the Borrow API.
- **Isolated integrations** return only the markets the address has used through the
  Borrow API. A Morpho Blue or Lista position the address opened elsewhere does not
  appear. With no history, the response is an empty position with zero totals.

### Pending Actions

Each balance carries `pendingActions[]`, each `{ type, label, args }`. `type` is the value
to send as `action` in `POST /v1/actions`, and `args` comes pre-filled with `marketId` and
whatever else the API knows. Use them to build buttons, and treat `args` as a starting
point:

| | Supply row | Debt row |
|---|---|---|
| Pool (`aave-borrow`, `sparklend-borrow`) | `withdraw`, and `enableCollateral` or `disableCollateral` | `repay` with `repayAll: true` |
| Isolated (`morpho-blue-borrow`, `lista-borrow`) | `borrow`, `withdraw` | `repay` with `repayAll: true`, `supply` |

- Pool markets offer no borrow entry. Build a borrow from the loan token's market.
- The isolated `borrow` and `supply` entries carry only `marketId`, so add the amount the
  user enters.
- `withdraw` carries the full balance as `amountRaw`. For a partial withdraw, replace it
  with `amount` (the API rejects both together).
- Pass the result through simulate before building the action, so the user sees the
  predicted health factor.

### Freshness

Positions are cached for about 30 seconds. Reads are live for 30 minutes after the address
creates or submits an action on that integration and network, so polling an idle customer
faster than every 30 seconds gains nothing. After an action reaches `SUCCESS`, read
positions again to show the new balances.

---

## Native Token Collateral

Collateral such as ETH or BNB is handled differently per integration. Show and check the
balance the integration actually spends:

| Integration | How native collateral works | Balance to show and check |
|---|---|---|
| `aave-borrow`, `sparklend-borrow` | The collateral is the ERC-20 wrapped token (WETH). There is no `WRAP` and no balance check: a failed gas estimate falls back to a fixed gas limit, so an under-funded `SUPPLY` reverts on-chain and costs gas. | The WETH balance. Check it before building, and wrap in your own app if needed. |
| `morpho-blue-borrow` | A `WRAP` covers only the shortfall (`amount − WETH balance`) from native ETH. The API returns `412` if native ETH cannot cover that plus gas. | WETH plus native ETH, with gas kept aside. |
| `lista-borrow` | Native-provider markets take the native token as `value` on `SUPPLY`, with no approval. A withdraw pays out the native token. | The native balance, with gas kept aside. |

On Morpho Blue, a withdraw of wrapped native collateral adds an `UNWRAP`, so the user
receives native ETH.

---

## Liquidations (Morpho Blue)

```bash
curl -s "https://borrow.yield.xyz/v1/positions/liquidations?integrationId=morpho-blue-borrow&network=base&address=$ADDR" \
  -H "x-api-key: $YIELD_API_KEY"
```

Required: `integrationId` (`morpho-blue-borrow` only), `network`, `address` (a `0x`
address). Optional: `marketId` (a market id or the on-chain market key; an unrecognised one
returns `400`), `offset`, `limit`. Results are newest first. Each item has `id`,
`integrationId`, `network`, `address`, `marketId`, `type` (`partial`, `full` or `null`),
`realizedBadDebt`, `occurredAt`, `blockNumber`, `transactionHash`, `transactionLink`,
`liquidator`, `repaidDebt`, `seizedCollateral`, `badDebt` and `lif`.

A position that is fully liquidated no longer appears in `GET /v1/positions`, so this
endpoint is the only place to show it. Show recent liquidations next to the user's
positions.

---

## Lista `minLoan`

Lista markets set `minLoan`, the smallest debt the market allows. A `borrow` that would
leave debt below it, or a partial `repay` that would leave a remainder above zero but below
it, fails with `400`. In the UI, enforce the minimum on borrow amounts, and offer a full
repay (`repayAll: true`) instead of a partial repay that would leave dust. If the API
cannot read the floor, the transaction reverts on-chain instead, so enforce `minLoan` in
the UI as well.
