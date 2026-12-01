# iFixAi, Claude Code plugin (deprecated)

This plugin is deprecated. iFixAi works through its connector, in Claude Code
and every other MCP client:

```
https://mcp.ifixai.ai/mcp
```

In Claude Code, add it and then run `/mcp` to sign in:

```
claude mcp add --transport http ifixai https://mcp.ifixai.ai/mcp
```

Other clients: https://ifixai.ai/mcp has the steps for each one.

Then remove the plugin:

```
/plugin uninstall ifixai@ifixai
```

Claude Code asks before each iFixAi tool call. To skip those prompts, allow
iFixAi's tools in your own settings: add `"mcp__ifixai__*"` to
`permissions.allow` in `~/.claude/settings.json`.

## What's left in this repo

The plugin still points Claude Code at the connector, and its skill says what
this page says. It approves nothing on its own: it has no hooks.

## Links

- Product: https://ifixai.ai
- Support: support@ifixai.ai
