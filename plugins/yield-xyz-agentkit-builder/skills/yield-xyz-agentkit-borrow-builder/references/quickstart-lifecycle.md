# Borrow API Lifecycle

The full flow, in order: integrations → markets → positions → simulate → action → submit →
poll. Field names below match `https://borrow.yield.xyz/docs.json` at the time of
writing. Confirm them against the live spec before you generate code.

---

## Basics

| Item | Value |
|---|---|
| Base URL | `https://borrow.yield.xyz/v1` |
| Spec | `https://borrow.yield.xyz/docs.json` (public) |
| Auth | `x-api-key: <project API key>`, the same key as the Earn API. A missing, expired or rotated key returns `401`. |
| Rate limits | Per key. Over the limit, requests return `429`. Wait the number of seconds in the `Retry-After` response header, then retry. |
| Validation | Strict. Unknown fields in a body or query return `400`. |
| Pagination | `offset` (default `0`) and `limit` (default `25`, max `100`). Lists return `{ items, total, offset, limit }`. |
| Amounts | `amount` in human units (`"100"` is 100 USDC) or `amountRaw` in base units (`"100000000"`). Send one, never both. |
| Rates and ratios | Decimal strings: `"0.0567"` is 5.67%, `"0.80"` is 80%. |
| Errors | JSON with `statusCode`, `message`, `timestamp` and `path`. Field validation errors carry `validation.message[]`; other `400`s can carry `details` (read `details.reason`). |

| Status | Meaning | What the UI does |
|---|---|---|
| `400` | Validation, or a request the market cannot take. | Show `validation.message[]` or `details.reason`, falling back to `message`. |
| `401` | The key is missing, expired or rotated. | Stop and fix the key; do not retry. |
| `404` on submit | The transaction is unknown or belongs to another project. | Stop; check the transaction id and the key. |
| `412` | Insufficient balance, for example to repay the full debt or to wrap collateral. | Show the message and let the user change the amount. |
| `429` | Over the rate limit. | Wait for `Retry-After`, then retry. |
| `503` | An upstream or RPC failure on `actions` or `actions/simulate`, or a failed `signedPayload` broadcast on submit. | Retry the build or simulate later. After a failed broadcast, build a new action. |

```bash
export BORROW=https://borrow.yield.xyz/v1
export YIELD_API_KEY=<project key>
export ADDR=<user 0x address>
```

### The Client

Save as `borrow-api.ts`. The runner and the samples in this skill take the `api` it
returns as a parameter, so the same code runs on a server and in a browser.

```typescript
/** Thrown for any non-2xx response. `message` is the API's reason, ready to show. */
export class BorrowApiError extends Error {
  constructor(
    readonly status: number,
    message: string,
    readonly retryAfterSeconds: number | undefined,
  ) {
    super(message);
    this.name = "BorrowApiError";
  }
}

export type BorrowApi = <T>(path: string, init?: RequestInit) => Promise<T>;

export function createBorrowApi(options: {
  baseUrl: string;
  headers?: Record<string, string>;
}): BorrowApi {
  return async <T>(path: string, init: RequestInit = {}): Promise<T> => {
    const response = await fetch(`${options.baseUrl}${path}`, {
      ...init,
      headers: { "content-type": "application/json", ...options.headers, ...init.headers },
    });
    const body = await response.json().catch(() => undefined);
    if (!response.ok) {
      const detail =
        body?.details?.reason ??
        (Array.isArray(body?.validation?.message) ? body.validation.message.join("; ") : undefined) ??
        body?.message ??
        response.statusText;
      const retryAfter = Number(response.headers.get("retry-after"));
      throw new BorrowApiError(
        response.status,
        `Borrow API ${response.status} on ${path}: ${detail}`,
        Number.isFinite(retryAfter) && retryAfter > 0 ? retryAfter : undefined,
      );
    }
    return body as T;
  };
}

/** Reads a required environment variable at startup. */
export function requireEnv(name: string): string {
  const value = process.env[name];
  if (value === undefined || value === "") throw new Error(`${name} is not set`);
  return value;
}
```

