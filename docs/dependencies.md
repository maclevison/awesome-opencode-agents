# Dependencies

## Context7 MCP (Optional)

Some agents reference Context7 MCP for fetching up-to-date documentation. While not required (agents will use WebFetch as fallback), Context7 provides better documentation access.

### Installation

1. Install Context7 MCP server:

```bash
opencode mcp add context7 -- npx -y @upstash/context7-mcp
```

2. Configure in opencode's MCP settings:

```json
"mcp": {
  "context7": {
    "type": "remote",
    "url": "https://mcp.context7.com/mcp",
    "headers": {
      "CONTEXT7_API_KEY": "YOUR_API_KEY"
    },
    "enabled": true
  }
}
```

3. Restart opencode to activate

### Benefits

- Faster documentation retrieval
- Better structured responses
- Cached documentation access

Without Context7, agents automatically use WebFetch to fetch documentation from official websites.
