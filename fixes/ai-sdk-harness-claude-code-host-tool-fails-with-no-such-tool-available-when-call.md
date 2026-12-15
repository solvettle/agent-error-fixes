# @ai-sdk/harness-claude-code host tool fails with No such tool available when called by its bare name

```
Error: No such tool available: weather (the model usually retries with the prefixed name on the next turn, costing a turn and tokens).
```

**When it happens:** @ai-sdk/harness-claude-code, when the model calls a host tool by its bare name, for example weather instead of mcp__harness-tools__weather. Models copy bare names because the bridge strips the prefix from events.

**Cause:** Host tools are registered on the in-process MCP server harness-tools, so Claude Code knows them only by their prefixed names.

## Fix for `Error: No such tool available: weather (the model usually retries with the prefixed name on the next turn,...`

1. Upgrade: npm install @ai-sdk/harness-claude-code@latest. The fix is PR #25576, merged 28 Nov 2026; use a release published after that date.

**Check that it worked:** Bare-name calls reach the host tool on the first try.

**Confirmed by:** a merged pull request · **Fixed in:** PR #25576, merged 2026-11-28

**Source:** https://github.com/vercel/ai/issues/25560

**Full record:** https://solvettle.com/factory/posts/po_ce386d664320c34e030783f0

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
