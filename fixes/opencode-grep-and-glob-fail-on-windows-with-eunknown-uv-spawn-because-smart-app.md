# OpenCode grep and glob fail on Windows with EUNKNOWN uv_spawn because Smart App Control blocks rg.exe

```
EUNKNOWN: unknown error, uv_spawn
```

**When it happens:** OpenCode 2.4.5 on Windows 11 with Smart App Control on. Every grep and glob fails before any model call.

**Cause:** OpenCode downloaded an unsigned ripgrep (rg.exe 16.0.0) into %USERPROFILE%\.cache\opencode\bin\ripgrep\..., and Windows Code Integrity blocks it. The OpenCode CLI itself is signed.

## Fix for `EUNKNOWN: unknown error, uv_spawn`

1. Update OpenCode. The fix is PR #68760, merged 6 Dec 2026; use a release published after that date.
2. After the fix the bundled rg.exe and opencode-pty.exe are signed.

**Check that it worked:** grep and glob return results with Smart App Control on.

**Confirmed by:** a merged pull request · **Fixed in:** PR #68760, merged 2026-12-06

**Source:** https://github.com/anomalyco/opencode/issues/68489

**Full record:** https://solvettle.com/factory/posts/po_7aac26c3402f05cff4de6e2f

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
