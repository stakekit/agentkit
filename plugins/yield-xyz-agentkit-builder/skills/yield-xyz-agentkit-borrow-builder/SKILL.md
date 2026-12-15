---
name: yield-xyz-agentkit-borrow-builder
description: "Build applications on the Yield.xyz Borrow API (https://borrow.yield.xyz/v1): users supply crypto as collateral, borrow against it, repay, withdraw and track their health factor on Aave V3, SparkLend, Morpho Blue and Lista markets on EVM networks. Generates REST code for markets, positions, actions, transaction signing and status polling. Use when the user wants to add borrowing or a crypto-backed credit line to a wallet, neobank or backend. For earning yield, including supplying assets to Aave or vaults to earn interest, use yield-xyz-agentkit-earn-builder."
metadata:
  author: Yield.xyz
  version: "1.0.0"
  mcp-server: yield-xyz-agentkit
---

# Yield.xyz AgentKit — Borrow Builder Skill

This skill helps developers build applications on the Yield.xyz Borrow API. Users supply
crypto as collateral to a lending market, borrow against it, repay and withdraw, and the
position always stays on the user's own address. Yield.xyz builds unsigned transactions;
your app signs them. Yield.xyz never holds keys or funds.

**Scope:** the Borrow API on EVM networks only, through four production protocol
integrations (`integrationId`): `aave-borrow`, `sparklend-borrow`, `morpho-blue-borrow` and
`lista-borrow`. The integrations list can include others, such as a testnet integration;
build on these four. Every transaction has `signingFormat: "EVM_TRANSACTION"` and every
address is a `0x` address. Read the networks and markets live from the API; do not
hardcode them.

The code you ship calls `https://borrow.yield.xyz/v1` over REST; there is no Borrow SDK.
The MCP is an optional build-time aid (see the REST-only rule).

---

## Quickstart — minimal end-to-end

The shortest path from nothing to a confirmed borrow. Confirm every field name against
`https://borrow.yield.xyz/docs.json` before generating code: the shapes below are a map,
not a contract. Every request sends the project API key in the `x-api-key` header.

1. **Integrations:** `GET /v1/integrations` lists each integration with its `networks[]`
   and `actions[]` (each action has an argument `schema`).
2. **Markets:** `GET /v1/markets?integrationId=<id>&network=<network>` returns the
   markets on the project's default list. Add `scope=all` to browse every market. Take
   the market `id` from the response (the market-id rule).
3. **Positions:** `GET /v1/positions?integrationId=<id>&network=<network>&address=<0x…>`
   returns the user's collateral, debt, health factor and `pendingActions[]`.
4. **Preview:** `POST /v1/actions/simulate` with the action body returns `{ gas, outcome }`
   with the predicted health factor and LTV. It saves nothing, so call it while the user
   types.
5. **Build:** `POST /v1/actions` with
   `{ integrationId, action, address, args: { marketId, ... } }` returns **HTTP 201** and
   every transaction the action needs in `transactions[]`, in signing order.
6. **Sign and submit one transaction at a time:** parse `signablePayload`, sign it, then
   `POST /v1/transactions/{transactionId}/submit` with either `{ transactionHash }` (you
   broadcast) or `{ signedPayload }` (Yield.xyz broadcasts).
7. **Poll:** `GET /v1/actions/{id}` every 2 to 5 seconds until that transaction is
   `CONFIRMED`, then sign the next one. Stop if a transaction is `FAILED`. The action is
   `SUCCESS` when every transaction has confirmed. Then read positions again.

Every action returns all its transactions up front. The spec documents
`POST /v1/actions/{id}/step`; no Borrow action uses it today.

Full request and response detail, action bodies, the API client, a Next.js route that keeps
the key on the server and a resumable submit-and-poll runner are in
[`references/quickstart-lifecycle.md`](./references/quickstart-lifecycle.md). Signing code
(viem, ethers, wagmi, Python `eth-account`) is in
[`references/signing.md`](./references/signing.md).

---

## When This Skill Activates

This skill is for **building apps and backends that borrow against crypto**.

Activate when the user says things like:
- "Let users borrow USDC against their ETH in our wallet"
- "Build a crypto-backed credit line for our neobank"
- "Integrate Aave or Morpho borrowing into my app"
- "Generate code to supply collateral and borrow on Base"
- "Show the user's health factor and let them repay"
- "How do I call the Yield.xyz Borrow API from my backend?"

**Route to a different skill when:**
- **Earning yield** (staking, supplying an asset to earn interest, vaults, RWA, for example
  "deposit USDC into Aave to earn yield") → `yield-xyz-agentkit-earn-builder`.
- **Exploring yields conversationally** ("What is the best USDC yield on Base?") →
  `yield-xyz-agentkit`.
