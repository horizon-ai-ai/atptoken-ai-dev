# Run Claude Code on ATP

> Source: https://atptoken.ai/docs/cb-claude-code/

Set a few environment variables and Claude Code runs through the Gateway, using a project key and a model the project allows. No code changes.

## 1. Create a project API key

Sign in at atptoken.ai and create (or choose) an organization, then a workspace, then a project. All three must exist before you can create a key. Then create an API key in that project. Each key belongs to one project and inherits its allowed models and credit balance. Copy the full secret, because it's shown only once. See [Managing API keys](https://atptoken.ai/docs/console-keys.md).

## 2. Point Claude Code at the Gateway

Set the base URL without `/v1` (Claude Code appends `/v1/messages` itself), send the key as the auth token, and clear `ANTHROPIC_API_KEY` so it doesn't take precedence.

macOS and Linux use the first tab, Windows the second. These settings last until you close the terminal.

```bash
export ANTHROPIC_BASE_URL="https://api.atptoken.ai"
export ANTHROPIC_AUTH_TOKEN="atp-..."
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="claude-sonnet-4-6"
claude
```

```PowerShell
$env:ANTHROPIC_BASE_URL = "https://api.atptoken.ai"
$env:ANTHROPIC_AUTH_TOKEN = "atp-..."
$env:ANTHROPIC_API_KEY = ""
$env:ANTHROPIC_MODEL = "claude-sonnet-4-6"
claude
```

To keep the settings, put them in `~/.claude/settings.json` instead (on Windows, `%USERPROFILE%\.claude\settings.json`):

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.atptoken.ai",
    "ANTHROPIC_AUTH_TOKEN": "atp-...",
    "ANTHROPIC_API_KEY": ""
  },
  "model": "claude-sonnet-4-6"
}
```

Use this file in your home folder, not a project's `.claude/settings.json`: that one is usually committed to git, and the key would go with it.

## 3. Pick an allowed model

`ANTHROPIC_MODEL` must be enabled for the key's project and served on `/v1/messages`. Don't look for it in `GET /v1/models`: that is the OpenAI-format list, and `claude-*` models are not on it. Call `GET /v1/project/models` with the same key for the project's complete list.

```bash
curl https://api.atptoken.ai/v1/project/models \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN"
```

A model the project isn't allowed to call returns `403` (not billed); a model served on a different endpoint returns `422` naming that endpoint. See [List the models your key can use](https://atptoken.ai/docs/models.md).

## 4. Verify

1. In Claude Code, run `/status`. The base URL should be `https://api.atptoken.ai`, and the auth token should come from `ANTHROPIC_AUTH_TOKEN`.
2. Send a short prompt.
3. Open the Console. The call shows up under Request logs, and the credits it spent appear on the Usage page. See [Usage & logs](https://atptoken.ai/docs/monitoring.md).

## Troubleshooting

- **`/status` shows no base URL**: Claude Code didn't pick up the settings. Quit it, then start it again from the terminal where you set the variables, or check `settings.json`. Values under `env` in that file win over the ones in your terminal.
- **`401`**: the key is missing, wrong, or revoked. Check `ANTHROPIC_AUTH_TOKEN`, and that `ANTHROPIC_API_KEY` is empty.
- **`403` with a JSON body**: the project hasn't enabled this model. Pick one from step 3, or enable it in the Console under Resources.
- **`403` with an HTML page**: the base URL is wrong, or your company network blocked the request. The base URL must be exactly `https://api.atptoken.ai`.
- **`404`**: the base URL ends in `/v1`, so the request goes to `/v1/v1/messages`. Remove `/v1`.
- **`422`**: this model is served on a different endpoint. Choose a `claude-*` model.

> **Codex too**
>
> The same idea works for Codex and other agents that use the OpenAI or Anthropic wire format. See [Connect any coding agent](https://atptoken.ai/docs/agents.md) for the Codex config.

## Next steps

- [Connect any coding agent](https://atptoken.ai/docs/agents.md) — Codex, Cline, and other agents on the same Gateway.
- [List the models your key can use](https://atptoken.ai/docs/models.md) — List the model ids you can set as `ANTHROPIC_MODEL`.
- [Usage & logs](https://atptoken.ai/docs/monitoring.md) — Find each Claude Code call and the credits it used.
