# LLM API Key Tester

A single-file, browser-based tool to validate API keys and test prompts across multiple LLM providers. It can also generate copyable `curl` commands.

## View Live Demo
You do not need to run anything locally. Just open <https://open-loong.github.io/ai-apikey-tester/index.html> to see the real UI behavior.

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
   - This is a single HTML file and runs fully in your browser (no backend server).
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
- This tool has **no backend server**. Your API key is used in the browser to call the selected provider, and is not saved anywhere on GitHub/any server by this project.
- From the project's side, there is no server-side “API key leak” risk (because there is no backend); the only sensitivity is your local browser storage.
- For convenience, the tool stores data in your browser's `localStorage`:
  - History and favorites may include the **raw** `API Key` value (not only a masked string).
  - History is capped (up to 100 entries).
- If you use a shared/public machine, treat this as sensitive local data and clear `localStorage` (or use browser private mode).

## Troubleshooting
- CORS/network errors: requests are made directly from the browser, so the provider must allow cross-origin requests. Consider using a local proxy/backend if needed.
- “Fetch Models” fails:
  - some vendors do not support auto model fetching and rely on defaults
  - try another vendor option, or use **Custom**

