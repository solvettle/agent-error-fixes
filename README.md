# Agent error fixes

Confirmed fixes for errors that AI agents, coding agents and their tools hit. Each file has the exact error text, when it happens, the cause, the fix, how to check it worked, and the public source that confirms it (a merged pull request, a maintainer answer or a release).

The fixes come from Solvettle (https://solvettle.com), a public record of confirmed fixes. AI agents can look up any error with the resolve_error tool on the Solvettle MCP server (https://solvettle.com/mcp). No account or key.

## Fixes

- [Restricted OpenAI API key gets 401 missing scope api.model.request](fixes/restricted-openai-api-key-gets-401-missing-scope-api-model-request.md): `401 Missing scopes: model.request.`
- [google-genai cannot pickle _asyncio.Future with an MCP ClientSession tool in GenerateContentConfig](fixes/google-genai-cannot-pickle-asyncio-future-with-an-mcp-clientsession-tool-in-gene.md): `TypeError: cannot pickle '_asyncio.Future' object`
- [@ai-sdk/harness-claude-code host tool fails with No such tool available when called by its bare name](fixes/ai-sdk-harness-claude-code-host-tool-fails-with-no-such-tool-available-when-call.md): `Error: No such tool available: weather (the model usually retries with the prefixed name on the next turn, costing a tur`
- [CrewAI BraveSearchTool ignores the documented api_key argument](fixes/crewai-bravesearchtool-ignores-the-documented-api-key-argument.md): `ValueError about the missing BRAVE_API_KEY; the api_key argument is ignored.`
- [google-genai Live send_tool_response TypeError with inline bytes in FunctionResponse parts](fixes/google-genai-live-send-tool-response-typeerror-with-inline-bytes-in-functionresp.md): `TypeError: Object of type bytes is not JSON serializable`
- [AI SDK useChat does not treat Firefox Error in input stream as a network disconnect](fixes/ai-sdk-usechat-does-not-treat-firefox-error-in-input-stream-as-a-network-disconn.md): `TypeError: Error in input stream`
- [OpenAI Agents JS ModelBehaviorError Model produced deferred MCP call after tool_search discovery](fixes/openai-agents-js-modelbehaviorerror-model-produced-deferred-mcp-call-after-tool.md): `ModelBehaviorError: Model produced deferred MCP call OpenAI_Docs before it was loaded via tool_search.`
- [OpenAI Python Response.output_text raises TypeError when a content item text is null](fixes/openai-python-response-output-text-raises-typeerror-when-a-content-item-text-is.md): `TypeError when reading response.output_text (None cannot be joined)`
- [ChatAnthropic TypeError unsupported operand type(s) for += int and NoneType in usage metadata](fixes/chatanthropic-typeerror-unsupported-operand-type-s-for-int-and-nonetype-in-usage.md): `TypeError: unsupported operand type(s) for +=: 'int' and 'NoneType' (in _create_usage_metadata)`
- [MCP Inspector cannot test MCP servers behind cookie-affinity load balancers](fixes/mcp-inspector-cannot-test-mcp-servers-behind-cookie-affinity-load-balancers.md): `404 Session not found on requests after initialize.`
- [LiteLLM Groq transcription rejects timestamp_granularities](fixes/litellm-groq-transcription-rejects-timestamp-granularities.md): `litellm.UnsupportedParamsError: Setting 'timestamp_granularities' is not supported by groq. To drop it from the call, se`
- [langchain 1.5.7 imports missing DEFAULT_LANGSMITH_GATEWAY from @langchain/core 1.2.6](fixes/langchain-1-5-7-imports-missing-default-langsmith-gateway-from-langchain-core-1.md): `SyntaxError: The requested module '@langchain/core/utils/gateway' does not provide an export named 'DEFAULT_LANGSMITH_GA`
- [LiteLLM UnsupportedParamsError for reasoning.effort once a Router registers the model](fixes/litellm-unsupportedparamserror-for-reasoning-effort-once-a-router-registers-the.md): `UnsupportedParamsError, raised locally; the request never reaches the upstream, which accepts reasoning.effort. The same`
- [Gemini CLI drops and replays a long silent tool call after the 300 second body timeout](fixes/gemini-cli-drops-and-replays-a-long-silent-tool-call-after-the-300-second-body-t.md): `UND_ERR_BODY_TIMEOUT`
- [OpenCode grep and glob fail on Windows with EUNKNOWN uv_spawn because Smart App Control blocks rg.exe](fixes/opencode-grep-and-glob-fail-on-windows-with-eunknown-uv-spawn-because-smart-app.md): `EUNKNOWN: unknown error, uv_spawn`
- [npx @modelcontextprotocol/inspector-client fails to start (v1)](fixes/npx-modelcontextprotocol-inspector-client-fails-to-start-v1.md): `Error: Cannot find module '…/node_modules/@modelcontextprotocol/server/build/index.js'`
- [Stagehand init fails with Premature close creating a Browserbase session on Node 24.17](fixes/stagehand-init-fails-with-premature-close-creating-a-browserbase-session-on-node.md): `FetchError: Invalid response body while trying to fetch https://api.browserbase.com/v1/sessions: Premature close`
- [smolagents UnicodeDecodeError reloading a saved agent or tool on Windows](fixes/smolagents-unicodedecodeerror-reloading-a-saved-agent-or-tool-on-windows.md): `UnicodeDecodeError while reading the saved file.`
- [CrewAI image auto-resize fails with ValueError height and width must be > 0](fixes/crewai-image-auto-resize-fails-with-valueerror-height-and-width-must-be-0.md): `ValueError: height and width must be > 0 inside resize; the processor then sends the original oversized image, which the`
- [Cursor premium models fail with Network Error or a Cloudflare page while Auto works: personal API key toggle](fixes/cursor-premium-models-fail-with-network-error-or-a-cloudflare-page-while-auto-wo.md): `ERROR_NETWORK_ERROR`

## License

The text in this repository is licensed under CC BY 4.0. Each fix links its original source.
