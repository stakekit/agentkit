# Common Pitfalls

Mistakes that break Borrow API code, beyond the Critical Rules in SKILL.md. Read this
before generating any code.

---

## 1. Grounding Borrow Code in the Earn Spec

**Error:** Using `yield_get_api_spec` or `api.yield.xyz/docs.json` to look up Borrow
fields, or reusing Earn names such as `yieldId`, `arguments`, `unsignedTransaction`,
`stepIndex` or `submit-hash`.

**Fix:** Read `https://borrow.yield.xyz/docs.json`. Borrow uses `integrationId`, `action`,
`address` and `args`, transactions carry `signablePayload`, and the submit route is
`POST /v1/transactions/{transactionId}/submit`. An action body never carries `network`:
the network comes from the market.

## 2. Conflicting Amount Fields

**Error:** `400 Provide either amount or amountRaw, not both`, `Provide repayAll or
amount/amountRaw, not both`, or `borrowAmount and targetLtv are only supported for supply
actions`.

**Fix:** Send `amount` or `amountRaw`, never both (the same for `collateralAmount` and
`collateralAmountRaw`). `repayAll: true` goes alone and only on `repay`. `borrowAmount` and
`targetLtv` go together, only on `supply`, instead of `amount`.

## 3. Treating an Empty Market List as an Error

**Error:** `GET /v1/markets` returns `total: 0` and the code reports an outage.

**Fix:** The default `scope=enabled` lists the project's default market list, and an empty
list means none are enabled yet. Browse with `scope=all`. Enabling a market changes the
list only; `POST /v1/actions` accepts any active market, so restrict markets in your own
code if the product needs it.

## 4. Reading Account-Level Risk on Isolated Markets

**Error:** The health factor shows as empty for Morpho Blue or Lista users.

**Fix:** On `morpho-blue-borrow` and `lista-borrow`, the top-level `healthFactor` and
`availableToBorrowUsd` are always `null`. Read `supplyBalances[].positionState` per market.
See [`markets-positions.md`](./markets-positions.md).

## 5. Grouping Pool Positions by `marketId`

**Error:** On Aave or SparkLend, collateral and debt appear as unrelated positions.

**Fix:** Pool risk is account-wide. Supply rows carry the supplied token's market id and
debt rows the loan token's, so show one account-level risk summary instead of grouping by
`marketId`.

## 6. Expecting Outside Positions on Isolated Markets

**Error:** A Morpho Blue position the user opened in another app does not show up.

**Fix:** Isolated integrations return only markets the address used through the Borrow
API. Pool integrations return the full account. Explain this in the UI where it matters.

## 7. Treating Rates as Percentages

**Error:** A 5.67% borrow rate shown as 0.0567% or 567%.

**Fix:** Rates, LTVs, thresholds, penalties, balance `apy` and `netApy` values are decimal
strings: multiply by 100 for display.

## 8. Matching Markets by Symbol

**Error:** A search for USDC also returns, or misses, USDbC or USDC.e markets.

**Fix:** Filter on `loanToken.address`, not `loanToken.symbol`. There is no server-side
filter by token, so read every page.

## 9. Sending `pendingActions` Unchanged

**Error:** `400` when sending a borrow pending action as is, or when adding `amount` to a
withdraw pending action.

**Fix:** `pendingActions[].args` are pre-filled templates. The isolated `borrow` and
`supply` entries carry only `marketId`, so add the amount. A withdraw entry carries the
full balance as `amountRaw`; replace it with `amount` for a partial withdraw. Pool markets
offer no borrow entry.

## 10. Under-Funded Native Collateral

**Error:** An Aave or SparkLend `SUPPLY` of WETH reverts on-chain and costs gas, or a
Morpho Blue action returns `412` for native ETH.

**Fix:** Aave and SparkLend take WETH with no balance check, so check the WETH balance
first. Morpho Blue wraps only the shortfall from native ETH and needs gas on top. See
"Native Token Collateral" in [`markets-positions.md`](./markets-positions.md).

## 11. Partial Repays Below the Lista Minimum

**Error:** `400 Resulting ... debt of X is below the market minimum of Y`, or an on-chain
revert.

**Fix:** Respect `minLoan` on Lista markets in the UI; when the API cannot read the floor,
the transaction reverts on-chain instead. Use `repayAll: true` to close a position instead
of a partial repay that would leave dust.

## 12. Full Repay Without a Buffer

**Error:** `412 Insufficient <token> balance to repay the full debt`.

**Fix:** `repayAll` needs the wallet to hold at least the current debt, which keeps
accruing interest. Keep a little more than `debtBalances[].balance` of the loan token. It
also grants the maximum allowance for the loan token.

## 13. Deciding Only on the Action Status

**Error:** A loop polls forever because the action still reads `CREATED`.

**Fix:** When Yield.xyz fails to broadcast a `signedPayload`, the submit call returns `503`
and the transaction is `FAILED` while the action can still read `CREATED`. Check each
transaction's own status, and treat a `FAILED` transaction as the end of that action.

## 14. Signing Again After a Failed Submit

**Error:** A transaction is sent twice after a network error on submit or a page reload.

**Fix:** With `transactionHash`, the wallet broadcasts before submit. Save the hash under
the transaction id before calling submit, and on resume submit the saved hash instead of
signing. A `400` saying the status is `BROADCASTED` or `CONFIRMED` means the earlier submit
landed. The runner in [`quickstart-lifecycle.md`](./quickstart-lifecycle.md) does this.

## 15. Treating `STALE` as a Failure

**Error:** The app tells the user a borrow failed while the transaction is still pending.

**Fix:** After about 30 minutes unconfirmed the action becomes `STALE`. It still settles if
the transaction confirms, but checks stop after 7 days, so a transaction that never lands
leaves the action `STALE` permanently. Show it as delayed and keep the action id; if the
user sped up or cancelled the transaction in the wallet, read positions and build a new
action.

## 16. Reading the Nonce, Fees or Chain Id From the Payload

**Error:** Code reads `nonce` or fee fields from `signablePayload` and gets `undefined`, or
trusts a `chainId` key that only some payloads carry.

**Fix:** There is no `nonce`, `type` or fee field. Some payloads also carry `chainId`;
ignore it and any other extra key, and take the chain id from the transaction's `chainId`.
See [`signing.md`](./signing.md).

## 17. Creating Actions on Every Keystroke

**Error:** Hundreds of unused actions, rate limiting (`429`).

**Fix:** Use `POST /v1/actions/simulate`, debounced, while the user edits an amount. It
saves nothing. Create the action once, when the user confirms. On `429`, wait the number of
seconds in the `Retry-After` response header.

## 18. Misreading Fees

**Error:** A supply fee of 0.0005 WETH shown as 0.0000…0005 WETH after a decimals
conversion, or the market's fee rate shown when the action charges a different one.

**Fix:** `metadata.feeAmount` is already in human-readable units of the supplied token.
Display it as is, and take fee amounts from the action's `metadata` or the simulate
`outcome`, not from the market. See [`fees.md`](./fees.md).
