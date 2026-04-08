# LLM API Key 测试工具

一个单文件、纯前端（浏览器端）工具，用于在多个 LLM 厂商之间验证 API Key 并测试提示词；同时支持生成可复制的 `curl` 命令。

## 在线查看效果
无需在本地打开 `llm-key-tester.html`，你可以直接访问该在线站点查看实际效果：<https://open-loong.github.io/ai-apikey-tester/index.html>

## 你可以做什么
- 选择厂商/模型服务，并填写 `Base URL` 与 `API Key`（如厂商需要）。
- 支持厂商提供模型列表时自动获取；不支持时会回退到内置默认模型（或使用 `Custom`）。
- 点击“发送测试”后查看响应结果与请求耗时。
- 将测试用例保存到 **收藏**，并可一键 **测试所有**。
- 浏览 **历史记录**，可重新加载之前的配置，并可清空历史。
- 在 `curl` 命令区域生成并复制：
  - Linux/macOS（bash）
  - Windows（cmd）

## 支持的厂商
- Claude（Anthropic）
- OpenAI
- Gemini（Google）
- OpenRouter
- GLM（智谱AI）
- Kimi（Moonshot）
- DeepSeek
- Qwen（阿里云）
- 腾讯云 Hunyuan（Anthropic 兼容）
- 豆包（字节跳动）
- LM Studio（本地）
- Ollama Local
- Ollama Cloud
- Custom（OpenAI 风格兼容地址）

## 使用方法（Quick Start）
1. 直接在浏览器打开 `llm-key-tester.html`（无需安装/构建）。
   - 这是单个 HTML 文件，纯前端运行，不包含任何后端服务。
2. 点击左侧的厂商按钮（例如 OpenAI / Anthropic / Ollama）。
3. 填写：
   - `Base URL`
   - `API Key`（仅当厂商需要认证时）
   - 选择 `Model`（或点击 **Fetch Models / 获取模型列表**）
4. 输入提示词，点击 **发送测试**。
5. （可选）在 `curl 命令 / curl Command` 区域复制生成的 `curl`。

## 请求格式说明
- 当前实现不支持流式输出。
- `max_tokens` 固定为 `256`。
- 请求只包含一条 `user` 消息（不提供 system prompt）。
- “推理力度”只会在 UI 已知支持的厂商/模型上生效（Anthropic / OpenAI 兼容 / OpenRouter 兼容）。

## 本地存储与安全
- 本工具没有任何后端服务。你的 API Key 只在浏览器端用于请求所选 LLM 厂商，并且**不会由本项目保存到任何服务器/云端**。
- 从项目本身的“服务端”角度不存在 API Key 泄露风险（因为没有后端）；唯一需要注意的是本地浏览器存储的安全性。
- 为了便于使用，本工具会把数据写入浏览器的 `localStorage`：
  - 历史记录/收藏可能包含“原始 API Key”（不是仅保存掩码）。
  - 历史记录最多保留 100 条。
- 如果你在共享/公用设备上使用，请把它当作敏感的本地数据，使用后清理浏览器 `localStorage` 或使用隐私/无痕模式。

## 常见问题
- CORS/网络错误：因为请求是从浏览器直接发出的，厂商需要允许跨域请求；必要时建议使用本地代理/后端转发。
- “获取模型列表”失败：
  - 部分厂商不支持自动获取模型列表，会依赖默认模型
  - 可尝试切换厂商，或改用 **Custom**

