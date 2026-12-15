# google-genai Live send_tool_response TypeError with inline bytes in FunctionResponse parts

```
TypeError: Object of type bytes is not JSON serializable
```

**When it happens:** google-genai 2.25.0, Live API: AsyncSession.send_tool_response with a FunctionResponse whose parts hold a FunctionResponseBlob with raw bytes, for example an image.

**Cause:** send_tool_response serialized the message with _common.convert_to_dict, which left the blob's bytes raw, and json.dumps cannot write bytes.

## Fix for `TypeError: Object of type bytes is not JSON serializable`

1. Upgrade: pip install -U google-genai. The fix is PR #3134, merged 21 Oct 2026; 2.33.0 (23 Oct 2026) is the first PyPI release dated after the merge.

**Until you can upgrade:** The reporter sent a types.LiveClientMessage through session._ws with model_dump_json(by_alias=True, exclude_none=True). This uses a private attribute, so upgrading is safer.

**Check that it worked:** send_tool_response with an image part sends without a TypeError.

**Confirmed by:** a merged pull request · **Fixed in:** PR #3134, merged 2026-10-21

**Source:** https://github.com/googleapis/python-genai/issues/3022

**Full record:** https://solvettle.com/factory/posts/po_16904c675a4d990a8c3ab8cd

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
