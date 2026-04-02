# LLM API Key Tester

A single-file, browser-based tool to validate API keys and test prompts across multiple LLM providers. It can also generate copyable `curl` commands.

## What you can do
- Choose a vendor/provider and fill in `Base URL` and `API Key` (if required).
- Fetch model lists when the selected vendor supports it; otherwise it falls back to built-in defaults (or `Custom`).
- Test a prompt and view the response and request latency.
- Save test cases to **Favorites** and run **Test All**.
- Browse **History**, reload previous configs, and clear history.
- Generate `curl` commands in either:
  - Linux/macOS (bash)
  - Windows (cmd)

## Supported providers
- Anthropic (Claude)
- OpenAI
- Gemini (Google)
- OpenRouter
- GLM (ZhiPu AI)
- Kimi (Moonshot)
- DeepSeek
- Qwen (Alibaba Cloud)
- Tencent Hunyuan (Anthropic-compatible)
- Doubao (ByteDance)
- LM Studio (local)
- Ollama Local
- Ollama Cloud
- Custom (OpenAI-compatible style endpoint)

## Quick start
1. Open `llm-key-tester.html` in your browser (no install/build step).
2. Click a vendor pill (e.g. OpenAI / Anthropic / Ollama).
3. Fill:
   - `Base URL`
   - `API Key` (only if the vendor requires it)
   - select a `Model` (or click **Fetch Models**)
4. Enter a prompt and click **Send Test**.
5. (Optional) Copy the generated `curl` from the `curl 命令` / `curl Command` box.

## Request format notes
- No streaming is supported in the current implementation.
- `max_tokens` is fixed to `256`.
- The tool sends only a single `user` message (no system prompt).
- “Reasoning Effort” is applied only for providers/models that the UI knows how to support (Anthropic / OpenAI-compat / OpenRouter-compat).

## Storage & security
- Favorites and history are stored in your browser's `localStorage`.
- Favorites store the raw `API Key` value (not only a masked string). Avoid using this tool on shared machines.
- History is capped (up to 100 entries).

## Troubleshooting
- CORS/network errors: requests are made directly from the browser, so the provider must allow cross-origin requests. Consider using a local proxy/backend if needed.
- “Fetch Models” fails:
  - some vendors do not support auto model fetching and rely on defaults
  - try another vendor option, or use **Custom**

