# Safety Rules & Guardrails

Pre-execution checks, safety rules, and guardrail configuration for Yield.xyz
integrations.

> For **rate limits, key tiers, throttling, caching, and pagination**, see
> [`api-limits.md`](./api-limits.md). This file covers safety only.

---

## Safety rules & pre-execution checks

### Risk Profiles

The yield object carries its risk ratings. `GET /v1/yields/{id}` returns
`risk.ratings[]` (`YieldRiskSummaryDto`), one entry per rating provider:

```json
{
  "risk": {
    "ratings": [
      { "source": "credora", "rating": "AA", "score": 1 },
      { "source": "stakingRewards", "rating": "A-", "score": 2 }
    ]
  }
}
```

- `score` is on a **1–5 scale, where 1 is the lowest risk**, and it is comparable across
  sources. It is `null` when the provider's rating has no known score.
- `rating` is the provider's own label (for example `"AA"` or `"A-"`). Show it, but
  apply policy to `score`.
- `risk` can be missing, and `ratings` can be empty. Treat a yield with no scored rating
  as unrated, and decide your own policy for it (for example block it, or require manual
  review).

`GET /v1/yields/{id}/risk` returns the full provider detail (`YieldRiskDto`) if you want
to display it. The guardrail below does not need it.

### 6 Pre-Execution Checks

Before calling any action endpoint (`POST /v1/actions/enter`, `exit`, `manage`):

1. **Yield exists and is active**: Call `GET /v1/yields/{id}` and verify `status.enter` is `true`
2. **Amount within limits**: Check `mechanics.entryLimits.minimum` and `.maximum` on the yield. `mechanics.entryLimits` can be `null`, and each limit is `null` when there is none
3. **User has sufficient balance**: Verify the user's token balance covers the amount plus gas
4. **Read the schema**: Always read `mechanics.arguments.enter` (or `.exit`) to know required fields
5. **Validator is valid** (staking only): Use `GET /v1/yields/{id}/validators` — never hardcode
6. **Chain-specific args present**: Cosmos needs `cosmosPubKey`, Tron needs `tronResource`, etc.

### 7 Safety Rules

1. **Never modify `unsignedTransaction`** — sign exactly as returned by the API. Any modification will cause the transaction to fail or behave unexpectedly.
2. **Execute in `stepIndex` order** — multi-step transactions (e.g., EVM approve + deposit) must be executed sequentially. Wait for `CONFIRMED` status before proceeding.
3. **Always submit hash** — after broadcasting, call `PUT /v1/transactions/{txId}/submit-hash`. Without this, balances won't update.
4. **Amounts are human-readable** — pass `"100"` for 100 USDC, not `"100000000"`. The API handles decimal conversion.
5. **Use Shield for validation** — before signing, validate with `@yieldxyz/shield`: instantiate `const shield = new Shield()`, then call `shield.validate({ unsignedTransaction, yieldId, userAddress })`. It is **synchronous** (no `await`) and returns a `{ isValid, reason }` object, not a boolean — reject the transaction when `!result.isValid`.
6. **Handle pending actions** — after entering a position, check balances for `pendingActions`. These are follow-up transactions the user must complete (e.g., claiming rewards).
7. **Respect cooldown periods** — some yields have unbonding/cooldown periods. After `exit`, the balance moves to `"exiting"` status before becoming `"withdrawable"`.

### Configurable Guardrails

You can implement additional guardrails in your application:

```json
{
  "maxSingleTransactionUsd": 10000,
  "maxRiskScore": 3,
  "allowYieldsWithoutRating": false,
  "requireShieldValidation": true,
  "allowedNetworks": ["ethereum", "base", "arbitrum"],
  "requireUserConfirmation": true,
  "maxDailyVolumeUsd": 50000
}
```

`maxRiskScore` uses the same 1–5 scale as `risk.ratings[].score`, so `3` blocks any yield
that a provider scores 4 or 5.

#### Implementation Pattern

This uses `earnApi` from SKILL.md ("Calling the Earn API"). Building the action creates
an unsigned action and moves no funds. If a guardrail then rejects it, the action is
simply abandoned and never signed.

```typescript
import { Shield } from "@yieldxyz/shield";
import { earnApi } from "./earn-api"; // the helper from SKILL.md

type GuardrailConfig = {
  maxSingleTransactionUsd: number;
  maxRiskScore: number; // 1–5, where 1 is the lowest risk
  allowYieldsWithoutRating: boolean;
  requireShieldValidation: boolean;
  allowedNetworks: string[];
};

// Only the fields this check reads. Generate full types from the live spec.
type YieldDto = {
  id: string;
  network: string;
  status: { enter: boolean; exit: boolean };
  risk?: { ratings: { source: string; rating: string; score: number | null }[] } | null;
};
type ActionDto = {
  id: string;
  amountUsd: string | null;
  transactions: { id: string; stepIndex: number; unsignedTransaction: string }[];
};

async function executeWithGuardrails(params: {
  yieldId: string;
  amount: string;
  address: string;
  guardrails: GuardrailConfig;
}): Promise<ActionDto> {
  const yield_ = await earnApi<YieldDto>(`/v1/yields/${params.yieldId}`);
  if (!yield_.status.enter) {
    throw new Error(`Yield ${params.yieldId} is not accepting deposits`);
  }

  // risk.ratings[].score: 1–5, 1 is the lowest risk, null when the provider has no score.
  const scores = (yield_.risk?.ratings ?? [])
    .map((rating) => rating.score)
    .filter((score): score is number => score !== null);
  if (scores.length === 0) {
    if (!params.guardrails.allowYieldsWithoutRating) {
      throw new Error(`Yield ${params.yieldId} has no risk rating`);
    }
  } else {
    const worst = Math.max(...scores);
    if (worst > params.guardrails.maxRiskScore) {
      throw new Error(`Risk score ${worst} is above the maximum ${params.guardrails.maxRiskScore}`);
    }
  }

  if (!params.guardrails.allowedNetworks.includes(yield_.network)) {
    throw new Error(`Network ${yield_.network} not allowed`);
  }

  // Building the action moves no funds. Its `amountUsd` (a nullable string) is the USD
  // value of the amount; the yield's token object carries no price to compute it from.
  const action = await earnApi<ActionDto>("/v1/actions/enter", {
    method: "POST",
    body: JSON.stringify({
      yieldId: params.yieldId,
      address: params.address,
      arguments: { amount: params.amount }, // plus any field mechanics.arguments.enter requires
    }),
  });
  // A missing, empty or non-numeric USD value is an error, not a pass.
  const usdText = action.amountUsd?.trim() ?? "";
  const usdValue = Number(usdText);
  if (usdText === "" || !Number.isFinite(usdValue)) {
    throw new Error("No USD value for this amount; cannot apply maxSingleTransactionUsd");
  }
  if (usdValue > params.guardrails.maxSingleTransactionUsd) {
    throw new Error(`Transaction value $${usdValue} exceeds limit`);
  }

  if (params.guardrails.requireShieldValidation) {
    const shield = new Shield();
    for (const tx of action.transactions) {
      // validate() is synchronous and returns { isValid, reason }, not a boolean
      const result = shield.validate({
        unsignedTransaction: tx.unsignedTransaction,
        yieldId: params.yieldId,
        userAddress: params.address,
      });
      if (!result.isValid) {
        throw new Error(`Shield validation failed: ${result.reason ?? "unknown"}`);
      }
    }
  }

  return action; // safe to sign: every guardrail passed
}
```
