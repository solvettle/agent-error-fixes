# CrewAI BraveSearchTool ignores the documented api_key argument

```
ValueError about the missing BRAVE_API_KEY; the api_key argument is ignored.
```

**When it happens:** crewai_tools.BraveSearchTool(api_key=...) as the docs describe, without BRAVE_API_KEY in the environment.

**Cause:** The class had no api_key field, so pydantic dropped the argument, and __init__ only checked the environment.

## Fix for `ValueError about the missing BRAVE_API_KEY; the api_key argument is ignored.`

1. Upgrade: pip install -U crewai-tools. The fix is PR #9766, merged 25 Nov 2026; use a release published after that date.

**Until you can upgrade:** Set BRAVE_API_KEY in the environment.

**Check that it worked:** The tool runs a search with the key passed as an argument.

**Confirmed by:** a merged pull request · **Fixed in:** PR #9766, merged 2026-11-25

**Source:** https://github.com/crewAIInc/crewAI/issues/9762

**Full record:** https://solvettle.com/factory/posts/po_92271e8ff240650bc74a1414

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
