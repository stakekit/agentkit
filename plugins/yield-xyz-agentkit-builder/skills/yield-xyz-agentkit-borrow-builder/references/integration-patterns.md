# Integration Patterns

Architecture guidance by product type. Read the section that matches what the user is
building. In every pattern, read field names from `https://borrow.yield.xyz/docs.json` and
live responses, not from this file.

---

## Wallet App (the user signs)

**Approach:** REST from your backend or app, signing in the user's wallet. Or the widget
(see the last section) for the least code.

```
Wallet UI -> your backend -> Borrow API      (markets, positions, simulate, actions, submit)
    |
    +-> user's wallet signs and broadcasts each transaction
```

- **Discovery:** list markets for the network the wallet is on with
  `GET /v1/markets?network=<network>`, filtered to markets with `isBorrowEnabled` and
  enough `availableLiquidity`. Show collateral the wallet holds first.
- **Positions screen:** call `GET /v1/positions` for each integration on the current
  network. Read the top-level risk fields on pool markets and
  `supplyBalances[].positionState` on isolated ones (see
  [`markets-positions.md`](./markets-positions.md)). Build Repay and Withdraw buttons from
  `pendingActions[]`.
- **Amount entry:** call `POST /v1/actions/simulate` (debounced) and show the predicted
  health factor, LTV, gas and any fee before the user confirms.
- **Execution:** create the action, then prompt the wallet once per transaction, waiting
  for each to confirm before the next. See the wagmi signer in [`signing.md`](./signing.md).
- **Resume:** store the action id, and on load find in-flight actions with
  `GET /v1/actions?address=<0x…>&statuses=CREATED,PROCESSING,STALE`. There is no cancel
  endpoint; build a new action instead of reusing an abandoned one, and simulate again
  before continuing an old `BORROW` or `WITHDRAW`. See "Resuming in the Browser" in
  [`signing.md`](./signing.md).
- **API key:** the browser calls your own backend route, which adds the key (the API key
  rule; a Next.js route is in [`quickstart-lifecycle.md`](./quickstart-lifecycle.md)).

## Neobank or Fintech Credit Line

**Approach:** backend integration with server-side signing in your custody or MPC stack,
with a credit-line product on top.

```
App -> your backend -> Borrow API
             |
             +-> custody / MPC signer -> chain
             +-> risk monitor (polls positions, alerts users)
```

- **Product shape:** "borrow up to X against your crypto". Size the collateral for a target
  LTV with a `supply` that sends `borrowAmount` plus `targetLtv` (the API returns the
  needed collateral in `metadata.effectiveCollateralAmount`), then a `borrow`. Or send one
  `borrow` with a collateral leg (`collateralAmount`) to supply and borrow in one action.
- **Pick markets deliberately:** choose a short list of markets and enforce it in your
  backend. Enabling markets for the project only changes the default market list; it does
  not stop actions on other markets.
- **Conservative risk policy:** cap the LTV your product offers well below `maxLtv` (on
  Morpho Blue, `maxLtv` is already the liquidation line), apply the health-factor rule
  with your floor, and say so in the UI.
- **Monitoring:** poll `GET /v1/positions` for each customer on a schedule and alert when
  the health factor approaches your warning level. Positions are cached for about 30
  seconds. Reads are live for 30 minutes after the address creates or submits an action on
  that integration and network, so polling an idle customer faster than every 30 seconds
  gains nothing. On Morpho Blue, also read
  `GET /v1/positions/liquidations` so a fully liquidated position does not vanish from the
  customer's history.
- **Fees:** on Morpho Blue markets you can charge a fee on collateral, on the amount
  borrowed, or both. See [`fees.md`](./fees.md).
- **Repayment:** offer a full repay with `repayAll: true` and keep a small loan-token
  buffer above the debt in the wallet, since interest accrues until the transaction lands.

## Custody Platform or Backend Service

**Approach:** REST with server-side signing, often behind an approval workflow.

- **Signing:** if your signer broadcasts, submit `{ transactionHash }`. If it only returns
  a signed raw transaction, submit `{ signedPayload }` and let Yield.xyz broadcast. See
  [`signing.md`](./signing.md).
- **Approvals:** label each approval request with the action (`action`, for example
  `borrow`) and the transaction `type` (for example `APPROVAL`, `SUPPLY`, `BORROW`,
  `AUTHORIZE`). Approvals can take minutes; that is fine, because the action waits. After
  about 30 minutes unconfirmed the action becomes `STALE`. It still settles if the
  transaction confirms, but checks stop after 7 days, so a transaction that never lands
  leaves the action `STALE` permanently.
- **Validation before signing:** check `signingFormat`, that `from` is the customer's
  address, and that `chainId` is the chain your signer is on. Never change the payload.
- **Resumability:** store the action id, and back the runner's store with your database so
  a saved hash or signed payload survives a restart. After a restart, the runner in
  [`quickstart-lifecycle.md`](./quickstart-lifecycle.md) reads `GET /v1/actions/{id}` and
  resumes without signing a transaction twice.
- **Audit trail:** log the action id, each transaction id, its type, the hash and the
  explorer `link` returned by the submit call. `GET /v1/actions?address=0x...` lists a
  wallet's actions with status filters.

## Widget: the Borrow Tab of `@stakekit/widget`

**Approach:** embed the widget and turn on its Borrow tab. Users pick a market and
collateral, review the health factor and LTV before and after, sign each step, and manage
positions (repay, withdraw) under Manage.

- The widget's Borrow tab supports fewer networks than the API; see the
  [Borrow widget guide](https://docs.yield.xyz/guides/borrow/widget) for the current list
  and minimum version, and for the props. `SKApp` needs React 19; non-React apps use
  `renderSKWidget` from `@stakekit/widget/bundle`.
- Turn Borrow on with two props, `dashboardVariant` and `borrowEnabled`:

  ```tsx
  import "@stakekit/widget/style.css";
  import { SKApp, darkTheme } from "@stakekit/widget";

  export const Widget = () => (
    <SKApp apiKey={YIELD_API_KEY} theme={darkTheme} dashboardVariant borrowEnabled />
  );
  ```

- `borrowMarketsScope` is `"all"` by default. Set `"enabled"` once markets are enabled for
  the project; until then `"enabled"` lists no markets.
- For networks the widget does not cover, build on the REST API.
- **Your own signer:** pass `externalProviders` with a provider that implements the Earn
  methods (`signMessage`, `switchChain`, `sendTransaction`) plus two Borrow methods,
  `sendBorrowTransaction` and `signTypedData`. Both Borrow methods return result objects
  such as `{ type: "success", txHash }`, `{ type: "cancelled" }` or
  `{ type: "error", error }`, never a plain string. Resolve `sendBorrowTransaction` once
  the transaction is broadcast; the widget reports the hash and polls for confirmation.
  Keep `externalProviders` present with `currentAddress: ""` while the wallet is
  disconnected. The guide has the full `SKBorrowWallet` type. `signTypedData` is a
  requirement of the widget's provider interface only; REST Borrow on EVM returns no
  EIP-712 payloads.
- The widget uses the same project API key as the REST API. It is the exception to the API
  key rule: it is designed to run with the key in the browser.
