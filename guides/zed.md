# Use Zed's Agent Panel with LittleUsedBox

> Configure the Zed editor to use LittleUsedBox as an OpenAI-compatible provider for its Agent Panel.

[Zed](https://zed.dev) supports custom OpenAI-compatible providers in its Agent Panel through `settings.json`.

## Configure

Open `~/.config/zed/settings.json` (macOS: `~/Library/Application Support/Zed/settings.json`) and add:

```json
{
  "language_models": {
    "openai": {
      "api_url": "https://littleusedbox.com/v1",
      "available_models": [
        {
          "name": "gpt-6.1-sol",
          "display_name": "GPT-6.1 Sol (LittleUsedBox)",
          "max_tokens": 1050000
        },
        {
          "name": "glm-5.3",
          "display_name": "GLM-5.3 (LittleUsedBox)",
          "max_tokens": 200000
        }
      ]
    }
  }
}
```

Then supply your LittleUsedBox key when Zed asks for the OpenAI API key (stored in the system keychain), or set `OPENAI_API_KEY` in the environment Zed is started from.

## Notes

- Model IDs come from the [model list](https://littleusedbox.com/pricing); add any of them to `available_models`.
- `max_tokens` is the model's context window — take the value from the model's row on the pricing page.
- Uncensored models (e.g. `glm-5.3-uncensored`, `deepseek-v4.1-flash-1017-abliterated`) work the same way — just add them to the list.
- If a Zed version doesn't expose `api_url` under `language_models.openai`, use the OpenAI-compatible `API base URL` field in Settings → AI.

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
