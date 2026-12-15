---
name: yield-xyz-agentkit-earn-builder
description: Build applications that integrate with the Yield.xyz Earn API — staking, lending (supplying assets to earn yield), vaults, and RWA across 85+ networks. Generates REST integration code covering transaction signing, wallet connection, and fee monetization. Use when the user wants to build an app or backend that earns yield (staking, supplying assets to earn interest, vaults), add staking or yield earning to a product, generate Earn API code, or set up a project on the Yield.xyz Earn API. For borrowing against collateral, use yield-xyz-agentkit-borrow-builder instead.
metadata:
  author: Yield.xyz
  version: "1.0.0"
  mcp-server: yield-xyz-agentkit
---

# Yield.xyz AgentKit — Earn Builder Skill

This skill helps developers build applications that integrate with the Yield.xyz Earn API.
It generates integration code, guides architecture decisions, and helps ensure correct
API usage across all supported chains and protocols.

**Scope: this skill builds Earn API integrations** — staking, lending (supplying assets
to earn yield), vaults, and RWA across 85+ networks.

**What ships vs. what's build-time:** the integration you ship always calls
`https://api.yield.xyz` directly over REST (`fetch`, `requests`, curl, or any HTTP
client). Nothing the user ships calls the MCP. The MCP's doc tools are an optional
build-time aid that helps you ground field names against the live spec and docs while
generating code (see the REST-only rule). If the MCP is unavailable, fetch
`https://api.yield.xyz/docs.json` directly.

---

## Quickstart — minimal end-to-end (Earn)

The shortest happy path from nothing to a confirmed position. Language-agnostic REST;
swap `curl` for `fetch`/`requests`/etc. Always confirm exact field names against the
live spec (`yield_get_api_spec` or `https://api.yield.xyz/docs.json`) before generating
code — the shapes below are a map, not a contract.

1. **Discover** — `GET /v1/yields?network=<network>&token=<token>` to find a yield id.
2. **Read the schema** — `GET /v1/yields/{id}` and read
   `mechanics.arguments.enter.fields[]` to learn exactly which arguments the enter
   action requires (e.g. `amount`, sometimes a validator address).
3. **Build the action** — `POST /v1/actions/enter` with `{ yieldId, address, arguments }`
   (amounts are human-readable strings, not wei). **Returns HTTP 201** with a
   `transactions[]` array.
4. **Sign + broadcast each transaction** — iterate `transactions[]` in **`stepIndex`
   order**; for each, parse and sign its `unsignedTransaction` with the wallet for that
   chain, then broadcast. Never modify `unsignedTransaction` (see the payload rule).
5. **Report the hash** — `PUT /v1/transactions/{id}/submit-hash` with the broadcast
   hash so Yield.xyz can track it.
6. **Poll to confirm** — `GET /v1/transactions/{id}` until status is `CONFIRMED`
   (there are no webhooks — poll with backoff).

Non-TypeScript (Python, Go, …)? Every endpoint is plain REST — see
[`references/signing-patterns.md`](./references/signing-patterns.md) for server-side
signing (e.g. Python `eth-account`), and
[`references/chains/<chain>.md`](./references/chains/).

For the full lifecycle (status states, error/retry handling, exit/manage) see
[`references/transaction-lifecycle.md`](./references/transaction-lifecycle.md); for
per-chain signing and transaction decoding see
[`references/chains/<chain>.md`](./references/chains/).

---

## When This Skill Activates

This skill is for **building apps** — not for exploring yields conversationally.

Activate when the user says things like:
- "Build me a staking app"
- "Integrate Yield.xyz into my project"
- "Generate code to deposit USDC into Aave"
- "How do I call the Yield.xyz Earn API from my backend?"
- "Set up a neobank with yield features"
- "Add yield to my wallet app"

**Route to a different skill when:**
- **Exploring yields conversationally** ("What's the best USDC yield on Base?") → `yield-xyz-agentkit`.
- **Building an autonomous agent** — an agent with its own wallet that *discovers **and executes*** yield strategies itself (autonomous or policy-gated signing/broadcasting) → a connector, which carries the wallet, policy, and signing an agent needs:
  - `yield-xyz-agentkit-privy` — Privy agentic wallets; autonomous & semi-autonomous (approval) strategies; policy enforcement.
  - `yield-xyz-agentkit-moonpay` — MoonPay wallet auth + signing.
