# Use Continue with LittleUsedBox

> Connect the Continue VS Code or JetBrains extension to LittleUsedBox using one API key for Claude, GPT, DeepSeek, GLM, Kimi, Grok, and uncensored models.

Continue is an open-source IDE coding assistant with inline autocomplete, chat, and agent edits. Point it at LittleUsedBox's OpenAI-compatible or Anthropic-compatible endpoint to access every model from one prepaid balance.

## Configure

Open `~/.continue/config.yaml` (or `~/.continue/config.json` on older Continue releases) and add your LittleUsedBox models:

```yaml
name: LittleUsedBox
version: 1.0.0
schema: v1
models:
  - name: Claude Sonnet 5.5
    provider: anthropic
    model: claude-sonnet-5-5
    apiBase: https://littleusedbox.com
    apiKey: YOUR_LittleUsedBox_KEY
  - name: GPT-6.1 Sol
    provider: openai
    model: gpt-6.1-sol
    apiBase: https://littleusedbox.com/v1
    apiKey: YOUR_LittleUsedBox_KEY
  - name: DeepSeek V4.1 Flash
    provider: openai
    model: deepseek-v4.1-flash
    apiBase: https://littleusedbox.com/v1
    apiKey: YOUR_LittleUsedBox_KEY
```

If your setup uses `config.json`:

```json
{
  "models": [
    {
      "title": "GPT-6.1 Sol (LittleUsedBox)",
      "provider": "openai",
      "model": "gpt-6.1-sol",
      "apiBase": "https://littleusedbox.com/v1",
      "apiKey": "YOUR_LittleUsedBox_KEY"
    }
  ]
}
```

## Choosing a model

- `claude-opus-5-5` — deepest reasoning for architecture and multi-file edits (`provider: anthropic`, `apiBase: https://littleusedbox.com`).
- `claude-sonnet-5-5` — fast daily coding and refactoring (`provider: anthropic`, `apiBase: https://littleusedbox.com`).
- `gpt-6.1-sol` — strong general coding and tool calls over `/v1`.
- `deepseek-v4.1-flash` — ultra-low-cost chat and quick completions over `/v1`.
- `glm-5.3-uncensored` — uncensored coding and security research over `/v1`.

## Notes

- Use `https://littleusedbox.com` (without `/v1`) for `provider: anthropic`, and `https://littleusedbox.com/v1` for `provider: openai`.
- Never commit `~/.continue/config.yaml` with a live key; use `${{ secrets.LUB_API_KEY }}` or environment variables if sharing configs.

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
