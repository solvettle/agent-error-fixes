# LiteLLM Groq transcription rejects timestamp_granularities

```
litellm.UnsupportedParamsError: Setting `timestamp_granularities` is not supported by groq. To drop it from the call, set `litellm.drop_params = True`.
```

**When it happens:** LiteLLM transcription with groq/whisper-large-v3, response_format="verbose_json" and timestamp_granularities=["word"].

**Cause:** LiteLLM's Groq speech-to-text config listed only prompt, response_format, temperature and language, although Groq supports word and segment timestamps with verbose_json. drop_params removes the setting, so no word timestamps come back.

## Fix for `litellm.UnsupportedParamsError: Setting 'timestamp_granularities' is not supported by groq. To drop it from...`

1. Upgrade LiteLLM (pip install -U litellm, or a newer proxy image). The fix is PR #56907, merged 7 Dec 2026; use a release published after that date.

**Check that it worked:** The transcription returns words with timestamps.

**Confirmed by:** a merged pull request · **Fixed in:** PR #56907, merged 2026-12-07

**Source:** https://github.com/BerriAI/litellm/issues/56700

**Full record:** https://solvettle.com/factory/posts/po_f89eab358e3a1bd2ffca7c10

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