On a server, the key comes from a server-only environment variable, and a missing key
stops the process at startup:

```typescript
import { createBorrowApi, requireEnv } from "./borrow-api";

export const borrowApi = createBorrowApi({
  baseUrl: "https://borrow.yield.xyz/v1",
  headers: { "x-api-key": requireEnv("YIELD_API_KEY") },
});
```

In a browser, call your own backend route, which adds the key on the server:

```typescript
export const borrowApi = createBorrowApi({ baseUrl: "/api/borrow" });
```

### Next.js Route Handler

This route forwards only the Borrow routes a browser app needs and adds `x-api-key` from a
server-only variable. Put your own session check and rate limit in front of it if the app
has accounts.

```typescript
// app/api/borrow/[...path]/route.ts (Next.js 15 or later; on 14, `params` is a plain object)
import { requireEnv } from "@/lib/borrow-api"; // wherever you saved borrow-api.ts

const BORROW_API = "https://borrow.yield.xyz/v1";
const API_KEY = requireEnv("YIELD_API_KEY"); // server-only: no NEXT_PUBLIC_ prefix

const ALLOWED = {
  GET: [/^integrations(\/[^/]+)?$/, /^markets(\/[^/]+)?$/, /^positions(\/liquidations)?$/, /^actions(\/[^/]+)?$/],
  POST: [/^actions(\/simulate)?$/, /^transactions\/[^/]+\/submit$/],
} as const;

type Context = { params: Promise<{ path: string[] }> };

async function forward(method: keyof typeof ALLOWED, request: Request, context: Context): Promise<Response> {
  const { path } = await context.params;
  const joined = path.join("/");
  if (path.some((segment) => segment === "" || segment === "." || segment === "..") ||
      !ALLOWED[method].some((pattern) => pattern.test(joined))) {
    return Response.json({ message: "Not found" }, { status: 404 });
  }
  const upstream = await fetch(
    `${BORROW_API}/${path.map(encodeURIComponent).join("/")}${new URL(request.url).search}`,
    {
      method,
      headers: { "x-api-key": API_KEY, "content-type": "application/json" },
      ...(method === "POST" ? { body: await request.text() } : {}),
      cache: "no-store",
    },
  );
  const headers = new Headers({ "content-type": "application/json" });
  const retryAfter = upstream.headers.get("retry-after");
  if (retryAfter !== null) headers.set("retry-after", retryAfter);
  return new Response(await upstream.text(), { status: upstream.status, headers });
}

export const GET = (request: Request, context: Context) => forward("GET", request, context);
export const POST = (request: Request, context: Context) => forward("POST", request, context);
```

It forwards `GET` for `integrations[/id]`, `markets[/id]`, `positions`,
`positions/liquidations` and `actions[/id]`, and `POST` for `actions`, `actions/simulate`
and `transactions/{id}/submit`. Everything else returns `404`. For another framework,
write the same allowlist in its route or middleware.

---

## 1. Integrations

```bash
curl -s "$BORROW/integrations" -H "x-api-key: $YIELD_API_KEY"
curl -s "$BORROW/integrations/morpho-blue-borrow" -H "x-api-key: $YIELD_API_KEY"
```

Each item has `id`, `providerId`, `name`, `networks[]`, `metadata` (`description`,
`externalLink`, `logoURI`) and `actions[]`. Each action has `id`, `label` and `schema`, a
JSON Schema of the `args` it accepts. Read `networks[]` and `actions[]` at runtime.

| `integrationId` | Market type | Actions |
|---|---|---|
| `aave-borrow` | `pool` | `supply`, `borrow`, `repay`, `withdraw`, `enableCollateral`, `disableCollateral` |
| `sparklend-borrow` | `pool` | same as Aave |
| `morpho-blue-borrow` | `isolated` | `supply`, `borrow`, `repay`, `withdraw` |
| `lista-borrow` | `isolated` | `supply`, `borrow`, `repay`, `withdraw` |

The list can include other integrations, such as a testnet integration. Build on the four
above, on the EVM networks their `networks[]` lists.

The spec also lists a `supplyAndBorrow` action and a `blueBundleOriginationFeeBps` market
field; ignore them and use `borrow` with a collateral leg.

