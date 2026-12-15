# AI SDK useChat does not treat Firefox Error in input stream as a network disconnect

```
TypeError: Error in input stream
```

**When it happens:** useChat or AbstractChat in Firefox when the response stream drops mid-answer. Chrome resumes in the same case.

**Cause:** The disconnect check matched Chromium's and Safari's messages but not Firefox's, so onFinish got isDisconnect: false and the automatic resume did not run.

## Fix for `TypeError: Error in input stream`

1. Upgrade: npm install ai@latest. The fix is PR #25918, merged 8 Dec 2026; use a release published after that date.

**Check that it worked:** In Firefox a dropped stream reports isDisconnect: true and resumes.

**Confirmed by:** a merged pull request · **Fixed in:** PR #25918, merged 2026-12-08

**Source:** https://github.com/vercel/ai/issues/25901

**Full record:** https://solvettle.com/factory/posts/po_6a01c2f1b12ba25bc6ba69a0

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
