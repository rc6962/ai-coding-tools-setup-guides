# AI Coding Tools — Setup Guides

Most AI coding tools accept a custom **base URL** and **API key**. That means one OpenAI- or Anthropic-compatible gateway key can power all of them.

## Claude Code

```json
// ~/.claude/settings.json
{"env": {"ANTHROPIC_BASE_URL": "https://littleusedbox.com", "ANTHROPIC_AUTH_TOKEN": "sk-YOUR_KEY"}}
```

Then run `claude` and pick a model with `/model`.

## Codex CLI

```bash
export OPENAI_BASE_URL="https://littleusedbox.com/v1"
export OPENAI_API_KEY="sk-YOUR_KEY"
codex
```

## OpenCode

```json
// ~/.config/opencode/opencode.json
{"provider": {"littleusedbox": {"npm": "@ai-sdk/openai-compatible",
  "options": {"baseURL": "https://littleusedbox.com/v1", "apiKey": "sk-YOUR_KEY"}}}}
```

## Cline / Continue / Cursor / VS Code

In settings choose **OpenAI Compatible** (or Anthropic), set the base URL to `https://littleusedbox.com/v1` (Anthropic: `https://littleusedbox.com`) and paste your key.

## Aider

```bash
aider --model openai/glm-5.3 --openai-api-base https://littleusedbox.com/v1 --openai-api-key sk-YOUR_KEY
```

## Tool links

- [Claude Code docs](https://docs.anthropic.com/en/docs/claude-code)
- [OpenCode](https://github.com/sst/opencode)
- [Cline](https://github.com/cline/cline)
- [Aider](https://github.com/Aider-AI/aider)
- [Continue](https://github.com/continuedev/continue)
- [Codex CLI](https://github.com/openai/codex)
- [ollama](https://github.com/ollama/ollama)

More docs: https://littleusedbox.com/docs/quickstart


---

*Last reviewed: 2026 — see [littleusedbox.com](https://littleusedbox.com) for live pricing.*