- **Building a borrowing integration** — supplying collateral, borrowing against it,
  repaying, tracking the health factor, or using Aave/Morpho/Spark/Lista borrow markets
  through `https://borrow.yield.xyz/v1` → `yield-xyz-agentkit-borrow-builder`.
- 'Lending' to earn interest goes to the Earn builder. Any mention of borrowing, collateral, LTV, health factor, repay or a credit line goes to the Borrow builder. A user who wants to supply on Aave and also borrow stays in the Borrow builder.

This skill builds the **integration surface** — discovery, transaction construction, and wiring *your own* signing infra. Use it for the API/app layer; use a connector for an agent's wallet + autonomous execution. (For one-off execution the user wants to run, see the REST-only rule.)

---

## Critical Rules

These rules are shared by every Yield.xyz builder skill; the Earn-specific detail sits
under each rule. Refer to a rule by its name.

### Base URL and spec rule

The base URL is `https://api.yield.xyz`, and the live OpenAPI spec is
`https://api.yield.xyz/docs.json`. Every request in generated code uses this base URL.

### API key rule

Read the key from an environment variable such as `YIELD_API_KEY` and send it in the `x-api-key` header. Never hardcode it. If it is missing, ask the user to add it to `.env` themselves; if they have none yet, build against the spec and list the live checks still to run. In browser apps, call the API from your own backend route so the key stays on the server; never expose it through a public variable such as `NEXT_PUBLIC_*`. The widget is the exception: it is designed to run with the key in the browser.

Keys come from a Yield.xyz project at https://dashboard.yield.xyz/login.

### REST-only rule

The code you ship calls the REST API directly. Install no Yield.xyz client package, and
ignore the `sdk` repo that the MCP's `yield_list_repos` lists. Never call MCP action
tools. The MCP doc tools are optional build-time aids.

The action tools (`actions_enter`, `actions_exit`, `submit_hash`, `yields_get_balances`
and others) return trimmed responses that omit fields present in the full API, so code
built against them will be wrong. Never advise the user to call them as part of their
integration either; call the live endpoint (`https://api.yield.xyz/v1/...`) with the
user's key instead. The doc tools you may use are `yield_get_api_spec`,
`yield_lookup_docs`, `yield_fetch_doc`, `yield_troubleshoot_error` and
`yield_list_repos`.

You may explain what an action tool does, because explaining a tool is not calling it. If
the user wants to run one (enter, exit, manage, or a live balance check), that is out of
scope here: send them to the matching execution skill (`yield-xyz-agentkit`,
`yield-xyz-agentkit-privy` or `yield-xyz-agentkit-moonpay`), which carries the wallet and
signing guidance that execution needs.

> The full tool list, with each tool's REST equivalent and whether you may call it, is in
> [`references/mcp-tools.md`](./references/mcp-tools.md).

### Live-spec rule

Ground every field, path and enum in the live spec and in a real response. Never guess.

The API evolves, so do not rely on field names or schemas from this skill's reference
files. Read the path in the live spec (`yield_get_api_spec`, or `api.yield.xyz/docs.json`
directly), call the endpoint with the user's key to see the real response, and then
generate code from what both show.

### Payload rule

Never modify the unsigned payload (`unsignedTransaction`). Sign it exactly as returned:
not the addresses, amounts, fees or encoding.

If the amount is wrong, build a new action with the corrected amount. If the user lacks
gas, ask them to add funds and build the action again. **Modifying `unsignedTransaction`
can lose user funds.**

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

List endpoints such as `GET /v1/yields` return `{ items, total, offset, limit }` and page
with `offset` and `limit` (`limit` at most 100). Every list view you generate pages from
the start: never render an unbounded list, and never fetch every page to slice it on the
client. Keep active filters across pages and show the total. Sort, search and filter with
the API's query parameters where they exist, because a client-side sort over one page gives
the wrong order across pages.

Yield.xyz lists 4,000+ yields across 85+ networks, so this applies to yields, validators
and actions alike. Check the live spec for the sort, search and filter parameters, and
fall back to client-side work only when a needed parameter does not exist.