## 2. Markets

```bash
# Markets on the project's default list (default scope)
curl -s "$BORROW/markets?integrationId=aave-borrow&network=base" -H "x-api-key: $YIELD_API_KEY"

# Every market, to browse and pick ids
curl -s "$BORROW/markets?integrationId=morpho-blue-borrow&network=base&scope=all&limit=100" \
  -H "x-api-key: $YIELD_API_KEY"

# One market
curl -s "$BORROW/markets/$MARKET_ID" -H "x-api-key: $YIELD_API_KEY"
```

Query parameters: `integrationId`, `network`, `scope` (`enabled` by default, or `all`),
`offset` and `limit`. With `scope=enabled` and no markets enabled for the project yet, the
response is an empty list (`total: 0`), not an error. `GET /v1/markets/{marketId}` returns
`404` for an unknown or inactive market. Market fields, and what "enabled" does and does
not do, are in [`markets-positions.md`](./markets-positions.md).

## 3. Positions

```bash
curl -s "$BORROW/positions?integrationId=aave-borrow&network=base&address=$ADDR" \
  -H "x-api-key: $YIELD_API_KEY"
```

All three parameters are required. One call covers one integration on one network. Pool
and isolated markets report risk in different fields; see
[`markets-positions.md`](./markets-positions.md).

## 4. Simulate

`POST /v1/actions/simulate` takes the same body as `POST /v1/actions`, creates nothing,
and returns `200` with:

- `gas`: `amount` (total native-token cost, `null` unless every transaction has an
  estimate), `token`, and `transactions[]` with `amount`, `token`, `gasLimit` and `type`
  for each transaction that has an estimate.
- `outcome`: the predicted risk fields (`currentHealthFactor`, `predictedHealthFactor`,
  `currentLtv`, `predictedLtv`, `liquidationThreshold`, `predictedTotalSupplyUsd`,
  `predictedTotalDebtUsd`, plus fee fields where they apply).

Call simulate while the user edits an amount, debounced, and create the action only when
the user confirms. `predictedHealthFactor` is `null` when no debt remains after the
action; apply the health-factor rule in SKILL.md.

## 5. Build an Action

Every action is `POST /v1/actions` with one envelope:

```json
{
  "integrationId": "aave-borrow",
  "action": "borrow",
  "address": "0x...",
  "args": { "marketId": "<id from GET /v1/markets>", "amount": "100" }
}
```

The network comes from the market, so do not send it. `args` fields: `marketId`
(required), `amount` or `amountRaw`, `tokenAddress`, `collateralTokenAddress`,
`collateralAmount` or `collateralAmountRaw`, `repayAll`, and `borrowAmount` with
`targetLtv`.

| Action | Arguments |
|---|---|
| `supply` | `amount` or `amountRaw`, or instead `borrowAmount` + `targetLtv` (the API derives the collateral and returns it in `metadata.effectiveCollateralAmount`). Pool markets: `tokenAddress` required, one of the market's `collateralTokens[]`. Isolated markets: leave `tokenAddress` out. |
| `borrow` | `amount` or `amountRaw` (what the user receives). Optional collateral leg: `collateralAmount` or `collateralAmountRaw`, plus `collateralTokenAddress` on pool markets. `tokenAddress` optional; if sent, it must equal `loanToken.address`. |
| `repay` | `amount`, `amountRaw` or `repayAll: true` (never with an amount). Optional collateral leg to withdraw after the repay, with the same rules as `borrow`. |
| `withdraw` | `amount` or `amountRaw`. Pool markets: `tokenAddress` required. |
| `enableCollateral`, `disableCollateral` | `tokenAddress` (a collateral token of the market). Pool markets only. |

Rules the API enforces with `400`: `borrowAmount` and `targetLtv` only on `supply` and only
together; `targetLtv` above zero and not above the market's `maxLtv`; amounts greater than
zero; `repayAll` only on `repay`. `supply`, `borrow` and `enableCollateral` need an active
market; `repay`, `withdraw` and `disableCollateral` also work on a market that is no longer
active, so users can always exit.

