# LiteLLM UnsupportedParamsError for reasoning.effort once a Router registers the model

```
UnsupportedParamsError, raised locally; the request never reaches the upstream, which accepts reasoning.effort. The same model called before any Router exists works.
```

**When it happens:** LiteLLM Responses API (openai provider) with reasoning.effort, for a model registered as a Router deployment whose id is not in LiteLLM's cost map, for example openai/<custom-id> with api_base pointing at an OpenAI-compatible gateway.

**Cause:** Once a Router registered the model, the support check found a model entry and decided the parameter was not supported, instead of passing it on as it does for unknown models.

## Fix for `UnsupportedParamsError, raised locally; the request never reaches the upstream, which accepts reasoning.eff...`

1. Upgrade LiteLLM (pip install -U litellm, or a newer proxy image). The fix is PR #56048, merged 3 Dec 2026; use a release published after that date.

**Check that it worked:** The request reaches the gateway with reasoning.effort.

**Confirmed by:** a merged pull request · **Fixed in:** PR #56048, merged 2026-12-03

**Source:** https://github.com/BerriAI/litellm/issues/55919

**Full record:** https://solvettle.com/factory/posts/po_e397685b32af2e5bcb30a5d0

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
