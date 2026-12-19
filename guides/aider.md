# Use Aider with LittleUsedBox

> Run Aider (terminal pair-programmer) against LittleUsedBox through its OpenAI-compatible endpoint.

[Aider](https://aider.chat) is a command-line AI pair programmer. It accepts any OpenAI-compatible base URL, so it works with LittleUsedBox in two lines of config.

## Configure

Put the settings in `~/.aider.conf.yml`:

```yaml
model: openai/gpt-6.1-sol
openai-api-base: https://littleusedbox.com/v1
openai-api-key: YOUR_LittleUsedBox_KEY
```

Or pass them on the command line:

```bash
aider --model openai/gpt-6.1-sol \
      --openai-api-base https://littleusedbox.com/v1 \
      --openai-api-key YOUR_LittleUsedBox_KEY
```

## Choosing a model

Any model ID from the [model list](https://littleusedbox.com/pricing) works, for example:

- `openai/gpt-6.1-sol`, `openai/gpt-6-luna`
- `openai/glm-5.3`, `openai/deepseek-v4.1-flash`, `openai/kimi-k3`, `openai/grok-4.7`
- Uncensored: `openai/glm-5.3-uncensored`, `openai/deepseek-v4.1-flash-1017-abliterated`

For Claude models, Aider's `anthropic/` prefix needs an Anthropic provider block (`ANTHROPIC_API_BASE`), or simply use the OpenAI-compatible IDs above.

## Notes

- If Aider warns about unknown model metadata, add `--model-metadata-file` or set `model_edit_format`; the request still goes through.
- Keep the key out of shell history by exporting it: `export OPENAI_API_KEY=sk-...` and using `--openai-api-key $OPENAI_API_KEY`.

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