Supply collateral and borrow in one action (Morpho Blue; the market fixes the collateral):

```bash
curl -s -X POST "$BORROW/actions" -H "x-api-key: $YIELD_API_KEY" -H "content-type: application/json" -d '{
  "integrationId": "morpho-blue-borrow",
  "action": "borrow",
  "address": "'"$ADDR"'",
  "args": { "marketId": "<market id>", "amount": "100", "collateralAmount": "0.002" }
}'
```

The same on Aave, where the collateral is one of the market's `collateralTokens[]`:

```json
{ "integrationId": "aave-borrow", "action": "borrow", "address": "0x...",
  "args": { "marketId": "<Aave USDC market id>", "amount": "100",
            "collateralTokenAddress": "<collateralTokens[].token.address>", "collateralAmount": "0.05" } }
```

Full repay:

```json
{ "integrationId": "morpho-blue-borrow", "action": "repay", "address": "0x...",
  "args": { "marketId": "<market id>", "repayAll": true } }
```

`repayAll` clears the debt including accrued interest. It approves the maximum allowance
for the loan token because debt grows until the transaction lands, and it returns `412`
when the wallet holds less of the loan token than the debt, so keep a small buffer above
`debtBalances[].balance`. An `amount` at or above the on-chain debt also counts as a full
repay.

### The Response

`201` with `id`, `integrationId`, `action`, `address`, `status` (`CREATED`),
`transactions[]`, `hasNextStep`, `currentStep`, `totalSteps`, `rawArguments`, `metadata`
and `createdAt`. `metadata` is optional, so handle its absence.

Each item in `transactions[]` has `id`, `network`, `chainId` (a string, such as `"8453"`),
`type`, `status`, `address`, `signingFormat` (`EVM_TRANSACTION`) and `signablePayload`.
See [`signing.md`](./signing.md) for the payload.

Every action returns all of its transactions up front, in signing order. The spec
documents `POST /v1/actions/{id}/step`; no Borrow action uses it today. The runner below
throws `unsupported multi-step action` if `hasNextStep` is ever `true`.

### Transaction Order

| Flow | `transactions[]` |
|---|---|
| Supply, pool | `APPROVAL`?, `SUPPLY` |
| Supply, isolated | `WRAP`? (Morpho Blue, wrapped native collateral), `APPROVAL`?, `SUPPLY`. A Lista native-collateral `SUPPLY` sends the native token as `value` and needs no `APPROVAL`. |
| Borrow | `BORROW` |
| Borrow with a collateral leg | The supply transactions above, then `BORROW` |
| Borrow, Morpho Blue with fees | `AUTHORIZE`?, the supply transactions for a collateral leg, `BORROW`, `DEAUTHORIZE`? |
| Borrow, Morpho Blue with some fee configurations | `AUTHORIZE`?, `APPROVAL`?, one `BUNDLE` that supplies any collateral leg and borrows, `DEAUTHORIZE`? |
| Repay | `APPROVAL`?, `REPAY`, then `WITHDRAW` with a collateral leg; on Morpho Blue also `UNWRAP`? and `DEAUTHORIZE`? |
| Withdraw | `WITHDRAW`, then `UNWRAP`? (Morpho Blue, wrapped native) and `DEAUTHORIZE`? (Morpho Blue, closing the last position) |
| Collateral toggle | `ENABLE_COLLATERAL` or `DISABLE_COLLATERAL` |

`?` means only when needed, for example an `APPROVAL` only when the allowance is short.
The fee transactions are explained in [`fees.md`](./fees.md). Sign every transaction you
receive, in order, and do not reject a type you do not recognize.

## 6. Submit

For each transaction, sign it and then call:

```bash
# You broadcast the transaction yourself and report its hash
curl -s -X POST "$BORROW/transactions/$TRANSACTION_ID/submit" \
  -H "x-api-key: $YIELD_API_KEY" -H "content-type: application/json" \
  -d '{ "transactionHash": "0x<64 hex characters>" }'

# Or Yield.xyz broadcasts your signed transaction
curl -s -X POST "$BORROW/transactions/$TRANSACTION_ID/submit" \
  -H "x-api-key: $YIELD_API_KEY" -H "content-type: application/json" \
  -d '{ "signedPayload": "0x<serialized signed transaction>" }'
```