- 'Lending' to earn interest goes to the Earn builder. Any mention of borrowing, collateral, LTV, health factor, repay or a credit line goes to the Borrow builder. A user who wants to supply on Aave and also borrow stays in the Borrow builder.
- The Privy and MoonPay connector skills cover Earn only. There is no Borrow connector.

---

## Critical Rules

These rules are shared by every Yield.xyz builder skill; the Borrow-specific detail sits
under each rule. Refer to a rule by its name.

### Base URL and spec rule

The base URL is `https://borrow.yield.xyz/v1`, and the live OpenAPI spec is
`https://borrow.yield.xyz/docs.json`. Every request in generated code uses this base URL.

The Borrow API is a separate service from the Earn API at `api.yield.xyz`, with its own
routes and objects.

### API key rule

Read the key from an environment variable such as `YIELD_API_KEY` and send it in the `x-api-key` header. Never hardcode it. If it is missing, ask the user to add it to `.env` themselves; if they have none yet, build against the spec and list the live checks still to run. In browser apps, call the API from your own backend route so the key stays on the server; never expose it through a public variable such as `NEXT_PUBLIC_*`. The widget is the exception: it is designed to run with the key in the browser.

Keys come from a Yield.xyz project at https://dashboard.yield.xyz/login.

Any Yield.xyz project API key works with the Borrow API. The Yield.xyz team
(hello@yield.xyz) sets which markets your project's default market list shows and any
Morpho Blue fees; until then, browse markets with `scope=all`.

For a browser app, [`references/quickstart-lifecycle.md`](./references/quickstart-lifecycle.md)
has a Next.js route that forwards only the Borrow routes the app needs and adds the key on
the server.

### REST-only rule

The code you ship calls the REST API directly. Install no Yield.xyz client package, and
ignore the `sdk` repo that the MCP's `yield_list_repos` lists. Never call MCP action
tools. The MCP doc tools are optional build-time aids.

The MCP's action tools (`actions_*`, `yields_*`, `submit_hash` and others) belong to the
Earn API, and none of them covers Borrow; never tell the user to call them either. The doc
tools `yield_lookup_docs` and `yield_fetch_doc` can search and read the Borrow pages on
docs.yield.xyz. `yield_get_api_spec` and `yield_troubleshoot_error` cover only the Earn
API, so curl `https://borrow.yield.xyz/docs.json` instead.

### Live-spec rule

Ground every field, path and enum in the live spec and in a real response. Never guess.

Read the relevant paths and schemas from `https://borrow.yield.xyz/docs.json` and call the
endpoints with the user's key to see real responses. Validation is strict: an unknown field
in a body or query returns `400`. Read networks and markets from `GET /v1/integrations` and
`GET /v1/markets` at runtime.

### Payload rule

Never modify the unsigned payload (`signablePayload`). Sign it exactly as returned:
not the addresses, amounts, fees or encoding.

Sign `to`, `data`, `value` and `gasLimit` as returned. Adapting the shape for a library
(renaming `gasLimit` to `gas`, converting strings to `BigInt`) is fine; changing a value is
not. If the amount is wrong, build a new action. There is no `nonce`, `type` or fee field.
Some payloads also carry `chainId`; ignore it and any other extra key, and take the chain
id from the transaction's `chainId`. **Modifying `signablePayload` can lose user funds.**

### Secrets rule

Never ask for a private key, seed phrase or other signer credential in the chat. Name the variable and let the user add it to `.env` themselves. Do not sign or broadcast a transaction with the user's funds yourself.

### Port rule

When a local process (dev server, preview, database, mock) hits a port conflict, never
kill the occupying process automatically: the user may have bound it on purpose.

1. **Try the default port** (`3000` Node, `5173` Vite, `8000` Python). If it is free, use it.
2. **If it is taken, fall back to a nearby free port** with a `PORT=` env var or `--port` flag.
3. **Only as a last resort, ask the user** before killing anything, and kill only after
   they explicitly agree.

### Dependency rule

Every dependency is a supply-chain risk: a typosquatted package can exfiltrate
`YIELD_API_KEY`, RPC keys or a signing key. Prefer built-ins (`fetch`, `crypto`) and
packages the stack already implies (for example `viem`, `wagmi`, `requests` or
`eth-account`). Before installing anything the user did not name, check it on its registry
(trusted maintainer, high downloads, recent release, real repository, exact name). If a
package fails those checks, stop and ask, and offer a popular alternative or a short inline
implementation. This applies to every manifest: `package.json`, `requirements.txt`,
`go.mod`, `Cargo.toml` and any other.

### Pagination rule

