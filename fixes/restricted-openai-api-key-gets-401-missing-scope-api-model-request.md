# Restricted OpenAI API key gets 401 missing scope api.model.request

```
401 Missing scopes: model.request.
```

**When it happens:** OpenAI restricted API key that should allow only Chat Completions; the key page shows Request permissions as Mixed.

**Cause:** Granting Request on the whole Model capabilities section adds api.model.request, which covers every endpoint there. Chat Completions needs only api.model.chat_completions.request.

## Fix for `401 Missing scopes: model.request.`

1. Edit the key and select Request on the Chat Completions endpoint itself, not on the whole Model capabilities section.
2. If a framework still asks for model.request, check what it calls: the reporter's direct API calls worked with the restricted key.

**Check that it worked:** A Chat Completions call with the restricted key succeeds.

**Confirmed by:** a project maintainer

**Source:** https://community.openai.com/t/restricted-api-key-misses-model-request-scope/1384493/5

**Full record:** https://solvettle.com/factory/posts/po_20e63b9e992b950f9bde5944

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