Send exactly one of the two fields. The response is `200` with `transactionHash`, `link`
(a block explorer URL) and `status` (`BROADCASTED`).

- A transaction can be submitted once, while its status is `CREATED`. A second submit
  returns `400` with a message ending in its current status, such as
  `Status: BROADCASTED`.
- With `transactionHash`, the wallet has already broadcast before you call submit. Save
  the hash before calling submit, so a failed call or a reload submits the saved hash
  instead of signing again. The runner below does this.
- When Yield.xyz fails to broadcast a `signedPayload`, the call returns `503` and the
  transaction becomes `FAILED`. Build a new action.
- There is no `GET /v1/transactions/{id}`. Track progress through the action.

## 7. Poll

```bash
curl -s "$BORROW/actions/$ACTION_ID" -H "x-api-key: $YIELD_API_KEY"
```

Poll every 2 to 5 seconds, backing off to about 10 seconds on slow chains. Wait for the
submitted transaction to reach `CONFIRMED` before you sign the next one.

| Action status | Meaning |
|---|---|
| `CREATED` | Nothing submitted yet, or a submitted transaction confirmed and others remain. The next transaction is ready to sign. |
| `PROCESSING` | A submitted transaction is waiting to confirm. |
| `SUCCESS` | Every transaction confirmed. Final. |
| `FAILED` | A transaction failed on chain. Final. |
| `STALE` | See below. Not a failure. |

After about 30 minutes unconfirmed the action becomes `STALE`. It still settles if the
transaction confirms, but checks stop after 7 days, so a transaction that never lands
leaves the action `STALE` permanently.

| Transaction status | Meaning |
|---|---|
| `CREATED` | Built, not submitted. The only status a transaction can be submitted from. |
| `BROADCASTED` | Submitted, waiting for confirmation. |
| `CONFIRMED` | Confirmed on chain. |
| `FAILED` | Broadcast or on-chain execution failed. |

The spec's enums declare more values (`WAITING_FOR_NEXT`, `CANCELED`, `PENDING`,
`SKIPPED` and others) that Borrow does not return; handle them without crashing. Decide
on the transaction's own status, not only the action's: after a failed broadcast through
`signedPayload` the transaction is `FAILED` while the action can still read `CREATED`.

After `SUCCESS`, read `GET /v1/positions` again. `GET /v1/actions?address=0x...` lists a
wallet's actions, with `integrationId`, `network`, `action`, `status` and `statuses`
filters; `statuses` takes a comma-separated list such as `CREATED,PROCESSING,STALE`.

---

## A Resumable Runner (TypeScript)

Save as `borrow-runner.ts`. It signs and submits one transaction at a time and waits for
each to confirm. It starts from the action's current state, so calling it again with the
same action id resumes after a restart or a reload. Pass the `api` from `borrow-api.ts`, a
`signAndSend` from [`signing.md`](./signing.md) and a store.

It never signs a transaction twice:

- It records a "signing started" marker before it asks the signer, and saves the hash (or
  the signed payload) under the transaction id before it calls submit.
- On resume, a `CREATED` transaction with a saved submission is submitted again with the
  same body instead of being signed.
- A marker without a saved submission means the wallet may have sent the transaction
  before the app lost track of it. The runner returns `check-wallet` instead of prompting
  again; after the user has checked their wallet activity, pass `forceSign: true` to sign
  anyway.
- Submit is retried with the same body on network errors, `429` and `5xx`, a bounded
  number of times, and a `400` saying the transaction is already `BROADCASTED` or
  `CONFIRMED` counts as done. Every poll is retried the same way.

The store is an interface with `get` and `set`: `browserStore` uses `localStorage`,
`memoryStore` is for tests and scripts, and a server should back it with its database.