---

## Workflow

### Step 0 — Register the MCP Doc Tools if Available (optional, best-effort)

If you can, register the `yield-xyz-agentkit` MCP server so its read-only **doc tools**
(`yield_get_api_spec`, `yield_lookup_docs`, `yield_fetch_doc`,
`yield_troubleshoot_error`, `yield_list_repos`) are available to you while you build.
These help *you* (the builder) ground field names against the live spec and docs as you
generate code. This is a **build-time convenience, not a prerequisite** — the integration
you ship does not call the MCP, so don't block the build on it. If the MCP isn't
registered, fetch `https://api.yield.xyz/docs.json` directly instead. (Static guidance —
chains, transaction lifecycle, yield types, safety — lives in this skill's own
`references/` files, not on the MCP.)

Registration command, for convenience —

For Claude Code:
```bash
claude mcp add yield-xyz-agentkit --transport http https://mcp.yield.xyz/mcp
claude mcp list   # verify "yield-xyz-agentkit" shows "Connected"
```

For other agents (Codex, Gemini CLI, etc.), write the `yield-xyz-agentkit` entry into
the appropriate MCP config file (`~/.mcp.json` or project-local `.mcp.json`).

**If the MCP isn't available, just continue.** The one thing the doc tools give you is
easier live-spec lookup, and that's reachable without them: fetch
`https://api.yield.xyz/docs.json` directly (the `yield_list_repos` content is a
nice-to-have, not essential), so field-name grounding comes from `docs.json` + live
responses. Full details and config snippets are in
[`references/setup.md`](./references/setup.md).

### Step 1 — Understand the Use Case & Recommend an Approach

This skill builds **Earn** integrations (staking, lending, vaults, RWA). Ask what the
user is building; the answer determines the integration option, architecture, signing
approach, and which reference files to load.

**First, fork on existing app vs. new project — most clients have an existing app:**