List endpoints such as `GET /v1/markets` return `{ items, total, offset, limit }` and page
with `offset` and `limit` (`limit` at most 100). Every list view you generate pages from
the start: never render an unbounded list, and never fetch every page to slice it on the
client. Keep active filters across pages and show the total. Sort, search and filter with
the API's query parameters where they exist, because a client-side sort over one page gives
the wrong order across pages.

`GET /v1/markets` has no filter by token, so a search for one loan token reads every page
and matches `loanToken.address`, not the symbol (see
[`references/markets-positions.md`](./references/markets-positions.md)).

The rules below are specific to this product.

### One-transaction rule

Submit a transaction, poll `GET /v1/actions/{id}` until that transaction is `CONFIRMED`,
then sign the next. The API does not wait for earlier transactions: a `SUPPLY` submitted
before its `APPROVAL` confirms reverts for insufficient allowance. Sign every returned
transaction in order, including types you did not ask for (`WRAP`, `AUTHORIZE`,
`DEAUTHORIZE`, `UNWRAP`, `BUNDLE`), and do not reject unknown types.

### Health-factor rule

Borrowing can end in liquidation. Before the user signs, show the action's
`metadata.predictedHealthFactor` and `predictedLtv` (or the simulate `outcome`). A health
factor below 1 means the position can be liquidated.

Block only when `predictedHealthFactor` is non-null and below the product's floor, and only for actions that lower it (`borrow`, `withdraw`, `disableCollateral`). `null` means no debt remains after the action: always allow it.

### Market-id rule

Take every `marketId` from `GET /v1/markets` or a position row. Never build one from
protocol, network and token, and never hardcode one: ids are opaque, differ by
integration, and a market can become inactive.

---

## Workflow

### Step 0 — Register the MCP Doc Tools if Available (optional)

If you can, register the `yield-xyz-agentkit` MCP server so its read-only doc tools
(`yield_lookup_docs`, `yield_fetch_doc`) can search and read the Borrow pages on
docs.yield.xyz while you build. This is a convenience, not a prerequisite.

For Claude Code:
```bash
claude mcp add yield-xyz-agentkit --transport http https://mcp.yield.xyz/mcp
claude mcp list   # verify "yield-xyz-agentkit" shows "Connected"
```

For other agents (Codex, Gemini CLI, etc.), add the `yield-xyz-agentkit` entry to the
agent's MCP config. If the MCP is unavailable, continue: the Borrow spec is at
`https://borrow.yield.xyz/docs.json` and the guide is at
https://docs.yield.xyz/guides/borrow.

### Step 1 — Understand the Use Case and Recommend an Approach

Ask what the user is building. First, fork on existing app vs. new project:

- **Existing app:** add a route, component or a few endpoints to their codebase, matching
  their stack and conventions. Do not scaffold a new project.
- **New project:** scaffold a small project end to end.

Then pick the approach:

