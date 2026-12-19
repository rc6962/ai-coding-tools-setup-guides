# Use Cline, Roo Code and Continue with LittleUsedBox

> Connect VS Code AI extensions (Cline, Roo Code, Continue) to LittleUsedBox. Use the Anthropic provider for Claude models and the OpenAI-compatible provider for GPT, GLM, DeepSeek, Kimi and Grok.


VS Code coding extensions can reach LittleUsedBox through either their Anthropic provider or their OpenAI-compatible provider. Open the extension's settings with **Ctrl+,** (**Cmd+,** on macOS) and search for the extension name.

## Claude models: Anthropic provider

| Setting | Value |
|---|---|
| Provider | Anthropic |
| Base URL | `https://littleusedbox.com` |
| API key | Your LittleUsedBox key |
| Model | Any Claude model, such as `claude-opus-5-5` or `claude-sonnet-5-5` |

## Every other model: OpenAI-compatible provider

| Setting | Value |
|---|---|
| Provider | OpenAI Compatible |
| Base URL | `https://littleusedbox.com/v1` |
| API key | Your LittleUsedBox key |
| Model ID | Any ID from the [model list](https://littleusedbox.com/pricing), such as `gpt-6.1-sol`, `glm-5.3`, `deepseek-v4.1-flash`, `kimi-k3` or `grok-4.7` |

If the extension asks for a context window or output limit, use the values on the [model page](https://littleusedbox.com/pricing). Extensions that read `GET /v1/models` pick them up automatically.
