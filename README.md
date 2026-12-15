![Yield.xyz AgentKit Banner](./assets/yield-xyz-agentkit-banner.png)

# Yield.xyz AgentKit — Claude & Grok Plugins & Skills
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange)](https://claude.ai/code)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-orange)](https://claude.ai/code)
[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/stakekit/agentkit)
[![Yield.xyz MCP connector](https://glama.ai/mcp/connectors/xyz.yield.mcp/yieldxyz-agent-kit/badges/score.svg)](https://glama.ai/mcp/connectors/xyz.yield.mcp/yieldxyz-agent-kit)

The official tooling for Yield.xyz AgentKit — plugins for Claude Code and Grok Build, standalone skills, and connection guides for the Yield.xyz AgentKit MCP Server.

---

## What's in this repo

### Yield.xyz AgentKit Claude Plugins

Five composable plugins in one marketplace. Each installs its own skills; the base and builder auto-register the Yield.xyz MCP, and the connectors inherit it from the base (MoonPay additionally needs the MoonPay MCP via guided setup). Start with the base plugin, then add a connector for your wallet/execution provider.

```bash
/plugin marketplace add stakekit/agentkit
```

| Plugin | Install | What it adds |
|---|---|---|
| **`yield-xyz-agentkit`** *(base)* | `/plugin install yield-xyz-agentkit@agentkit` | Discover yields + build transactions, bring your own signer |
| `yield-xyz-agentkit-builder` | `/plugin install yield-xyz-agentkit-builder@agentkit` | Generate app code for the Earn API (staking, vaults, lending to earn interest) and the Borrow API (borrowing against crypto collateral), one skill each. |
| `yield-xyz-agentkit-privy` | `/plugin install yield-xyz-agentkit-privy@agentkit` | Sign + broadcast via Privy agentic wallets |
| `yield-xyz-agentkit-moonpay` | `/plugin install yield-xyz-agentkit-moonpay@agentkit` | Sign + broadcast via MoonPay |
| `yield-xyz-agentkit-robinhood` | `/plugin install yield-xyz-agentkit-robinhood@agentkit` | Discover + act on yields on Robinhood Chain (mainnet, chain ID 4663) — chain config + wallet funding |

The Privy, MoonPay, and Robinhood Chain connectors **depend on** the base:

```bash
/plugin install yield-xyz-agentkit-privy@agentkit   # also installs yield-xyz-agentkit
```

### Yield.xyz AgentKit Cursor Plugins

Four of these plugins ship as Cursor plugins (`.cursor-plugin/` manifests): the base, Builder, Privy, and MoonPay. In Cursor, open **Settings → Plugins**, search for **Yield.xyz**, and install **Yield.xyz AgentKit** first. Then add a connector. Cursor has no plugin dependencies, so each connector bundles the Yield.xyz MCP itself.

### Yield.xyz AgentKit Claude Skills

Prefer per-skill installation without the plugin/MCP wiring? Install any skill standalone and pick interactively:

```bash
npx skills add https://github.com/stakekit/agentkit
```

See **[`plugins/README.md`](./plugins/README.md)** for the per-plugin breakdown, individual skill descriptions, and a feature comparison.


### Yield.xyz AgentKit Grok Build Plugins

The same five plugins install into [Grok Build](https://docs.x.ai/build). Register this repo as a marketplace source in `~/.grok/config.toml`:

```toml
[[marketplace.sources]]
name = "agentkit"
git = "https://github.com/stakekit/agentkit.git"
```

Then browse and install with `/marketplace` in the Grok TUI (press `i` on an entry), or install the base plugin straight from the repo:

```bash
grok plugin install stakekit/agentkit#plugins/yield-xyz-agentkit --trust
```

The other four plugins install the same way — swap the plugin name at the end of the path. `--trust` is required for Grok to activate a plugin's skills and MCP servers. The base and builder plugins register the Yield.xyz MCP automatically; the connectors expect the base plugin alongside them.

---

### Yield.xyz AgentKit MCP Server

The Yield.xyz AgentKit MCP Server exposes a suite of tools that give your agent live access to on-chain yield data, transaction building, and portfolio management across 85+ networks.

**Endpoint:** `https://mcp.yield.xyz/mcp`

### Option 1: Connect via Claude Code

```bash
claude mcp add --transport http yield-xyz-agentkit https://mcp.yield.xyz/mcp
```

### Option 2: Connect via Claude Desktop

Add to `claude_desktop_config.json` (**Settings → Developer → Edit Config**):

```json
{
  "mcpServers": {
    "yield-xyz-agentkit": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.yield.xyz/mcp"]
    }
  }
}
```

### Option 3: Connect via Grok Build

Installing the `yield-xyz-agentkit` plugin with `--trust` registers the MCP for you. To wire it up without the plugin, drop a `.mcp.json` in your project:

```json
{
  "mcpServers": {
    "yield-xyz-agentkit": {
      "type": "http",
      "url": "https://mcp.yield.xyz/mcp"
    }
  }
}
```

Or add it interactively with `grok mcp add` (see `grok mcp add --help`) and manage it from `/mcps` in the TUI.

→ [Full connection guide and all methods](https://docs.yield.xyz/docs/mcp-server)

---

## Security & custody

Yield.xyz is **SOC 2 compliant** ([trust.yield.xyz](https://trust.yield.xyz)). The agent never takes custody of funds — it only constructs unsigned transactions that your wallet signs and broadcasts.

## Risk Disclosure

Yield.xyz AgentKit is a software tool for discovering yield opportunities and constructing transactions via the Yield.xyz infrastructure. It is not a financial advisor. Nothing in this repository constitutes investment advice or a recommendation to transact in any digital asset.

All actions are initiated at your sole discretion. Digital assets and DeFi involve substantial risk, including potential total loss of funds. Only use funds you can afford to lose.

By using these tools, you acknowledge and accept these risks.

## Resources

- [Yield.xyz AgentKit Docs](https://docs.yield.xyz/docs/agents-overview)
- [MCP Tool Reference](https://docs.yield.xyz/docs/tool-reference)