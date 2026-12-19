# Use Windsurf with LittleUsedBox

> Route Windsurf through LittleUsedBox via the OpenAI-compatible custom provider — requires an active paid plan with BYOK enabled.

Windsurf (formerly Codeium) is an AI-powered IDE extension offering inline completions and the Cascade agent. Native Bring Your Own Key support is locked to paid tiers; the custom provider path below is the only way to use LittleUsedBox.

## Configure

**Honest caveat**: Windsurf's built-in BYOK feature is gated behind Pro or Enterprise plans. Free-tier users must upgrade before any external API key is accepted.

**OpenAI-compatible custom provider** (paid plans only):

1. Open Windsurf Settings → **API & Models**
2. Under **Custom Provider**, toggle it on
3. Set **Provider Name** to `LittleUsedBox`
4. Set **Base URL** to `https://littleusedbox.com/v1`
5. Paste your key into **API Key** (`YOUR_LittleUsedBox_KEY`)
6. Set **Model** to one of the supported IDs (e.g. `claude-sonnet-5-5`)

If the UI exposes a raw config file, it may live at:

Guide also on GitHub: https://github.com/rc6962/ai-coding-tools-setup-guides
