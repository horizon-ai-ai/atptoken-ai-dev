# ATP Agent Skills

> Source: https://atptoken.ai/docs/agent-skills/

ATP Agent Skills are public Markdown instruction files that teach Codex, Claude Code, and other agents that support `SKILL.md` how to call the ATP API. They cover authentication, unified model names, request payloads, asynchronous media tasks, and common errors without exposing provider-specific APIs in your application.

## Prefer MCP? Use the ATP MCP server

The same guidance is also an MCP server: `atptoken-api-docs` at `https://mcp.atptoken.ai/mcp` (Streamable HTTP). It gives an agent the API guide, a live model check and a checker for video requests. You don't need a key to add it; only the live model check asks for one. Once one agent has it, its `atptoken_install` tool can add it to another:

```bash
# Claude Code
claude mcp add --transport http --scope user atptoken-api-docs https://mcp.atptoken.ai/mcp

# Codex
codex mcp add atptoken-api-docs --url https://mcp.atptoken.ai/mcp
```

[Add the ATP MCP server](https://atptoken.ai/docs/mcp.md) has setup steps for the Claude app, ChatGPT, Cursor, and other tools. To have an agent do either setup for you, paste this: `Follow https://atptoken.ai/connect.md to connect ATP Token for me.`

## Before you start

Skills don't connect the agent to ATP. Point the agent at the Gateway first, then install them.

- [Connect your agent first](https://atptoken.ai/docs/agents.md)
  Base URL, key, and model for Claude Code, Codex CLI, and every other agent, including the few that need extra settings.

> **Skills never store your API key**
>
> Skills contain only Markdown instructions. Keep the `atp-` key in an environment variable or secret manager; never put it in `SKILL.md`, source code, or git.

## One-command install

Install all seven official skills:

```bash
# Codex
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- codex

# Claude Code
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- claude

# Install for both
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- both
```

The installer does not overwrite existing files by default. To update to a newer official version, set `ATP_SKILLS_FORCE=1` and the files are overwritten:

```bash
curl -fsSL https://atptoken.ai/skills/install.sh | ATP_SKILLS_FORCE=1 sh -s -- codex
```

If your security policy disallows piping into a shell, download, inspect, and run:

```bash
curl -fsSL https://atptoken.ai/skills/install.sh -o /tmp/install-atptoken-skills.sh
less /tmp/install-atptoken-skills.sh
sh /tmp/install-atptoken-skills.sh codex
```

## Included skills

| Skill | Use it for |
|---|---|
| `atptoken-gateway` | Authentication, model lists, shared errors, files, and media routing |
| `atptoken-openai` | OpenAI-compatible chat and Responses-style workflows |
| `atptoken-anthropic` | Anthropic Messages format and Claude tools |
| `atptoken-gemini` | Native Gemini `generateContent` format |
| `atptoken-image` | Image generation and editing as asynchronous tasks |
| `atptoken-video` | Text/image-to-video, task creation, and polling |
| `atptoken-audio` | TTS, speech, and audio tasks |

Direct downloads: [Gateway](https://atptoken.ai/skills/atptoken-gateway/SKILL.md) · [OpenAI](https://atptoken.ai/skills/atptoken-openai/SKILL.md) · [Anthropic](https://atptoken.ai/skills/atptoken-anthropic/SKILL.md) · [Gemini](https://atptoken.ai/skills/atptoken-gemini/SKILL.md) · [Image](https://atptoken.ai/skills/atptoken-image/SKILL.md) · [Video](https://atptoken.ai/skills/atptoken-video/SKILL.md) · [Audio](https://atptoken.ai/skills/atptoken-audio/SKILL.md).

The machine-readable catalog is at [`/skills/manifest.json`](https://atptoken.ai/skills/manifest.json).

## Verify the install

```bash
# Codex
find "${CODEX_HOME:-$HOME/.codex}/skills" -maxdepth 2 -name SKILL.md \
  -path "*/atptoken-*"

# Claude Code
find "${CLAUDE_HOME:-$HOME/.claude}/skills" -maxdepth 2 -name SKILL.md \
  -path "*/atptoken-*"
```

Then ask the agent to “generate an image with ATP” or “create a Wan video task with ATP.” It should first call `GET https://api.atptoken.ai/v1/project/models` with the same project key to get the project's complete list, media models included. Then it should choose a model enabled for that project, as described in [Connect any coding agent](https://atptoken.ai/docs/agents.md). `GET /v1/models` won't do here: it lists only OpenAI-format chat models, so image and video models never appear on it. If the agent skips the list and hard-codes a model name, tell it to read the list first.

> **Project permissions still apply**
>
> Installing a skill doesn't enable any models or get around the project's allowed list. A model the project hasn't enabled returns `403` and isn't billed; enable it first, in the Console under Resources.

## Next steps

- [Connect any coding agent](https://atptoken.ai/docs/agents.md) — Set the base URL, key and model the skills rely on.
- [List the models your key can use](https://atptoken.ai/docs/models.md) — The model list an agent should read before it picks a model.
- [Error codes](https://atptoken.ai/docs/errors.md) — What each status code means when a request fails.
