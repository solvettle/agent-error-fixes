# smolagents UnicodeDecodeError reloading a saved agent or tool on Windows

```
UnicodeDecodeError while reading the saved file.
```

**When it happens:** smolagents on Windows, reloading a saved tool or agent (Tool.from_hub, MultiStepAgent.from_folder) whose name, description, docstring or code has non-ASCII text.

**Cause:** Saving wrote UTF-8 but loading read with the locale encoding (cp1252 on Windows).

## Fix for `UnicodeDecodeError while reading the saved file.`

1. Upgrade: pip install -U smolagents. The fix is PR #3211, merged 25 Nov 2026; use a release published after that date.

**Until you can upgrade:** Run Python in UTF-8 mode: set PYTHONUTF8=1.

**Check that it worked:** The saved tool or agent loads on Windows.

**Confirmed by:** a merged pull request · **Fixed in:** PR #3211, merged 2026-11-25

**Source:** https://github.com/huggingface/smolagents/issues/3210

**Full record:** https://solvettle.com/factory/posts/po_9d16452feba328e0d8636f0f

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
