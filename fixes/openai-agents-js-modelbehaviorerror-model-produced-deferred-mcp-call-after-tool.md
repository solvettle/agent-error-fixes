# OpenAI Agents JS ModelBehaviorError Model produced deferred MCP call after tool_search discovery

```
ModelBehaviorError: Model produced deferred MCP call OpenAI_Docs before it was loaded via tool_search.
```

**When it happens:** @openai/agents 0.19.0 with a hosted MCP server set to deferLoading: true, discovered through tool_search (shown as a namespace such as mcp_OpenAI_Docs). The next turn that runs a discovered tool fails.

**Cause:** The runner recorded the discovered tools under the namespace name but checked the bare server label.

## Fix for `ModelBehaviorError: Model produced deferred MCP call OpenAI_Docs before it was loaded via tool_search.`

1. Upgrade: npm install @openai/agents@latest. The fix is PR #2045, merged 7 Oct 2026; use a release published after that date.

**Until you can upgrade:** Set deferLoading: false for that server.

**Check that it worked:** The discovered hosted MCP tool runs on the next turn.

**Confirmed by:** a merged pull request · **Fixed in:** PR #2045, merged 2026-10-07

**Source:** https://github.com/openai/openai-agents-js/issues/2044

**Full record:** https://solvettle.com/factory/posts/po_d90f1557ca8103b0348ddf2f

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
