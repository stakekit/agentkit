# Integration Patterns by Product Type

Architecture guidance for different types of Yield.xyz Earn API integrations.
Read the section that matches the user's product type.

For all patterns: always fetch the live OpenAPI spec (`https://api.yield.xyz/docs.json`)
before generating code. Do not hardcode field names from this file.

---

## Custody Platform

**Approach:** Direct REST API with server-side signing

Custody platforms manage keys on behalf of users and need full control over the transaction lifecycle.

### Architecture
```
User Dashboard -> Your Backend -> Yield.xyz Earn API -> Your Signing Infrastructure -> Blockchain
```

### Key Considerations
- **Server-side signing:** You control the keys — use ethers.js, viem, or web3.js (see `signing-patterns.md`)
- **Multi-chain support:** Use `GET /v1/yields?network=X` to discover available yields per chain
- **Fee monetization:** Set up FeeWrapper contracts (EVM) or atomic fee transfers (non-EVM) via the Programmatic Access API
- **Shield validation:** Always validate before signing with `@yieldxyz/shield`
- **Audit trail:** Log every action, transaction hash, and submit-hash call

### API Flow
1. `GET /v1/yields` — discover available yields for your supported chains
2. `GET /v1/yields/{yieldId}` — read mechanics and arguments schema
3. `POST /v1/actions/enter` — get unsigned transactions
4. Validate with Shield -> Sign with your HSM/KMS -> Broadcast
5. `PUT /v1/transactions/{txId}/submit-hash` — report hash
6. `POST /v1/yields/balances` — track positions

---

## Consumer Wallet

**Approach:** Widget component, or REST calls with `fetch` for a custom UI

Consumer wallets need a seamless UX with client-side signing (user controls keys).

### Architecture
```
Mobile/Web App -> Your backend route (holds the key) -> Yield.xyz Earn API
       |
User signs locally (browser wallet)
```

### Key Considerations
- **Client-side signing:** User signs with their own wallet — see `signing-patterns.md` for the recommended wallet SDK per wallet
- **Widget option:** Use `@stakekit/widget`, a drop-in React component
- **Multi-wallet support:** Use wagmi + RainbowKit or Web3Modal for supporting multiple wallets with one integration
- **Chain detection:** Use the connected wallet's chain to filter relevant yields
- **User-friendly amounts:** The API uses human-readable amounts — display as-is
- **Browser wallet quirks:** See `common-pitfalls.md` entries #4, #5, #11

### Widget Integration
The `@stakekit/widget` is a pre-built React component that handles the entire yield
flow — discovery, entry, exit, and management. No need to call the API directly.

```tsx
import "@stakekit/widget/style.css";
import { SKApp, darkTheme } from "@stakekit/widget";

function YieldPage() {
  // The widget runs with the key in the browser by design; read it from an env var.
  return <SKApp apiKey={import.meta.env.VITE_YIELD_API_KEY} theme={darkTheme} />;
}
```

