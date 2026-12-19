# Use Tabby with LittleUsedBox

> Connect self-hosted Tabby's chat and code-assistant server to LittleUsedBox's OpenAI-compatible models with one API key.

Tabby is a self-hosted AI coding server that integrates with VS Code, JetBrains, Vim, and Neovim. Pointing Tabby's chat and completion model config at LittleUsedBox gives your team centralized billing and frontier cloud models behind your own Tabby instance.

## Configure

In Tabby's `~/.tabby/config.toml` (for Tabby Server 0.12+), configure LittleUsedBox under `[model.chat.http]` (and optionally `[model.completion.http]`):

```toml
[model.chat.http]
kind = "openai/chat"
model_name = "gpt-6.1-sol"
api_endpoint = "https://littleusedbox.com/v1"
api_key = "YOUR_LittleUsedBox_KEY"

[model.completion.http]
kind = "openai/chat"
model_name = "deepseek-v4.1-flash"
api_endpoint = "https://littleusedbox.com/v1"
api_key = "YOUR_LittleUsedBox_KEY"
```

If running Tabby via Docker, mount `~/.tabby/config.toml` into `/data/config.toml`:

```bash
docker run -it --rm -p 8080:8080 -v $HOME/.tabby:/data \
  tabbyml/tabby serve
```

## Choosing a model

- `deepseek-v4.1-flash` — fast, ultra-low-cost model ideal for high-frequency IDE requests.
- `gpt-6.1-sol` — strong code generation and explanations in Tabby chat.
- `claude-sonnet-5-5` — high-accuracy refactoring and code review.
- `glm-5.3-uncensored` — uncensored chat model when unrestricted output is needed.

## Notes

- Keep `api_endpoint` set to `https://littleusedbox.com/v1` (OpenAI-compatible).
- Protect `~/.tabby/config.toml` (`chmod 600`) because it holds your `YOUR_LittleUsedBox_KEY` in plaintext.
- Use a dedicated subkey from the LittleUsedBox dashboard with a spend limit for shared team Tabby servers.

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