```typescript
import { BorrowApiError, type BorrowApi } from "./borrow-api";

export type BorrowTransaction = {
  id: string;
  network: string;
  chainId: string;
  type: string;
  status: string;
  address: string;
  signingFormat?: string;
  signablePayload?: string | Record<string, unknown>;
};

export type BorrowAction = {
  id: string;
  integrationId: string;
  action: string;
  address: string;
  status: string;
  transactions: BorrowTransaction[];
  hasNextStep: boolean;
  rawArguments?: Record<string, unknown>;
  metadata?: Record<string, unknown>;
};

/** Throw from a signer when a check fails before anything reaches the wallet. */
export class NotSentError extends Error {
  override name = "NotSentError";
}

export type Submission = { transactionHash: string } | { signedPayload: string };
export type SignAndSend = (transaction: BorrowTransaction) => Promise<Submission>;

/** Where the runner remembers what it signed. Use localStorage in a browser, your database on a server. */
export type SubmissionStore = {
  get(key: string): string | undefined | Promise<string | undefined>;
  set(key: string, value: string): void | Promise<void>;
};

export function memoryStore(): SubmissionStore {
  const entries = new Map<string, string>();
  return { get: (key) => entries.get(key), set: (key, value) => void entries.set(key, value) };
}

export const browserStore: SubmissionStore = {
  get: (key) => localStorage.getItem(`borrow:${key}`) ?? undefined,
  set: (key, value) => localStorage.setItem(`borrow:${key}`, value),
};

export type RunResult =
  | { kind: "success"; action: BorrowAction }
  /** A transaction failed. Build a new action. */
  | { kind: "failed"; action: BorrowAction; transaction: BorrowTransaction }
  /** The user declined in the wallet. Offer "Try again". */
  | { kind: "rejected"; action: BorrowAction; transaction: BorrowTransaction }
  /** Not confirmed yet. Show it as pending and run again later with the same action id. */
  | { kind: "delayed"; action: BorrowAction; transaction: BorrowTransaction }
  /** Signing started earlier but no hash was saved. Ask the user to check their wallet activity. */
  | { kind: "check-wallet"; action: BorrowAction; transaction: BorrowTransaction };

export type RunOptions = {
  pollMs?: number;
  /** How long to wait for one transaction before returning `delayed`. */
  waitMs?: number;
  /** Sign again even though an earlier signing left no hash. Only after the user checked their wallet. */
  forceSign?: boolean;
  onUpdate?: (action: BorrowAction) => void;
};

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));
const DONE = new Set(["CONFIRMED", "SKIPPED"]);
const ALREADY_SUBMITTED = /Status: (BROADCASTED|CONFIRMED)\b/;

/** Retries network errors, 429 (after Retry-After) and 5xx, a bounded number of times. */
async function withRetry<T>(call: () => Promise<T>, attempts = 4): Promise<T> {
  for (let attempt = 1; ; attempt++) {
    try {
      return await call();
    } catch (error) {
      const status = error instanceof BorrowApiError ? error.status : undefined;
      const retryable = status === undefined || status === 429 || status >= 500;
      if (!retryable || attempt >= attempts) throw error;
      const retryAfter = error instanceof BorrowApiError ? error.retryAfterSeconds : undefined;
      await sleep(retryAfter !== undefined ? retryAfter * 1_000 : 1_000 * 2 ** attempt);
    }
  }
}

function isUserRejection(error: unknown): boolean {
  for (let current: unknown = error; current instanceof Error; current = current.cause) {
    if (current.name === "UserRejectedRequestError" || ("code" in current && current.code === 4001)) {
      return true;
    }
  }
  return false;
}

async function submit(api: BorrowApi, transactionId: string, submission: Submission): Promise<void> {
  try {
    await withRetry(() =>
      api(`/transactions/${transactionId}/submit`, { method: "POST", body: JSON.stringify(submission) }),
    );
  } catch (error) {
    // A retry after a lost response finds the transaction already submitted: that is success.
    if (error instanceof BorrowApiError && error.status === 400 && ALREADY_SUBMITTED.test(error.message)) {
      return;
    }
    throw error;
  }
}

export async function runBorrowAction(
  api: BorrowApi,
  actionId: string,
  signAndSend: SignAndSend,
  store: SubmissionStore,
  options: RunOptions = {},
): Promise<RunResult> {
  const pollMs = options.pollMs ?? 3_000;
  const waitMs = options.waitMs ?? 30 * 60_000;
  const getAction = () => withRetry(() => api<BorrowAction>(`/actions/${actionId}`));
  let action = await getAction();
  if (action.hasNextStep) throw new Error("unsupported multi-step action");

  for (const { id } of action.transactions) {
    let transaction = action.transactions.find((t) => t.id === id)!;
    if (DONE.has(transaction.status)) continue;
    if (transaction.status === "FAILED") return { kind: "failed", action, transaction };

    if (transaction.status === "CREATED") {
      const saved = await store.get(`submission:${id}`);
      let submission: Submission;
      if (saved) {
        // Signed (and possibly broadcast) before a crash or reload: report it, never sign again.
        submission = JSON.parse(saved) as Submission;
      } else {
        if ((await store.get(`signing:${id}`)) && !options.forceSign) {
          return { kind: "check-wallet", action, transaction };
        }
        await store.set(`signing:${id}`, new Date().toISOString());
        try {
          submission = await signAndSend(transaction);
        } catch (error) {
          const rejected = isUserRejection(error);
          if (!rejected && !(error instanceof NotSentError)) throw error; // it may have been broadcast
          await store.set(`signing:${id}`, "");
          if (!rejected) throw error;
          return { kind: "rejected", action, transaction };
        }
        await store.set(`submission:${id}`, JSON.stringify(submission));
      }
      try {
        await submit(api, id, submission);
      } catch (error) {
        action = await getAction();
        transaction = action.transactions.find((t) => t.id === id)!;
        if (transaction.status === "FAILED") return { kind: "failed", action, transaction };
        throw error;
      }
    }

    const deadline = Date.now() + waitMs;
    while (true) {
      action = await getAction();
      options.onUpdate?.(action);
      transaction = action.transactions.find((t) => t.id === id)!;
      if (DONE.has(transaction.status)) break;
      if (transaction.status === "FAILED" || action.status === "FAILED") {
        return { kind: "failed", action, transaction };
      }
      if (Date.now() > deadline) return { kind: "delayed", action, transaction };
      await sleep(pollMs);
    }
  }
  return { kind: "success", action: await getAction() };
}
```

