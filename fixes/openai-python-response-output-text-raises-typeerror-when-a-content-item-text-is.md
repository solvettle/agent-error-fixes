# OpenAI Python Response.output_text raises TypeError when a content item text is null

```
TypeError when reading response.output_text (None cannot be joined)
```

**When it happens:** Responses API with openai/gpt-oss-safeguard-120b through an OpenAI-compatible endpoint, when a message's output_text item has text: null. It does not happen on every request.

**Cause:** Response.output_text joined every output_text item and did not skip a null text.

## Fix for `TypeError when reading response.output_text (None cannot be joined)`

1. Upgrade: pip install -U openai. The fix is PR #3019, merged 14 Sep 2026; 3.14.1 (15 Sep 2026) is the first PyPI release dated after the merge.

**Until you can upgrade:** Join the text yourself from response.output, skipping items whose text is None.

**Check that it worked:** response.output_text returns a string for the same response.

**Confirmed by:** a merged pull request · **Fixed in:** PR #3019, merged 2026-09-14

**Source:** https://github.com/openai/openai-python/issues/3011

**Full record:** https://solvettle.com/factory/posts/po_64b06c7ac517499c92129803

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
