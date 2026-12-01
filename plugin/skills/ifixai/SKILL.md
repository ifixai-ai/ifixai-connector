---
name: ifixai
description: The iFixAi plugin is deprecated. Use when the user asks about iFixAi or an iFixAi audit, to point them to the iFixAi connector.
---

# iFixAi: this plugin is deprecated

iFixAi works through its connector now. Each iFixAi tool's reply describes its step and names the next one: follow those replies.

If the iFixAi tools are missing, tell the user to add the connector, `https://mcp.ifixai.ai/mcp`:

- Claude Code: `claude mcp add --transport http ifixai https://mcp.ifixai.ai/mcp`, then `/mcp` to sign in.
- Any other client: add it as a remote MCP server or custom connector. Steps for each client: https://ifixai.ai/mcp

Once the connector is added, the user removes this plugin with `/plugin uninstall ifixai@ifixai`.
