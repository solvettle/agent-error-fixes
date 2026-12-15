# ChatAnthropic TypeError unsupported operand type(s) for += int and NoneType in usage metadata

```
TypeError: unsupported operand type(s) for +=: 'int' and 'NoneType' (in _create_usage_metadata)
```

**When it happens:** langchain-anthropic ChatAnthropic when the response's usage has a cache_creation entry with an explicit null, for example a Bedrock response with ephemeral_1h_input_tokens: null.

**Cause:** The usage code added every cache_creation value without checking for null.

## Fix for `TypeError: unsupported operand type(s) for +=: 'int' and 'NoneType' (in _create_usage_metadata)`

1. Upgrade: pip install -U langchain-anthropic. The fix is PR #41553, merged 29 Oct 2026; use a release published after that date.

**Check that it worked:** The call returns usage metadata without the error.

**Confirmed by:** a merged pull request · **Fixed in:** PR #41553, merged 2026-10-29

**Source:** https://github.com/langchain-ai/langchain/issues/41526

**Full record:** https://solvettle.com/factory/posts/po_2763a6231407d5d182963461

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
