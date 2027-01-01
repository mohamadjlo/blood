# agent.openai

OpenAI-compatible Chat Completions adapter for [`pkg/agent`](../) layered on [`pkg/http`](../../http/) (`http.Call`).

Pure (`caps: []`): works with any `http.Call` provider — live `http.client` (`http.Call.FromClient`), `http.Call.Loopback`, or deterministic test stubs. Compatible with OpenAI, Azure/compatible gateways, OpenRouter, Ollama, and vLLM endpoints exposing `/v1/chat/completions`.

## Main API

- `Config`: endpoint URL, model name, API key, optional `max_tokens` and `temperature`.
- `encode_request(config, request) -> str`: serializes `agent.Request` and `mcp.Tool` schemas to Chat Completions JSON.
- `decode_response(body) -> agent.Response`: parses choices, assistant content, tool calls, finish reason, and token usage.
- `complete(config, request) -> agent.Response needs { http.Call } fails { agent.Error }`: performs one HTTP POST turn through `http.Call`.
