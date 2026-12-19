# Use Hermes Agent with LittleUsedBox

> Point Hermes Agent (Nous Research) at LittleUsedBox as a custom OpenAI-compatible provider. Hermes is the terminal/chat agent from https://hermes-agent.nousresearch.com — it reads providers from `~/.hermes/config.yaml`.

[Hermes Agent](https://hermes-agent.nousresearch.com/docs) supports any OpenAI-compatible endpoint through `custom_providers`. Add LittleUsedBox once and every model in the catalog (Claude, GPT, Gemini, GLM, DeepSeek, Kimi, Grok and the uncensored variants) becomes selectable with `/model`.

## Configure

1. Put your key in an environment variable (e.g. `LITTLEUSEDBOX_API_KEY` in `~/.hermes/.env`):

```
LITTLEUSEDBOX_API_KEY=sk-YOUR_KEY
```

2. Add the provider under `custom_providers:` in `~/.hermes/config.yaml`:

```yaml
custom_providers:
  - name: LittleUsedBox
    base_url: https://littleusedbox.com/v1
    key_env: LITTLEUSEDBOX_API_KEY
    model: claude-opus-5-5
```

3. Restart Hermes and pick a model with `/model`, or set the default:

```bash
hermes config set model LittleUsedBox/claude-opus-5-5
```

## Model IDs

Use the IDs from the [model list](https://littleusedbox.com/pricing), for example `claude-opus-5-5`, `claude-sonnet-5-5`, `gpt-6.1-sol`, `glm-5.3`, `deepseek-v4.1-flash`, `kimi-k3`, `grok-4.7`. Uncensored variants such as `glm-5.3-uncensored` and `deepseek-v4.1-flash-1017-abliterated` work the same way.

## Notes

- `base_url` must end with `/v1` — Hermes appends `/chat/completions`.
- The key belongs in `~/.hermes/.env` (mode 600), never in `config.yaml`.
- Full Hermes docs: https://hermes-agent.nousresearch.com/docs

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
