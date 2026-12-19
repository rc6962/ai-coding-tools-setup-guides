# Use Goose with LittleUsedBox

> Run Block's open-source Goose coding agent against LittleUsedBox's OpenAI-compatible API with one prepaid key.

Goose is a local CLI and desktop autonomous coding agent that executes shell commands, edits files, and runs tools. Configuring it for LittleUsedBox lets you switch between Claude, GPT, GLM, DeepSeek, and uncensored models without managing multiple provider accounts.

## Configure

Set the OpenAI-compatible environment variables in your shell or `~/.config/goose/config.yaml`:

```bash
export GOOSE_PROVIDER=openai
export GOOSE_MODEL=gpt-6.1-sol
export OPENAI_HOST=https://littleusedbox.com
export OPENAI_BASE_PATH=v1/chat/completions
export OPENAI_API_KEY=YOUR_LittleUsedBox_KEY
```

Or run `goose configure` and select:

- **Provider**: `OpenAI` (or `OpenAI Compatible`)
- **API Host / Base URL**: `https://littleusedbox.com/v1`
- **API Key**: `YOUR_LittleUsedBox_KEY`
- **Model**: `gpt-6.1-sol` (or any model ID from `/v1/models`)

Example `~/.config/goose/config.yaml`:

```yaml
GOOSE_PROVIDER: openai
GOOSE_MODEL: claude-sonnet-5-5
OPENAI_HOST: https://littleusedbox.com
OPENAI_BASE_PATH: v1/chat/completions
```

## Choosing a model

- `claude-opus-5-5` — maximum reasoning for complex multi-step engineering tasks.
- `claude-sonnet-5-5` — fast, reliable default for autonomous tool use.
- `gpt-6.1-sol` — balanced speed and cost for everyday coding sessions.
- `glm-5.3-uncensored` — uncensored variant for unrestricted technical workflows.
- `deepseek-v4.1-flash` — high-throughput, low-cost execution for repetitive edits.

## Notes

- Keep `YOUR_LittleUsedBox_KEY` in Goose's keychain or shell environment rather than committing it in project configs.
- Check live model IDs and context windows anytime at `https://littleusedbox.com/v1/models` or `https://littleusedbox.com/pricing`.
- If a long agent loop hits a balance limit (`402`), top up your key in the dashboard and resume.

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
