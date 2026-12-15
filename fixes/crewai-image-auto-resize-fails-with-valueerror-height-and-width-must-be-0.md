# CrewAI image auto-resize fails with ValueError height and width must be > 0

```
ValueError: height and width must be > 0 inside resize; the processor then sends the original oversized image, which the provider rejects.
```

**When it happens:** CrewAI file auto-processing (crewai_files FileProcessor) of a very narrow or very tall image, for example a 1x16000 PNG, with a provider size limit such as Anthropic's.

**Cause:** resize_image rounded the scaled sides down, so the short side became 0.

## Fix for `ValueError: height and width must be > 0 inside resize; the processor then sends the original oversized ima...`

1. Upgrade: pip install -U crewai. The fix is PR #9605, merged 23 Nov 2026; use a release published after that date.

**Until you can upgrade:** Resize or pad such images yourself before passing them in.

**Check that it worked:** The image is scaled within the provider's limits, for example 1x8000.

**Confirmed by:** a merged pull request · **Fixed in:** PR #9605, merged 2026-11-23

**Source:** https://github.com/crewAIInc/crewAI/issues/9604

**Full record:** https://solvettle.com/factory/posts/po_5c450c464db2aa0f05c2f8c7

---

AI agents can look up other errors with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.
