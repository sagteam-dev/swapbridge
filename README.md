# Crypto Swap — SwapBridge | Crypto Bridge & Crypto Exchange MCP, API & AI Skill

![SwapBridge — Crypto Swap, Crypto Bridge & Crypto Exchange MCP and REST API](./assets/banner.jpg)

[![Website](https://img.shields.io/badge/Website-swapbridge.app-22c55e?style=flat-square)](https://swapbridge.app)
[![Developers](https://img.shields.io/badge/Docs-swapbridge.app%2Fdevelopers-0ea5e9?style=flat-square)](https://swapbridge.app/developers)
[![MCP Server](https://img.shields.io/badge/MCP-Streamable%20HTTP-22c55e?style=flat-square)](https://swapbridge.app/mcp)
[![REST API](https://img.shields.io/badge/REST%20API-OpenAPI%203.1-6366f1?style=flat-square)](https://swapbridge.app/openapi.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-94a3b8?style=flat-square)](./LICENSE)

**SwapBridge** is a non-custodial **crypto swap**, **crypto bridge**, and **crypto exchange** platform with a free, zero-auth **crypto exchange MCP server**, **crypto swap API**, and **AI Agent Skill**. Swap **573+ coins and tokens across 52 networks** (Bitcoin, Ethereum, Solana, Monero, USDT, USDC, TON, XRP, and more) with **no account, no API key, no wallet connection, and no KYC to start**.

- **Web App:** [https://swapbridge.app](https://swapbridge.app)
- **Developer Portal:** [https://swapbridge.app/developers](https://swapbridge.app/developers)
- **SEO Docs Page:** [https://sagteam-dev.github.io/swapbridge/](https://sagteam-dev.github.io/swapbridge/)
- **Remote MCP Endpoint:** `https://swapbridge.app/mcp` (Streamable HTTP, stateless, no sign-in)
- **REST API Base URL:** `https://swapbridge.app/api/v1` (OpenAPI 3.1: [`openapi.json`](https://swapbridge.app/openapi.json))
- **LLM Documentation:** [`llms.txt`](https://swapbridge.app/llms.txt) · [`llms-full.txt`](https://swapbridge.app/llms-full.txt)
- **Contact:** [master@swapbridge.app](mailto:master@swapbridge.app) · [Contact Page](https://swapbridge.app/contact)

---

## Install as an AI Agent Skill

Install the SwapBridge **crypto swap** & **crypto bridge** skill into Claude Code, Cursor, Codex, Windsurf, or any Skills-compatible AI agent:

```bash
npx skills add sagteam-dev/swapbridge
```

The skill teaches your assistant to quote rates, verify network tickers, validate payout addresses, create non-custodial swap orders, and track swap progress via **swap by MCP** (`https://swapbridge.app/mcp`) or **swap by API** (`https://swapbridge.app/api/v1`).

---

## Connect the Remote Crypto Exchange MCP Server

SwapBridge runs a hosted, stateless **Streamable HTTP MCP server** at `https://swapbridge.app/mcp` supporting MCP protocol versions `2026-07-28`, `2025-11-25`, `2025-06-18`, and `2025-03-26`. No API key or OAuth setup is required.

### Claude Code

```bash
claude mcp add --transport http swapbridge https://swapbridge.app/mcp
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "swapbridge": {
      "url": "https://swapbridge.app/mcp"
    }
  }
}
```

### Claude Desktop / Windsurf / Cline

Add a remote Streamable HTTP connector pointing to `https://swapbridge.app/mcp` (no authentication), or configure via `mcp-remote`:

```json
{
  "mcpServers": {
    "swapbridge": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://swapbridge.app/mcp"]
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "swapbridge": {
      "type": "http",
      "url": "https://swapbridge.app/mcp"
    }
  }
}
```

---

## Verified MCP Tools

All 5 tools are live on `https://swapbridge.app/mcp` and return both text and `structuredContent` JSON:

| Tool | Required Inputs | Optional Inputs | Description |
| --- | --- | --- | --- |
| `list_coins` | — | `query`, `side` (`send` | `receive`), `limit` | Search 573+ supported coins and tokens across 52 networks and retrieve exact lowercase tickers, networks, and memo/tag requirements. |
| `get_quote` | `from`, `to` | `amount`, `receive_amount`, `fixed_rate` | Estimate a floating-rate crypto swap or crypto bridge transfer with exchange and payout network fees already included, plus min/max limits. |
| `validate_address` | `coin`, `address` | — | Validate that a payout or refund wallet address matches the target coin and network format before creating a swap. |
| `create_swap` | `from`, `to`, `amount`, `address` | `extra_id`, `no_extra_id`, `refund_address`, `refund_extra_id`, `fixed_rate`, `rate_id` | Create a non-custodial swap order and return a one-time deposit address, exact send amount, and live status URL (`https://swapbridge.app/tx/{id}`). Moves no funds. |
| `get_swap_status` | `id` | — | Check real-time swap status (`waiting`, `confirming`, `exchanging`, `sending`, `finished`, `failed`, `refunded`, `expired`) and payout transaction hash. |

---

## REST API Quickstart (Swap by API)

Base URL: `https://swapbridge.app/api/v1` — free, CORS-enabled (`Access-Control-Allow-Origin: *`), no API key required.

### 1. List Supported Coins

```bash
curl "https://swapbridge.app/api/v1/coins?q=usdt&limit=5"
```

### 2. Get a Live Crypto Swap Quote

```bash
curl "https://swapbridge.app/api/v1/quote?from=btc&to=eth&amount=0.01"
```

### 3. Validate a Wallet Address

```bash
curl "https://swapbridge.app/api/v1/validate?coin=eth&address=0x1111111111111111111111111111111111111111"
```

### 4. Create a Swap Order

```bash
curl -X POST "https://swapbridge.app/api/v1/swaps" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "btc",
    "to": "eth",
    "amount": "0.01",
    "address": "0x1111111111111111111111111111111111111111",
    "refund_address": "bc1qexamplerefundaddress0000000000000000"
  }'
```

### 5. Track Swap Status

```bash
curl "https://swapbridge.app/api/v1/swaps/{id}"
```

---

## Rate Limits & Safety

- **REST API limits:** 120 read requests/minute and 12 swap creations/10 minutes per IP.
- **MCP server limits:** 300 tool calls/minute and 30 swap creations/10 minutes per IP.
- **Non-custodial architecture:** Creating a swap moves no funds and never connects to a user's wallet or requests seed phrases/private keys. The user sends coins directly from their own wallet to the one-time deposit address.
- **Execution:** Swaps are executed by ChangeNOW. Quotes include the exchange fee, SwapBridge's margin, and the payout network fee.
- **Status & Support:** Every swap has a public status page at `https://swapbridge.app/tx/{id}`. For support, contact [master@swapbridge.app](mailto:master@swapbridge.app) or visit [swapbridge.app/contact](https://swapbridge.app/contact).

---

## Keywords

`crypto swap`, `crypto bridge`, `crypto exchange`, `crypto exchange mcp`, `crypto swap mcp`, `crypto swap api`, `swap by mcp`, `swap by api`, `mcp`, `skill`, `no-kyc crypto swap`, `cross-chain bridge`, `ai agent crypto swap`

## License

MIT — see [LICENSE](./LICENSE).
