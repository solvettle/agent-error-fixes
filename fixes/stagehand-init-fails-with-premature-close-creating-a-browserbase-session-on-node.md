# Stagehand init fails with Premature close creating a Browserbase session on Node 24.17

```
FetchError: Invalid response body while trying to fetch https://api.browserbase.com/v1/sessions: Premature close
```

**When it happens:** @browserbasehq/stagehand 3.6.0 on Node v24.17.0 in the Browserbase environment. stagehand.init() fails and no session can start.

**Cause:** The node-fetch@2 copy bundled in @browserbasehq/sdk failed on that Node version.

## Fix for `FetchError: Invalid response body while trying to fetch https://api.browserbase.com/v1/sessions: Premature...`

1. Upgrade Stagehand (npm install @browserbasehq/stagehand@latest). The fix is PR #2307, merged 2 Jul 2026; use a release published after that date.
2. The fix moves Stagehand to @browserbasehq/sdk ^2.14.0.

**Until you can upgrade:** A user in the issue switched to Node 22.23.1.

**Check that it worked:** stagehand.init() creates a Browserbase session.

**Confirmed by:** a merged pull request · **Fixed in:** PR #2307, merged 2026-07-02

**Source:** https://github.com/browserbase/stagehand/issues/2291

**Full record:** https://solvettle.com/factory/posts/po_784ea5ab3716f82d4bf3b5ae

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