- **Existing app** (you're adding yield to a repo that already exists) → the deliverable
  is a component/route or a few endpoints plus the install/wiring into *their* codebase.
  **Do not scaffold a new project.** Match their stack, their conventions, their build.
- **New project** (greenfield, nothing exists yet) → scaffold a fresh project end-to-end.

**Pick the integration option (default is decisive and situational):**

- **Greenfield / unspecified staking app → `@stakekit/widget`** — drop-in UI, least
  integration code to a running app.
  *Already have a wallet / wagmi setup? The widget doesn't force its own connect flow —
  pass `externalProviders` (your address + signer) plus `disableInjectedProviderDiscovery`.
  See [`references/integration-patterns.md`](./references/integration-patterns.md) →
  "Bring your own signing infra".*
- **Existing React app needing custom UI → REST** — call the Earn API directly with
  `fetch` and the `x-api-key` header.
- **Non-JS (Python, Go, …) → REST** — every endpoint is plain HTTP.

Then map their product type to the signing/architecture pattern below.

Map the product type to architecture and signing:

| Product Type | Signing | Key Reference |
|---|---|---|
| Custody platform | Server-side (HSM/KMS) | `references/signing-patterns.md` |
| Consumer wallet | Client-side (browser wallet) | `references/signing-patterns.md` |
| Neobank / fintech | Server-side + fee monetization | `references/integration-patterns.md` |
| Yield aggregator | Server-side + yield discovery | `references/integration-patterns.md` |
| Mobile app | WalletConnect or embedded wallet | `references/signing-patterns.md` |
| Backend service | Server-side | `references/signing-patterns.md` |

See **[`references/integration-patterns.md`](./references/integration-patterns.md)** for
architecture diagrams and patterns per product type.

When the docs don't fully resolve an integration question — or you're stuck
implementing one — use **`yield_list_repos`** to find the relevant public repo
(widget, api-recipes, signers, shield, etc.) and read its raw source as a
working reference. Ignore the `sdk` repo it lists (see the REST-only rule).

### Step 2 — Inspect the Live Spec & Real Responses

Ground every field name in the live API before generating code — never assume from memory:

- **Spec:** `yield_get_api_spec({ endpoint: "/v1/actions/enter" })`, or
  `curl https://api.yield.xyz/docs.json | jq '.paths["/v1/actions/enter"]'`.
- **Real response:** call the endpoint with the user's key and inspect the actual shape:
  ```bash
  curl -s "https://api.yield.xyz/v1/yields?network=base&token=USDC&limit=1" \
    -H "x-api-key: $YIELD_API_KEY" | jq .
  ```

Build against what the spec and live response show — not the shapes in these docs.

### Step 3 — Generate Code

Generate code that uses `api.yield.xyz` with the key in the `x-api-key` header (through
the `earnApi` helper in "Calling the Earn API" below), uses field names exactly as the
live spec/responses show, follows the full transaction lifecycle from the **Quickstart**
above (and
[`references/transaction-lifecycle.md`](./references/transaction-lifecycle.md) for status
states, errors/retries, and exit/manage), and applies the signing pattern for the user's
product type and wallet — see
[`references/signing-patterns.md`](./references/signing-patterns.md).

### Step 4 — Run the Project Yourself and Report URLs

**Do not tell the user "now run `npm run dev`" and walk away.** The skill's job
isn't done until the integration is actually running and you've shown the user it works.

**If you integrated into an EXISTING app:** run *their* dev server (use their existing
`dev`/`start` script) and point the user at the specific route or endpoints you added —
verify those work. Don't try to scaffold or boot a new multi-service project; the
"Frontend / Backend / health URL" summary below is for greenfield new apps, not for a
route you dropped into a running app.

**If you scaffolded a NEW project (greenfield):** run every step yourself:

1. **Install dependencies yourself** — `pnpm install` / `npm install` / `yarn install`
   based on the lockfile you generated. Surface install errors and fix them.
2. **Check the environment** — `YIELD_API_KEY`, the RPC URL for each network the app
   signs on, and any signer variables. If one is missing, name it and let the user add it
   to `.env` themselves (see the API key rule and the secrets rule).
3. **Start the servers yourself** — run the dev command(s) for every service the
   project exposes (backend API, frontend, worker, etc.). For multi-service projects,
   start each one (in the background if needed) and wait until each is healthy.
4. **Follow the port rule** — try the default port, fall back to a nearby free port, and
   only ask the user before killing an occupied port as a last resort.
5. **Report every useful URL back to the user** in a single clean summary. For
   example:

   ```
   Project is running.

   Frontend:        http://localhost:3000
   Backend API:     http://localhost:3001
   API health:      http://localhost:3001/health
   ```

   Include whichever URLs apply — frontend, backend, admin panel, WebSocket endpoint,
   any auth callback URLs, block explorer link for the test chain, etc.

6. **Do a quick smoke test yourself** — hit the backend health endpoint, load the
   frontend, verify the Yield.xyz call returns data. Only then hand over to the user
   with the URL list above. If anything failed, fix it first; don't hand over a
   broken project.

You install the dependencies, start the app, smoke-test it and report its URLs yourself. You never sign or broadcast a transaction with the user's funds. The test plan is for the user to run with a small amount.

For Earn, the test plan is a small enter on a low-cost network (or a testnet from
[`references/setup.md`](./references/setup.md)), then an exit, with the block explorer
link for each transaction so the user can verify it.

---

## Common Pitfalls

**Before generating any code, read [`references/common-pitfalls.md`](./references/common-pitfalls.md).**

This file documents real errors encountered during builder sessions — wrong API URLs,
incorrect field names, browser wallet gas issues, and more. Every pitfall listed there
has caused real failures. Avoid them.

---

## Reference Files

Read these on demand when generating code. **Always read the relevant reference
before generating code for that topic.**

| File | When to Read |
|---|---|
| **[`references/setup.md`](./references/setup.md)** | First-time setup — prerequisites, optional MCP doc-tool registration |
| **[`references/scaffold.md`](./references/scaffold.md)** | When starting a **new (greenfield) project** — recommended project layouts to scaffold |
| **[`references/common-pitfalls.md`](./references/common-pitfalls.md)** | **Before generating any code** — known errors and how to avoid them |
| **[`references/signing-patterns.md`](./references/signing-patterns.md)** | Before generating signing/wallet code — SDKs, libraries, chain-specific guidance |
| **[`references/chains/<chain>.md`](./references/chains/)** | Before generating signing/decoding code for a specific chain (e.g. `evm.md`, `solana.md`, `cosmos.md`, `stellar.md`) — per-chain transaction signing and decoding |
| **[`references/integration-patterns.md`](./references/integration-patterns.md)** | When user describes their product type — architecture per use case |
| **[`references/output-formats.md`](./references/output-formats.md)** | When generating UI code — display rules, number formatting |
| **[`references/policies.md`](./references/policies.md)** | Safety rules & guardrails |
| **[`references/api-limits.md`](./references/api-limits.md)** | Rate limits, pagination, and caching guidance |
| **[`references/dashboard-and-api-keys.md`](./references/dashboard-and-api-keys.md)** | How the dashboard/API key controls which yields & features are enabled — read when a yield "isn't available" or returns `400 not enabled` |
| **[`references/yield-types.md`](./references/yield-types.md)** | `GET /v1/yields` query params + the yield-type categories (high level; DTO is source of truth) |
| **[`references/transaction-lifecycle.md`](./references/transaction-lifecycle.md)** | End-to-end transaction flow: build → sign → broadcast → submit-hash → confirm. |
| **[`references/api-field-mapping.md`](./references/api-field-mapping.md)** | When wiring requests/responses — endpoint reference and the error envelope shape |
| **[`references/mcp-tools.md`](./references/mcp-tools.md)** | **Before invoking any MCP doc tool** — which tools are safe (doc tools) vs. which must never be called (action tools) |

---

## Calling the Earn API

Generated code calls the REST API directly in every language: `fetch` in
TypeScript/JavaScript, `requests` or `httpx` in Python, `net/http` in Go, and so on.

In TypeScript, put every call through one `earnApi` helper. Define it once, in server
code, and import it everywhere else; the samples in `references/` all use this helper
instead of defining their own. It sends the key in the `x-api-key` header, aborts the call
after `timeoutMs`, and turns any non-2xx response into an error.

When an error comes back, read `details.reason` first: it carries display text on most
`400`s. Field validation failures carry `validation.message[]` instead. `message` is the
fallback; on a `400` it is often only an error class name or `Bad Request Exception`.

```typescript
// earn-api.ts: import it only from server code, so the key never reaches the browser.
const EARN_API_URL = "https://api.yield.xyz";

function readApiKey(): string {
  const key = process.env.YIELD_API_KEY;
  if (!key) throw new Error("YIELD_API_KEY is not set in the server environment");
  return key;
}
const YIELD_API_KEY = readApiKey(); // fails at startup, not on the first request

export async function earnApi<T>(
  path: string,
  { timeoutMs = 15_000, ...init }: RequestInit & { timeoutMs?: number } = {},
): Promise<T> {
  const res = await fetch(`${EARN_API_URL}${path}`, {
    ...init,
    headers: { "x-api-key": YIELD_API_KEY, "Content-Type": "application/json" },
    signal: AbortSignal.timeout(timeoutMs),
  });
  const body = await res.json().catch(() => ({})); // some error responses have no body
  if (!res.ok) {
    const detail = body.details?.reason ?? (Array.isArray(body.validation?.message) ? body.validation.message.join("; ") : undefined) ?? body.message ?? res.statusText;
    throw new Error(`Earn API ${res.status} on ${path}: ${detail}`);
  }
  return body as T;
}

// Usage: list views page with offset and limit (see the pagination rule).
type YieldsPage = { items: { id: string; network: string }[]; total: number; offset: number; limit: number };
const { items, total } = await earnApi<YieldsPage>("/v1/yields?network=ethereum&limit=20");
```

The default `timeoutMs` of 15 seconds covers reads, action building and status polls.
Pass a shorter value for fast reads behind a UI and a longer one for chain-scan balance
calls; [`references/api-limits.md`](./references/api-limits.md) lists the timeout for each
kind of call.

Refer to `https://api.yield.xyz/docs.json` for the complete OpenAPI spec (or the
`yield_get_api_spec` tool), and see [github.com/stakekit/api-recipes](https://github.com/stakekit/api-recipes)
for runnable REST examples.
