# ai-coding-tools-setup-guides

A curated index of setup guides for 16 AI-powered coding agents and editors. Each guide walks you through wiring the tool to your own API endpoints so you control cost, routing, and provider selection.

## Supported Tools

| Tool | Type | Primary Setup File |
|------|------|--------------------|
| [Claude Code](./guides/claude-code.md) | CLI Agent | `.claude/settings.json` |
| [Cursor](./guides/cursor.md) | IDE | `~/.cursor/mcp.json` |
| [OpenCode](./guides/opencode.md) | CLI Agent | `opencode.json` |
| [Cline](./guides/cline.md) | VS Code Extension | `cline_mcp_settings.json` |
| [Roo Code](./guides/roo-code.md) | VS Code Extension | `.roo/settings.json` |
| [Continue](./guides/continue.md) | IDE Extension | `~/.continue/config.json` |
| [Windsurf](./guides/windsurf.md) | IDE | `windsurf.config.json` |
| [Goose](./guides/goose.md) | CLI Agent | `goose.config.yaml` |
| [Tabby](./guides/tabby.md) | Self-hosted Completion | `tabby.yaml` |
| [Hermes Agent](./guides/hermes-agent.md) | CLI Agent | `.hermes/config.toml` |
| [Aider](./guides/aider.md) | CLI Pair Programmer | `.aider.conf.yml` |
| [Zed](./guides/zed.md) | Collaborative Editor | `settings.json` |
| [Codex CLI](./guides/codex-cli.md) | OpenAI CLI | `~/.codex/config.toml` |
| [Oh My Pi](./guides/oh-my-pi.md) | Raspberry Pi Agent | `oh-my-pi.conf` |
| [CommandCode](./guides/commandcode.md) | Terminal Assistant | `commandcode.yaml` |
| [VS Code (Native)](./guides/vscode-native.md) | IDE | `settings.json` |

## API Endpoints

All guides in this repository point to the following base URLs. Replace placeholder values with your own keys.

### OpenAI-Compatible Endpoint

```
https://littleusedbox.com/v1
```

Used for models routed through the OpenAI API surface (GPT-4o, o1, o3-mini, etc.).

### Anthropic Endpoint

```
https://littleusedbox.com
```

Used for Claude models routed through the Anthropic API surface (Claude Sonnet, Opus, Haiku, etc.).

> **Note:** No proxy, relay, or middleware is involved — these are direct endpoint addresses. Configure each tool's base URL and API key independently.

## Quick Start

1. Clone this repo:

   ```bash
   git clone https://github.com/<your-org>/ai-coding-tools-setup-guides.git
   cd ai-coding-tools-setup-guides
   ```

2. Open the guide for your tool in `guides/`.

3. Follow the configuration steps to set your API base URL and key.

4. Verify the connection with a test prompt.

## Documentation

Full setup documentation, model routing tables, and troubleshooting:

→ [https://littleusedbox.com/docs](https://littleusedbox.com/docs)

## Community

Join the Telegram group for support, model recommendations, and endpoint updates:

→ [https://t.me/oneapiagent](https://t.me/oneapiagent)

## Contributing

Found a tool missing from the index or an error in a guide? Open an issue or submit a pull request. Each guide follows the template in `guides/TEMPLATE.md`.

## License

MIT