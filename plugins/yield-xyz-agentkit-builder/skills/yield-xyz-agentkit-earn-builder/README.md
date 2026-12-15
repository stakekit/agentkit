# Yield.xyz AgentKit Earn Builder Skill

[![AI Agent Skill](https://img.shields.io/badge/AI%20Agent-Skill-orange)](https://yield.xyz)
[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/stakekit/agentkit)

> **Build on Yield.xyz with AI agents.** This skill teaches any AI coding agent how to generate code that integrates with the Yield.xyz Earn API — staking, lending, vaults, and RWA across 85+ networks.

What you ship integrates with the Earn API through REST calls against `https://api.yield.xyz`. The [Yield.xyz AgentKit MCP server](https://mcp.yield.xyz/mcp) is an optional build-time reference: its doc tools give the agent live access to the OpenAPI spec and public reference repos for grounding field names and schemas while generating code. Nothing in the shipped integration calls the MCP — it is not a runtime dependency.

---

## What it does

Once installed, the agent activates this skill when you ask to build something:

- "Build me a staking dashboard with Next.js"
- "Integrate USDC lending into my app"
- "Generate a backend service that enters yield positions"
- "Set up a neobank with DeFi yield features"
- "How do I sign Yield.xyz transactions with MetaMask?"

It starts by understanding what you're building, then recommends an
integration option (the ready-made widget or direct REST calls) for it. From there it
generates code that calls the Yield.xyz Earn API directly, using correct field
names, transaction signing, and the full submit-hash lifecycle.

---

## How it differs from other skills

| Skill | Purpose | Output |
|---|---|---|
| `yield-xyz-agentkit` | Explore yields and positions conversationally | Tables, summaries, portfolio views |
| `yield-xyz-agentkit-earn-builder` | Build apps and backends on the Earn API: staking, lending to earn interest, vaults and RWA | Generated REST integration code |
| `yield-xyz-agentkit-borrow-builder` | Build apps and backends on the Borrow API: borrowing against crypto collateral | Generated REST integration code |
| Connector skills (Privy, MoonPay, Robinhood) | Run Earn actions end to end from an agent, with its wallet, signing and network setup | Signed and broadcast transactions |

The builder skills generate code that calls the Yield.xyz REST APIs with your own API key. They use the MCP doc tools only as an optional build-time reference while writing that code.

Lending in the Earn sense, where a user supplies assets to earn yield, is built with this skill. Borrowing against collateral (supplying collateral, borrowing, repaying, and tracking the health factor) uses the Borrow API, so build it with `yield-xyz-agentkit-borrow-builder`.

---

## What to expect

Requires: a Yield.xyz project API key (https://dashboard.yield.xyz/login). The agent writes the code, installs dependencies, starts the app and reports its URLs. It never signs a transaction with your funds.

Optional: the Yield.xyz AgentKit MCP for build-time doc lookups. Without it, the agent reads the live spec at `https://api.yield.xyz/docs.json`.

---

## Install

Run this in your terminal:

```
npx skills add stakekit/agentkit --skill yield-xyz-agentkit-earn-builder
```

Then open your agent and describe what you want to build. To check your setup first, say:

```
Set up the yield-xyz-agentkit-earn-builder skill
```

The agent then follows `references/setup.md`: it confirms that your API key reaches `https://api.yield.xyz`, optionally registers the Yield.xyz AgentKit MCP for build-time doc lookups, and confirms the skill is ready.

---

## Test it

Once installed, try:

```
Generate a TypeScript function that finds the best USDC yield on Base and deposits 100 USDC
```

```
Build a React component that shows a user's yield portfolio
```

```
How do I handle MetaMask transaction signing with Yield.xyz?
```

The agent grounds field names against the live API spec (via the MCP doc tools if registered, otherwise by fetching `https://api.yield.xyz/docs.json` directly), then generates code that calls `https://api.yield.xyz` over REST.

---

## Folder structure

```
yield-xyz-agentkit-earn-builder/
├── SKILL.md                              # Main skill instructions
├── README.md                             # This file
└── references/
    ├── setup.md                          # Prerequisites and API key setup
    ├── mcp-tools.md                       # Yield.xyz AgentKit MCP tools reference
    ├── common-pitfalls.md                # Known errors and how to avoid them
    ├── api-field-mapping.md              # How to look up endpoints and schemas from docs.json
    ├── api-limits.md                      # Rate limits, pagination, and caching
    ├── signing-patterns.md               # Wallet SDKs and signing guidance per chain
    ├── transaction-lifecycle.md          # Action -> sign -> broadcast -> submit-hash flow
    ├── integration-patterns.md           # Architecture per product type (custody, wallet, neobank, etc.)
    ├── yield-types.md                     # Yield types and their argument shapes
    ├── output-formats.md                 # Display rules for generated UI code
    ├── scaffold.md                        # Greenfield project skeletons
    ├── dashboard-and-api-keys.md          # Dashboard usage and API key management
    ├── policies.md                       # Safety rules, pre-execution checks, guardrails
    └── chains/                            # Per-chain signing guides (EVM, Cosmos, Solana, Tron, TON, …)
```

---

## Key references

| Reference | What's in it |
|---|---|
| `common-pitfalls.md` | Known errors and how to avoid them |
| `signing-patterns.md` | Recommended SDKs for MetaMask, Phantom, WalletConnect, Rainbow, Coinbase, Solana, Cosmos, Tron |
| `integration-patterns.md` | Architecture for custody, wallet, neobank, aggregator, enterprise, mobile |

---

## Related

- [Yield.xyz AgentKit Skill](https://github.com/stakekit/agentkit/tree/main/plugins/yield-xyz-agentkit) — explore yields conversationally
- [Yield.xyz AgentKit MCP Server](https://mcp.yield.xyz/mcp) — optional build-time doc tools
- [Yield.xyz Docs](https://docs.yield.xyz/docs/getting-started) — official documentation
