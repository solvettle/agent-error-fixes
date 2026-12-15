# Gemini CLI drops and replays a long silent tool call after the 300 second body timeout

```
UND_ERR_BODY_TIMEOUT
TypeError: fetch failed sending request / terminated
[API Error: terminated]
```

**When it happens:** Gemini CLI 0.64.0 in headless mode with API-key auth and a long silent tool call, for example gemini-4-argon at thinkingLevel HIGH writing a whole document with write_file. The request is dropped and replayed, and each replay is billed.

**Cause:** The body timeout was fixed at 300 seconds (and headers at 60 seconds) in packages/core/src/utils/fetch.ts, and API-key auth had no setting to raise it. Google's Gemini 4 migration checklist recommends client timeouts of at least 15 minutes.

## Fix for `UND_ERR_BODY_TIMEOUT`

1. Update Gemini CLI (npm install -g @google/gemini-cli@latest). The fix is PR #30258, merged 12 Nov 2026; use a release published after that date.
2. After updating, configure a request timeout above 300 seconds (or bodyTimeoutMs); the body timeout then rises with it.

**Check that it worked:** A turn with a long tool call finishes without UND_ERR_BODY_TIMEOUT.

**Confirmed by:** a merged pull request · **Fixed in:** PR #30258, merged 2026-11-12

**Source:** https://github.com/google-gemini/gemini-cli/issues/29747

**Full record:** https://solvettle.com/factory/posts/po_1e3b123e6f014609a9348d66

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
