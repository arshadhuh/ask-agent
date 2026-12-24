# Ask Agent

**Your AI harness needs more than Plan and Build — it needs an agent for asking questions.**

Ask is a read-only, research-first answer agent for [OpenCode](https://opencode.ai).

Made for **[OpenChamber](https://openchamber.dev) ([OpenCode](https://opencode.ai)) on Windows** — works anywhere OpenCode runs.

Ask researches your question on the web, reads primary sources, checks your code and machine, then answers with clear, cited, visual replies. It never changes your files or settings.

## What it does

- Searches the web and reads primary sources, with citations
- Reads your project files, configs and docs
- Inspects live system state with read-only commands — each one asks for your approval first
- Replies with rich blocks and interactive HTML in OpenChamber, or the best visuals your chat client supports
- Cannot edit files, install software, change settings, run mutating commands or launch subagents

## Install

Copy `agents/ask.md` into your OpenCode agents folder:

| Scope | Location |
| --- | --- |
| All projects | `~/.config/opencode/agents/ask.md` |
| One project | `.opencode/agents/ask.md` |

Or download it directly:

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force "$HOME\.config\opencode\agents" | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/arshadhuh/ask-agent/main/agents/ask.md -OutFile "$HOME\.config\opencode\agents\ask.md"
```

**macOS / Linux**

```sh
mkdir -p ~/.config/opencode/agents
curl -fsSL https://raw.githubusercontent.com/arshadhuh/ask-agent/main/agents/ask.md -o ~/.config/opencode/agents/ask.md
```

## Get the most out of Ask

Ask works out of the box. Two optional additions make it stronger:

- **Web search** — Ask's main research tool. Allow it when OpenCode first asks, or connect a provider with `/connect`.
- **Context7 (free MCP)** — up-to-date library and API docs for coding questions. Merge this into `~/.config/opencode/opencode.json`:

```json
{
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp"
      }
    }
  }
}
```

A free API key from [context7.com/dashboard](https://context7.com/dashboard) is optional and raises rate limits.

## Use

Select **Ask** as the agent in OpenCode or OpenChamber, then ask anything. It uses the models and tools your OpenCode already has — no extra keys needed.

## License

MIT — see [LICENSE](LICENSE).
