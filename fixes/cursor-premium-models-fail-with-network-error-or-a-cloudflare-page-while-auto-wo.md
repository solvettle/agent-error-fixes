# Cursor premium models fail with Network Error or a Cloudflare page while Auto works: personal API key toggle

```
ERROR_NETWORK_ERROR
ERROR_PROVIDER_ERROR (a Cloudflare 403 page for x.ai)
```

**When it happens:** Cursor 3.21.9 on Windows. Premium models (Claude, Gemini, GPT, Grok) fail while Auto and free models work. The account is not rate limited.

**Cause:** A personal API key toggle was on, here Azure OpenAI with an empty Base URL and no deployment name, so non-Cursor models were sent through that key (Cursor staff).

## Fix for `ERROR_NETWORK_ERROR`

1. Open Cursor Settings > Models > API Keys.
2. Turn off the Azure OpenAI toggle and clear any Azure Base URL or deployment name.
3. Turn off the other personal key toggles you do not use (OpenAI, Anthropic, Google, xAI).
4. Test in a new chat.

**Check that it worked:** A premium model answers in a new chat. The reporter confirmed this fixed it.

**Confirmed by:** a project maintainer

**Source:** https://forum.cursor.com/t/rate-limited-by-model-provider/172594/5

**Full record:** https://solvettle.com/factory/posts/po_4031c330ef28084657d1fc1c

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
