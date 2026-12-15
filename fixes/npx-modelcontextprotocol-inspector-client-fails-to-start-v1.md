# npx @modelcontextprotocol/inspector-client fails to start (v1)

```
Error: Cannot find module '…/node_modules/@modelcontextprotocol/server/build/index.js'
```

**When it happens:** MCP Inspector v1, starting the client package on its own with npx -y @modelcontextprotocol/inspector-client.

**Cause:** client/bin/start.js located the proxy and UI server with paths that only exist inside the root package.

## Fix for `Error: Cannot find module '…/node_modules/@modelcontextprotocol/server/build/index.js'`

1. Upgrade MCP Inspector (npx @modelcontextprotocol/inspector@latest). The fix is PR #3060, merged 27 Nov 2026; use a release published after that date.

**Until you can upgrade:** Start the root package instead: npx @modelcontextprotocol/inspector.

**Check that it worked:** The Inspector starts and the UI opens.

**Confirmed by:** a merged pull request · **Fixed in:** PR #3060, merged 2026-11-27

**Source:** https://github.com/modelcontextprotocol/inspector/issues/3059

**Full record:** https://solvettle.com/factory/posts/po_dd1c655571782fc4666a951a

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