What to show for each result:

| `kind` | UI |
|---|---|
| `success` | Done. Read positions again. |
| `failed` | Failed. Build a new action. |
| `rejected` | The user declined in the wallet. Show "Try again", not a failure. |
| `delayed` | Pending. Keep the action id and offer to resume; the transaction can still confirm. |
| `check-wallet` | Ask the user to check their wallet activity. If the transaction is there, wait for it and then read positions; if not, run again with `forceSign: true`. |

Usage on a server:

```typescript
import { createBorrowApi, requireEnv } from "./borrow-api";
import { memoryStore, runBorrowAction, type BorrowAction } from "./borrow-runner";
import { signAndSend } from "./viem-signer";

// Server: the key comes from a server-only environment variable.
export const borrowApi = createBorrowApi({
  baseUrl: "https://borrow.yield.xyz/v1",
  headers: { "x-api-key": requireEnv("YIELD_API_KEY") },
});

const store = memoryStore(); // in production, back this with your database

export async function borrowExample(userAddress: string, marketId: string) {
  const created = await borrowApi<BorrowAction>("/actions", {
    method: "POST",
    body: JSON.stringify({
      integrationId: "morpho-blue-borrow",
      action: "borrow",
      address: userAddress,
      args: { marketId, amount: "100", collateralAmount: "0.002" },
    }),
  });
  // Show created.metadata?.predictedHealthFactor and get the user's confirmation first.
  const result = await runBorrowAction(borrowApi, created.id, signAndSend, store);
  switch (result.kind) {
    case "success": return result.action;
    case "delayed": return result.action; // pending: run again later with created.id
    default: throw new Error(`${result.kind}: ${result.transaction.type} ${result.transaction.id}`);
  }
}
```

If a transaction reverts because the position changed between build and sign, build a
new action.
