# Use Roo Code with LittleUsedBox

> Route Roo Code's API calls through LittleUsedBox to access Claude, GPT, , and other models under a single key.

Roo Code is a VS Code extension forked from Cline that adds custom modes and an enhanced agent loop. It supports both OpenAI-compatible and Anthropic-compatible providers natively.

## Configure

**OpenAI-compatible models** (Claude, GPT, , DeepSeek, , Grok):

1. Open VS Code Settings (`Ctrl+,` / `Cmd+,`)
2. Search for **Roo Code: API Provider**
3. Set **Provider** to `OpenAI`
4. Set **Base URL** to `https://littleusedbox.com/v1`
5. Set **API Key** to `YOUR_LittleUsedBox_KEY`
6. Set **Model ID** to your chosen model (e.g. `claude-sonnet-5-5`)

**Anthropic-compatible models** (Claude family):

1. Set **Provider** to `Anthropic`
2. Set **Base URL** to `https://littleusedbox.com`
3. Set **API Key** to `YOUR_LittleUsedBox_KEY`
4. Set **Model ID** to `claude-opus-5-5`, `claude-sonnet-5-5`, or `claude-haiku-5-5`

Or edit `settings.json` directly:

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
