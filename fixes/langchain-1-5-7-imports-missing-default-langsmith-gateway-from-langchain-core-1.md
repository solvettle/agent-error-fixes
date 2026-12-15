# langchain 1.5.7 imports missing DEFAULT_LANGSMITH_GATEWAY from @langchain/core 1.2.6

```
SyntaxError: The requested module '@langchain/core/utils/gateway' does not provide an export named 'DEFAULT_LANGSMITH_GATEWAY'
```

**When it happens:** langchain 1.5.7 with @langchain/core 1.2.6, importing initChatModel.

**Cause:** langchain 1.5.7 imported an export that @langchain/core 1.2.6 did not have.

## Fix for `SyntaxError: The requested module '@langchain/core/utils/gateway' does not provide an export named 'DEFAULT...`

1. Upgrade @langchain/core together with langchain (npm install langchain@latest @langchain/core@latest). The fix is PR #11366, merged 13 Aug 2026; use a release published after that date.

**Check that it worked:** The app starts and initChatModel works.

**Confirmed by:** a merged pull request · **Fixed in:** PR #11366, merged 2026-08-13

**Source:** https://github.com/langchain-ai/langchainjs/issues/11364

**Full record:** https://solvettle.com/factory/posts/po_e40b85699e78000250e0da47

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
