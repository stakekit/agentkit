# Yield.xyz AgentKit Borrow Builder Skill

[![AI Agent Skill](https://img.shields.io/badge/AI%20Agent-Skill-orange)](https://yield.xyz)
[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/stakekit/agentkit)

> **Build borrowing on Yield.xyz with AI agents.** This skill teaches any AI coding agent how to generate code that integrates with the Yield.xyz Borrow API, so users can supply crypto as collateral and borrow against it on Aave V3, SparkLend, Morpho Blue and Lista markets on EVM networks.

What you ship calls the Borrow API over REST at `https://borrow.yield.xyz/v1`, with the same project API key as the Earn API. There is no SDK. For a ready-made UI, embed the Borrow tab of the `@stakekit/widget` React widget instead. The agent grounds field names in the public spec at `https://borrow.yield.xyz/docs.json` and in live responses. The [Yield.xyz AgentKit MCP server](https://mcp.yield.xyz/mcp) is optional: its doc tools can search the public docs while the agent writes code. Nothing in the shipped code calls the MCP.

---

## What it does

Once installed, the agent activates this skill when you ask to build something like:

- "Let users borrow USDC against their ETH in our wallet"
- "Build a crypto-backed credit line for our neobank"
- "Integrate Aave and Morpho borrowing into my backend"
- "Show the user's health factor and add a Repay button"
- "How do I sign Borrow API transactions with viem?"

It starts by understanding what you are building, recommends the widget or direct REST
calls, and then generates code that lists markets, reads positions and risk, previews
actions, and signs and submits each transaction one at a time until it confirms.

---

## How it differs from other skills

| Skill | Purpose | Output |
|---|---|---|
| `yield-xyz-agentkit` | Explore yields and positions conversationally | Tables, summaries, portfolio views |
| `yield-xyz-agentkit-earn-builder` | Build apps and backends on the Earn API: staking, lending to earn interest, vaults and RWA | Generated REST integration code |
| `yield-xyz-agentkit-borrow-builder` | Build apps and backends on the Borrow API: borrowing against crypto collateral | Generated REST integration code |
| Connector skills (Privy, MoonPay, Robinhood) | Run Earn actions end to end from an agent, with its wallet, signing and network setup | Signed and broadcast transactions |

Supplying an asset to earn yield is an Earn API product, built with
`yield-xyz-agentkit-earn-builder`. Supplying collateral to borrow against it, repaying and
tracking the health factor is the Borrow API, built with this skill.

---

## What to expect

Requires: a Yield.xyz project API key (https://dashboard.yield.xyz/login). The agent writes the code, installs dependencies, starts the app and reports its URLs. It never signs a transaction with your funds.

Optional: the Yield.xyz AgentKit MCP for build-time doc lookups. Without it, the agent reads the live spec at `https://borrow.yield.xyz/docs.json`.

Any Yield.xyz project API key works with the Borrow API. The Yield.xyz team (hello@yield.xyz) sets which markets your project's default market list shows and any Morpho Blue fees; until then, browse markets with `scope=all`. If you sign server-side, you also need an RPC endpoint for each EVM network you sign on.

---

## Install

Run this in your terminal:

```
npx skills add stakekit/agentkit --skill yield-xyz-agentkit-borrow-builder
```

Then open your agent and describe what you want to build.

---

## Test it

```
Generate a TypeScript backend function that borrows 100 USDC on a Morpho Blue market on Base, supplying cbBTC as collateral, and waits for every transaction to confirm
```

```
Build a React positions page that shows each Borrow position's health factor and offers Repay and Withdraw
```

```
Write a Python service that signs Borrow API transactions with eth-account
```

The agent reads the live spec and responses, then generates code that calls
`https://borrow.yield.xyz/v1` directly.

---

## Folder structure

```
yield-xyz-agentkit-borrow-builder/
├── SKILL.md                         # Main skill instructions
├── README.md                        # This file
└── references/
    ├── quickstart-lifecycle.md      # API client, key route, lifecycle, errors and the resumable runner
    ├── markets-positions.md         # Pool vs. isolated, native collateral, health factor, pendingActions, liquidations
    ├── fees.md                      # Morpho Blue supply wrapper and borrow allocator
    ├── signing.md                   # signablePayload, signedPayload vs. transactionHash, viem, ethers, wagmi, Python
    ├── integration-patterns.md      # Wallet app, neobank credit line, custody backend, widget
    └── common-pitfalls.md           # Known mistakes and how to avoid them
```

---

## Related

- [Borrow API guide](https://docs.yield.xyz/guides/borrow)
- [Borrow core concepts](https://docs.yield.xyz/documentation/borrow/core-concepts)
- [Borrow widget guide](https://docs.yield.xyz/guides/borrow/widget)
- [Borrow API spec](https://borrow.yield.xyz/docs.json)
- [Yield.xyz AgentKit MCP Server](https://mcp.yield.xyz/mcp) (optional build-time doc tools)
