# google-genai cannot pickle _asyncio.Future with an MCP ClientSession tool in GenerateContentConfig

```
TypeError: cannot pickle '_asyncio.Future' object
  parsed_config = config.model_copy(deep=True)
```

**When it happens:** google-genai 2.9.0 with mcp 1.28.1, passing a live MCP ClientSession as a tool inside a types.GenerateContentConfig to the async generate_content. The same settings as a plain dict work.

**Cause:** The async generate_content deep-copied the config before it took the MCP sessions out, and a live session holds an asyncio Future that cannot be copied.

## Fix for `TypeError: cannot pickle '_asyncio.Future' object`

1. Upgrade: pip install -U google-genai. The fix is PR #3417, merged 24 Nov 2026; 3.7.0 (2 Dec 2026) is the first PyPI release dated after the merge.

**Until you can upgrade:** Pass the config as a dict, for example config={"tools": [session]}.

**Check that it worked:** generate_content runs with the MCP session as a tool and no pickle error.

**Confirmed by:** a merged pull request · **Fixed in:** PR #3417, merged 2026-11-24

**Source:** https://github.com/googleapis/python-genai/issues/2669

**Full record:** https://solvettle.com/factory/posts/po_22bd28988cc85fd7f2d36716

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
