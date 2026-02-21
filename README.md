# LLM Dev Environment

A GitHub template repo with a devcontainer pre-configured with LLM coding CLIs and VS Code extensions.

## What's included

### CLIs

| Tool | Install method |
|------|---------------|
| [Claude Code](https://claude.ai/code) | Native installer |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | npm |
| [OpenAI Codex](https://github.com/openai/codex) | npm |

### VS Code extensions

- [Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)
- [Gemini Code Assist](https://marketplace.visualstudio.com/items?itemName=Google.geminicodeassist)
- [OpenAI Codex](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt)

## Usage

Click **Use this template** on GitHub, or:

```bash
gh repo create my-project --template <your-username>/llm-devcontainer
```

Then open in Codespaces or VS Code Dev Containers.

## API keys

Set these as [Codespaces secrets](https://github.com/settings/codespaces) for automatic availability:

- `ANTHROPIC_API_KEY`
- `GEMINI_API_KEY` / `GOOGLE_API_KEY`
- `OPENAI_API_KEY`

## License

MIT