- **Borrow tab of `@stakekit/widget`:** the least code for a React or browser app that wants
  a ready-made borrow UI. The widget's Borrow tab supports fewer networks than the API;
  see the [Borrow widget guide](https://docs.yield.xyz/guides/borrow/widget) for the
  current list and minimum version. See
  [`references/integration-patterns.md`](./references/integration-patterns.md).
- **REST:** a custom UI, a backend or custody flow, a non-JS stack, or networks the widget
  does not cover.

Map the product to a signing approach:

| Product | Signing | Key reference |
|---|---|---|
| Consumer wallet | In the browser or app, with the user's wallet | `references/signing.md` |
| Neobank or fintech credit line | Server-side (custody, MPC, KMS) | `references/integration-patterns.md` |
| Custody platform or backend service | Server-side, often with approvals | `references/signing.md` |
| Any React app wanting a ready UI | Widget, optionally with your own signer | `references/integration-patterns.md` |

Also ask which protocols matter: pool markets (`aave-borrow`, `sparklend-borrow`) and
isolated markets (`morpho-blue-borrow`, `lista-borrow`) report risk differently, take
native-token collateral differently, and fees apply only on Morpho Blue. See
[`references/markets-positions.md`](./references/markets-positions.md) and
[`references/fees.md`](./references/fees.md).

### Step 2 — Inspect the Live Spec and Real Responses

```bash
# Paths and the action body schema (no key needed)
curl -s https://borrow.yield.xyz/docs.json | jq '.paths | keys'
curl -s https://borrow.yield.xyz/docs.json | jq '.components.schemas.ArgumentsDto'

# Live integrations, then a few markets (with the user's key)
curl -s "https://borrow.yield.xyz/v1/integrations" -H "x-api-key: $YIELD_API_KEY" \
  | jq '.[] | {id, networks, actions: [.actions[].id]}'
curl -s "https://borrow.yield.xyz/v1/markets?integrationId=morpho-blue-borrow&network=base&scope=all&limit=5" \
  -H "x-api-key: $YIELD_API_KEY" | jq '.items[0]'

# Preview an action without creating it
curl -s -X POST "https://borrow.yield.xyz/v1/actions/simulate" \
  -H "x-api-key: $YIELD_API_KEY" -H "content-type: application/json" \
  -d '{"integrationId":"morpho-blue-borrow","action":"borrow","address":"0x<user>","args":{"marketId":"<id from /v1/markets>","amount":"10","collateralAmount":"0.001"}}' | jq .
```

Without `jq`, pipe to `python3 -m json.tool`. Build against what the spec and the live
responses show, not against the examples in this skill.

### Step 3 — Generate Code

Generate code that calls `https://borrow.yield.xyz/v1` with the key in `x-api-key` (through
your own backend route in a browser app), uses field names exactly as the spec and live
responses show, runs the one-at-a-time submit-and-poll runner from
[`references/quickstart-lifecycle.md`](./references/quickstart-lifecycle.md), reads risk
the right way for pool and isolated markets
([`references/markets-positions.md`](./references/markets-positions.md)), and applies the
signing pattern for the user's product and wallet
([`references/signing.md`](./references/signing.md)).

### Step 4 — Run the Project Yourself and Report URLs

Do not tell the user "now run `npm run dev`" and walk away.

**If you integrated into an existing app:** run their dev server with their own script,
then check the routes or endpoints you added.

**If you scaffolded a new project:**

1. **Install dependencies yourself** with the package manager that matches the lockfile,
   and fix install errors.
2. **Check the environment:** `YIELD_API_KEY`, the RPC URL for each network the app signs
   on, and any signer variables. If one is missing, name it and let the user add it to
   `.env` themselves (see the API key rule and the secrets rule).
3. **Start every service yourself** (backend, frontend, worker), in the background if
   needed, and wait until each is healthy.
4. **Follow the port rule.**
5. **Report every useful URL** in one summary, for example:

   ```
   Project is running.

   Frontend:        http://localhost:5173
   Backend API:     http://localhost:3001
   API health:      http://localhost:3001/health
   ```

6. **Smoke test it yourself:** load the frontend, call the backend, and confirm a
   `GET /v1/markets` call through it returns data (with `scope=all` if the project's
   default list is empty) and a `POST /v1/actions/simulate` returns an `outcome`. Fix
   anything that fails before you hand over.

You install the dependencies, start the app, smoke-test it and report its URLs yourself. You never sign or broadcast a transaction with the user's funds. The test plan is for the user to run with a small amount.

For Borrow, the test plan is a small borrow on a low-cost network such as Base, then a full
repay (`repayAll: true`) and a withdraw of all collateral, with the block explorer `link`
the submit endpoint returns for each transaction. `repayAll` needs a little more of the
loan token than the debt shows, because interest accrues until the transaction lands, and
it grants the maximum allowance for the loan token.

---

## Common Pitfalls

**Before generating any code, read [`references/common-pitfalls.md`](./references/common-pitfalls.md).**

It lists the mistakes that break Borrow API code: reusing Earn field names, conflicting
amount fields, reading account-level risk fields on isolated markets, treating rates as
percentages, and more.

---

## Reference Files

Read the relevant file before generating code for that topic.

| File | When to read |
|---|---|
| **[`references/quickstart-lifecycle.md`](./references/quickstart-lifecycle.md)** | Every build: endpoints, errors, action bodies, transaction order, submit, polling, statuses, the API client, the Next.js key route and the resumable TypeScript runner |
| **[`references/markets-positions.md`](./references/markets-positions.md)** | Listing markets, pool vs. isolated, native-token collateral, health factor, `positionState`, `pendingActions`, liquidations, `minLoan`, caching |
| **[`references/fees.md`](./references/fees.md)** | Monetization on Morpho Blue: supply wrapper, borrow allocator, fee fields on markets and actions |
| **[`references/signing.md`](./references/signing.md)** | Before writing signing code: `signablePayload` format, `signedPayload` vs. `transactionHash`, viem, ethers, wagmi, browser resume and Python `eth-account` |
| **[`references/integration-patterns.md`](./references/integration-patterns.md)** | When the user describes their product: wallet app, neobank credit line, custody backend, widget |

Public docs: [Borrow API guide](https://docs.yield.xyz/guides/borrow),
[Core concepts](https://docs.yield.xyz/documentation/borrow/core-concepts),
[Objects and enums](https://docs.yield.xyz/api-reference/borrow/objects),
[Monetization](https://docs.yield.xyz/documentation/borrow/monetization) and
[Borrow widget](https://docs.yield.xyz/guides/borrow/widget).
