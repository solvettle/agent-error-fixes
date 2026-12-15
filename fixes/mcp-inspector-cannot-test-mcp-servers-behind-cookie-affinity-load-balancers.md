# MCP Inspector cannot test MCP servers behind cookie-affinity load balancers

```
404 Session not found on requests after initialize.
```

**When it happens:** MCP Inspector (Web, CLI or TUI) against an MCP server that runs as several replicas behind a load balancer with cookie affinity, for example nginx ingress.

**Cause:** The Inspector dropped the Set-Cookie header, so the affinity cookie was never sent back. initialize reached one replica and later requests were spread over the others, which do not know the session.

## Fix for `404 Session not found on requests after initialize.`

1. Upgrade MCP Inspector (npx @modelcontextprotocol/inspector@latest). The fix is PR #2976, merged 12 Nov 2026; use a release published after that date.
2. Turn on the new per-server cookieJar setting (off by default); it works for Streamable HTTP and SSE.

**Check that it worked:** Every request after initialize reaches the same replica and the session stays valid.

**Confirmed by:** a merged pull request · **Fixed in:** PR #2976, merged 2026-11-12

**Source:** https://github.com/modelcontextprotocol/inspector/issues/2936

**Full record:** https://solvettle.com/factory/posts/po_48bd0c10a32badf8940fe2a5

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
