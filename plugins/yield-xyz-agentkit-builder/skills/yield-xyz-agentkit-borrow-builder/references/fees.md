# Fees (Morpho Blue)

Your project can charge its own fee on loans your app opens on Morpho Blue markets: on the
collateral a user supplies, on the amount a user borrows, or both.
Fees are taken on-chain by fee contracts that sit between the user and Morpho Blue. The
position stays on the user's own address, so liquidation works as it does on Morpho.

`aave-borrow`, `sparklend-borrow` and `lista-borrow` have no fee contract, and their fee
fields are always zero or `null`.

Fees are configured per project and per integration by the Yield.xyz team
(hello@yield.xyz), as a default and optionally per market. Each fee is capped on-chain at
500 bps (5%) per operation. Generated code never configures fees; it reads them and shows
them to the user.

---

## Fee Fields on a Market

`GET /v1/markets` and `GET /v1/markets/{marketId}` return these, scoped to the project
that owns the API key. They show the project's default rates on that network. The rate
actually charged can differ per market and can be zero on a top-up, so show the fee from
the action's `metadata` (or the simulate `outcome`), not from the market.

| Field | Type | Meaning |
|---|---|---|
| `feeWrapperAddress` | string or `null` | The supply fee wrapper for the project, `null` when none is configured. |
| `supplyCollateralFeeBps` | decimal string | The supply fee rate, such as `"50"` (0.5%). |
| `originationFeeWrapperAddress` | string or `null` | The borrow allocator for the project, `null` when none is configured. |
| `originationFeeBps` | decimal string | The fee on borrowed capital, such as `"100"` (1%). |

A configured contract can still charge `0`: the address says a contract is in place, and
the bps says the default rate. A non-zero `originationFeeBps` can also appear with a `null`
`originationFeeWrapperAddress`.

## Fee Fields on an Action

The same fields appear on `POST /v1/actions` (`metadata`) and on
`POST /v1/actions/simulate` (`outcome`). Each is present only when it applies.

| Field | Type | When | Meaning |
|---|---|---|---|
| `feeBps` | number | `supply`, and `borrow` with a collateral leg | Supply fee rate. `0` when no wrapper applies or its rate is zero. |
| `feeAmount` | string | same as above | Supply fee in human-readable units of the supplied token, for example `"0.0005"`. `"0"` when no fee applies. |
| `effectiveCollateralAmount` | string | `supply` sized by `borrowAmount` and `targetLtv` | The post-fee collateral that backs the position. The wallet is charged `effectiveCollateralAmount + feeAmount`. |
| `originationFeeBps` | number | `borrow` with an origination fee, and a `supply` sized by `borrowAmount` and `targetLtv` | Origination fee rate. |
| `originationFeeAmount` | string | same as above | Origination fee in human-readable units of the borrowed token. |
| `effectivePrincipalAmount` | string | same as above | Debt recorded on-chain: the requested amount plus the fee. |

Note the types: the bps fields are strings on a market and numbers in action metadata.
`feeAmount` is in human-readable units, so display it as is, without a decimals
conversion.

---

## Fee on Collateral: the Supply Wrapper

When the wrapper applies, a `supply` (or the collateral leg of a `borrow`) goes through
it:

- The `APPROVAL` targets the wrapper instead of Morpho.
- The wrapper takes its fee and supplies the rest as collateral. A supply of `amount`
  leaves `amount × (1 − feeBps / 10000)` as collateral.
- `predictedHealthFactor` and `predictedLtv` already reflect the collateral after the fee.
- When a supply is sized by `borrowAmount` and `targetLtv`, the API grosses up the
  collateral so the target LTV holds after the fee. `metadata.effectiveCollateralAmount`
  is the collateral after the fee, and the wallet is charged that plus `feeAmount`.

## Fee on Borrowed Capital: the Borrow Allocator

When the allocator applies, a `borrow` routes through it:

1. **`AUTHORIZE`** lets the allocator borrow on the user's behalf on Morpho. It appears only
   when the user has not authorized it already.
2. **`BORROW`** goes through the allocator, which borrows against the user's own position,
   sends the fee to your project's fee recipient and sends the rest to the user.
3. **`DEAUTHORIZE`** revokes the authorization when the project is configured to leave no
   standing authorization.

With some fee configurations, the borrow is instead one `BUNDLE` transaction that supplies
any collateral leg and borrows in one step, still preceded by `AUTHORIZE` and `APPROVAL`
and followed by `DEAUTHORIZE` as needed. Treat it like any other transaction: sign it in
order.

The API grosses up the principal, so `amount` stays what the user receives and the debt
is higher. With a 1% fee, a 500 USDC borrow opens about 505 USDC of debt
(`effectivePrincipalAmount`) and the user receives 500 USDC.

A `withdraw`, or a `repay` with a collateral leg, that takes all remaining collateral and
closes the user's last Morpho Blue position on that network can also end with a
`DEAUTHORIZE`. Supply, repay and withdraw otherwise go straight to Morpho.

Your signer must handle `AUTHORIZE`, `DEAUTHORIZE` and `BUNDLE` even if the project has no
fees yet, so a later fee change does not break it.

---

## Showing Fees to Users

- On the confirm screen, show `feeAmount` with the collateral token symbol for a supply,
  and `originationFeeAmount` plus `effectivePrincipalAmount` for a borrow, so the user sees
  both what they receive and what they owe.
- Show fees only when they are non-zero, and do not assume every integration has them.
- Take the amounts from the action or the simulate `outcome`, not from the market's fee
  fields.
- Use the simulate `outcome` to show fees while the user edits an amount.

Project-wide fee revenue reporting is on the Earn API's programmatic reporting routes,
which take an admin key. See the Reporting section of the
[Borrow API guide](https://docs.yield.xyz/guides/borrow) and
[Monetization](https://docs.yield.xyz/documentation/borrow/monetization).
