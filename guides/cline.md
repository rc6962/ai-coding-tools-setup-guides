# Use Cline with LittleUsedBox

> Connect the Cline VS Code extension to LittleUsedBox. Use the Anthropic provider for Claude models and the OpenAI-compatible provider for everything else.

[Cline](https://cline.bot) is an open-source coding agent for VS Code. It talks to any OpenAI-compatible or Anthropic-compatible endpoint, so LittleUsedBox works out of the box.

## Configure in VS Code

Open the Cline sidebar → gear icon (Settings) → **API Configuration**:

| Setting | Value |
|---|---|
| API Provider | OpenAI Compatible |
| Base URL | `https://littleusedbox.com/v1` |
| API Key | Your LittleUsedBox key |
| Model ID | `gpt-6.1-sol`, `glm-5.3`, `deepseek-v4.1-flash`, `kimi-k3`, `grok-4.7` … (any ID from the [model list](https://littleusedbox.com/pricing)) |

For Claude models switch **API Provider** to **Anthropic** and use:

| Setting | Value |
|---|---|
| Base URL | `https://littleusedbox.com` |
| API Key | Your LittleUsedBox key |
| Model ID | `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5` |

## Notes

- If Cline asks for the context window or max output tokens, take them from the model's row on the [pricing page](https://littleusedbox.com/pricing). Models that query `GET /v1/models` read them automatically.
- Uncensored models (e.g. `glm-5.3-uncensored`, `deepseek-v4.1-flash-1017-abliterated`) work with the same settings.
- Cline stores keys in its own settings; use a LittleUsedBox key you can rotate from the dashboard.

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
