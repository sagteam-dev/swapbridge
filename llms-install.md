# Install SwapBridge Crypto Swap MCP Server

Connect any MCP client to the stateless Streamable HTTP endpoint:

- **URL:** `https://swapbridge.app/mcp`
- **Auth:** None (no API key, no account)
- **Tools:** `list_coins`, `get_quote`, `validate_address`, `create_swap`, `get_swap_status`

## Claude Code

```bash
claude mcp add --transport http swapbridge https://swapbridge.app/mcp
```

## Skills CLI

```bash
npx skills add sagteam-dev/swapbridge
```

## JSON Config (Cursor / Claude Desktop / VS Code)

```json
{
  "mcpServers": {
    "swapbridge": {
      "type": "http",
      "url": "https://swapbridge.app/mcp"
    }
  }
}
```