The React component is `SKApp` (requires React 19+). For non-React apps use the bundled
build (`renderSKWidget` from `@stakekit/widget/bundle`). Refer to the widget docs, the
[widget on npm](https://www.npmjs.com/package/@stakekit/widget), and the
[widget repo](https://github.com/stakekit/widget) for installation and configuration.

#### Bring your own signing infra (skip connect-wallet)

By default `SKApp` renders its own connect-wallet UI (wagmi/RainbowKit connectors).
**If you already have the user's address and your own signer** — a custody/HSM backend,
an embedded or agent wallet (Privy/MoonPay/etc.), or a host app that manages the wallet —
pass the **`externalProviders`** prop. This **skips the connection step entirely**: the
widget uses the address and signer you supply instead of asking the user to connect.

```tsx
import "@stakekit/widget/style.css";
import { SKApp, darkTheme } from "@stakekit/widget";

<SKApp
  apiKey={import.meta.env.VITE_YIELD_API_KEY}
  theme={darkTheme}
  externalProviders={{
    type: "generic",
    currentAddress: userAddress,        // the address YOU already have
    currentChain: 1,                    // optional initial chain (SupportedSKChainIds)
    supportedChainIds: [1, 8453],       // optional allow-list
    provider: {
      // YOUR signer/infra implements this — the widget never sees keys.
      signMessage: (message) => mySigner.signMessage(message),       // -> signature string
      switchChain: async (chainId) => { /* point your signer at chainId */ },
      // optional: let the widget poll for a receipt
      getTransactionReceipt: async (txHash) => ({ transactionHash: txHash }),
      // the widget hands you a DECODED tx + metadata; you sign AND broadcast,
      // then return the on-chain hash.
      sendTransaction: async (skTx, txMeta) => {
        // skTx is a discriminated union by chain: { type: "evm" | "solana" | "ton" | "tron" | "bittensor", tx }
        // txMeta carries { txId, txType, actionId, actionType, amount, inputToken, providersDetails }
        const txHash = await myInfra.signAndBroadcast(skTx);
        return { type: "success", txHash };   // or { type: "error", error } or just the hash string
      },
    },
  }}
/>;
```

Key points for this path:
- `externalProviders.provider` is the `SKWallet` interface: `signMessage`, `switchChain`,
  optional `getTransactionReceipt`, and `sendTransaction(skTx, txMeta)`. **Your code does the
  signing and broadcasting** inside `sendTransaction` and returns the hash — the widget then
  handles the submit-hash/tracking for you. You never hand keys to the widget.
- `currentAddress` is the address the widget operates on; update it (re-render with a new
  value) when your wallet switches accounts.
- `skTx` is already decoded per chain (`evm`/`solana`/`ton`/`tron`/`bittensor`) — sign it
  as-is; don't mutate it (same rule as raw `unsignedTransaction`).
- **Theming:** `SKApp` accepts a `theme` prop (a `ThemeWrapperTheme` object — use the
  exported `darkTheme`/`lightTheme`, or supply a custom theme to match your brand) plus
  `tokenIconMapping`/`chainIconMapping` to override token/chain icons. Restyle the widget
  with these props instead of forking it.
- Related props: `disableInjectedProviderDiscovery` (stop the widget probing for injected
  wallets when you supply your own), `validatorsConfig` (allow/block/prefer validators per
  chain), and `mapWalletListFn`/`mapWalletFn` (customize the connector list *if* you do use
  the built-in connect flow).
- **React Native / WebView host:** use [`@stakekit/use-inject-provider`](https://www.npmjs.com/package/@stakekit/use-inject-provider) — pass your
  wallet's EIP-1193 provider + the WebView ref to `useInjectProvider`, and it returns
  `injectedJavaScript` + `onMessage` for the `react-native-webview` `WebView`. This also
  skips the connection step.

### REST Integration (More Control)

This uses `earnApi` from SKILL.md ("Calling the Earn API"). Run it in your backend, such
as an API route, so the key stays on the server; the browser calls that route.

```typescript
import { earnApi } from "./earn-api"; // the helper from SKILL.md

const { items: yields } = await earnApi<YieldsPage>(
  "/v1/yields?network=ethereum&token=ETH&limit=20",
);

const action = await earnApi<ActionDto>("/v1/actions/enter", {
  method: "POST",
  body: JSON.stringify({
    yieldId: "ethereum-eth-lido-staking",
    address: userAddress,
    arguments: { amount: "1.0" },
  }),
});
// Return action.transactions to the browser so the user can sign them
```

---

## Neobank / Fintech

**Approach:** REST API with Programmatic Access API for project management

Neobanks need white-label yield with fee monetization and multi-tenant support.

### Architecture
```
Your App -> Your Backend -> Yield.xyz Earn API (per-tenant API keys)
                              |
                    Programmatic Access API (project management)
```

### Key Considerations
- **Multi-tenant:** Use the Programmatic Access API to create per-customer or per-product API keys
- **Fee monetization:** Configure deposit fees (0.2-0.8%), performance fees (10-30%), and management fees (1-5%) via the Programmatic Access API
- **Allocator Vaults (OAVs):** Use for automated multi-strategy allocation with Smart Routing
- **Compliance:** Implement guardrails for allowed networks, risk levels, and transaction limits
- **Reporting:** Use `POST /v1/yields/balances` to generate portfolio reports
- **Common pitfalls:** See `common-pitfalls.md` — especially entries #1, #2, #6

### Fee Setup

Fees (deposit / performance / management) are configured **per-project in the dashboard**
(or via the separate Programmatic Access API — a different base URL; confirm the exact
shape with the Yield team) and applied **server-side** to the actions built for your key.
There is **no public `fee-config` REST body to POST** on `api.yield.xyz`. See
`dashboard-and-api-keys.md`. Once configured, the fee transactions show up automatically
in the `transactions[]` returned by `POST /v1/actions/enter` — you don't pass fee
percentages in the request.

---

## Yield Aggregator

**Approach:** REST API with extensive yield discovery

Aggregators need to compare yields across protocols and optimize allocation.

### Architecture
```
Your Frontend -> Your Backend -> Yield.xyz Earn API
                                    |
                          Compare all yields -> Auto-allocate
```

### Key Considerations
- **Yield discovery:** Use `GET /v1/yields` with filters to find all available opportunities. Pass `network`, `token`, `type`, `provider` as API query params — never fetch-all and filter client-side.
- **APY comparison:** Pass `sort` as an API query param (e.g. `?sort=rewardRateDesc` — the `YieldSortingOption` enum value for APY descending; there is no `apy` sort key. Check the live spec via `yield_get_api_spec({ endpoint: "/v1/yields" })` for the full set of supported sort values). **Do NOT** fetch the paginated response and then `.sort()` on the client — that produces wrong results across pages and defeats pagination. Client-side sort is only acceptable if the live spec shows no `sort` param exists, which is rare.
- **Text search:** If users can type a protocol / token name, pass `search=` (or whatever the live spec calls it) through to the API rather than a client-side `.toLowerCase().includes(...)`.
- **Risk scoring:** Factor in protocol risk, TVL, and audit status from the yield response
- **Auto-rebalancing:** Periodically check APYs and move funds to higher-yielding opportunities
- **Cache aggressively:** Yield metadata doesn't change frequently — cache for 5-15 minutes

---

## RWA / KYC Builder Flow

Tokenized real-world-asset yields are often **KYC/accreditation gated** — the issuer
requires the wallet to be verified before it can enter the position. Build the gate
into the flow; don't let the user reach a signing step they'll be rejected at.

### Flow
1. **Discover RWA yields:** `GET /v1/yields?type=real_world_asset` (snake_case — see `yield-types.md`).
2. **Check KYC status for the user's wallet** on a gated yield:
   `GET /v1/yields/{yieldId}/kyc/status?address=0x...`
3. **Read the `KycStatusResponseDto`** — `{ kycStatus, authorizeUrl? }`, where
   `kycStatus` is one of: `not_required | not_started | pending | approved | rejected`.
4. **Gate the Enter action:** only allow entry once `kycStatus === "approved"`.
   For any other status, redirect the user to `authorizeUrl` (the issuer's KYC portal)
   to complete verification instead of presenting an Enter button.

### Example (verified live)
```
GET /v1/yields/ethereum-usdc-securitize-acred-vault/kyc/status?address=0x...
-> { "kycStatus": "not_started", "authorizeUrl": "https://id.securitize.io/" }
```
Here `kycStatus !== "approved"`, so gate Enter and send the user to
`https://id.securitize.io/` to complete KYC.

---

## Enterprise Backend

**Approach:** REST API with infrastructure-grade patterns

Enterprise integrations need reliability, monitoring, and compliance controls.

### Key Considerations
- **Idempotency:** Read operations are naturally idempotent. **`POST /v1/actions/enter` is NOT** — it has no idempotency-key parameter and `CreateActionDto` has no `referenceId`, so each call mints a *new* action. Dedupe client-side (e.g. a local key on yieldId + address + amount) before calling, and recover from a crash by listing existing actions with `GET /v1/actions?address=` rather than blindly re-calling enter
- **Monitoring:** Track API latency, error rates, and transaction success rates
- **Disaster recovery:** Cache unsigned transactions and implement retry logic
- **Compliance:** Implement configurable guardrails for allowed networks and risk thresholds
- **Multi-region:** Use geographically distributed API calls for resilience
- **Timeout:** Use scoped timeouts, not a blanket short one — ~3s for fast reads, ~15s for action-building, ~20s for balance chain-scans, ~12s for status polls. A blanket 3s aborts action calls mid-flight and falsely fails a tx that already broadcast (see common-pitfalls #18).

### Infrastructure Pattern

This uses `earnApi` from SKILL.md ("Calling the Earn API"); the service does not need its
own copy.

```typescript
import { earnApi } from "./earn-api"; // the helper from SKILL.md

class YieldService {
  private metrics: MetricsCollector;
  private guardrails: GuardrailConfig;

  async enterYield(params: EnterParams) {
    this.metrics.increment("yield.enter.attempt");

    // Pre-checks
    await this.validateGuardrails(params);
    await this.validateBalance(params);

    // params: { yieldId, address, arguments }
    const action = await earnApi<ActionDto>("/v1/actions/enter", {
      method: "POST",
      body: JSON.stringify(params),
    });

    for (const tx of action.transactions) {
      await this.validateWithShield(tx);
      const hash = await this.signAndBroadcast(tx);
      await earnApi(`/v1/transactions/${tx.id}/submit-hash`, {
        method: "PUT",
        body: JSON.stringify({ hash }),
      });
      this.metrics.increment("yield.enter.success");
    }
  }
}
```

---

## Mobile App

**Approach:** REST API + WalletConnect or embedded wallet SDK

### Key Considerations
- **WalletConnect:** Connect to external wallets (MetaMask Mobile, Rainbow, etc.) — see `signing-patterns.md` for the WalletConnect SDK
- **Embedded wallets:** Use Privy, Dynamic, or similar for in-app key management
- **Deep linking:** Handle wallet signature requests via deep links
- **Offline handling:** Cache yield data for browsing, require connectivity for actions
- **React Native:** Call your own backend with React Native's built-in `fetch`, and let the backend call the Earn API, so the key never ships in the app bundle (see the API key rule in SKILL.md)
