# ⚡ Spark Code

Spark Code (`spark`) is a coding agent for the terminal. It reads your code, edits files, runs
commands and works through multi-step tasks with you, in a full-screen terminal UI. It works with
the model of your choice (OpenAI, Anthropic, Gemini, DeepSeek, Groq, xAI, Ollama, or any
OpenAI-compatible gateway), and it understands Claude Code's project files: `CLAUDE.md`,
`.claude/settings.json`, skills, slash commands, subagents, hooks, plugins and MCP servers.

This repository has the release binaries only. Each release keeps itself up to date, so only the
latest release is published here.

- [Install](#install)
- [Set up a model](#set-up-a-model)
- [Your first session](#your-first-session)
- [Permission modes](#permission-modes)
- [Slash commands](#slash-commands)
- [Project instructions and Claude Code compatibility](#project-instructions-and-claude-code-compatibility)
- [Background sessions](#background-sessions)
- [Scripts and CI (print mode)](#scripts-and-ci-print-mode)
- [More features](#more-features)
- [Updates](#updates)
- [Files and folders](#files-and-folders)
- [Uninstall](#uninstall)
- [Troubleshooting](#troubleshooting)

## Install

```bash
curl -fsSL https://github.com/zhangalex/spark-releases/releases/latest/download/install.sh | bash
```

Supported systems:

| System | Requirement |
| --- | --- |
| macOS | Apple Silicon (arm64) |
| Linux | x86_64 with glibc 2.35 or later (Ubuntu 22.04+, Debian 12+, RHEL 9+, …) |

The installer puts the binary in `~/.local/share/spark/versions/<version>` and links
`~/.local/bin/spark` to it. If `~/.local/bin` is not in your `PATH`, the installer tells you
what to add to your shell's config file, for example:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

Check the installation:

```bash
spark --version
spark doctor      # config, model and API key, settings, skills, MCP servers, installation
```

## Set up a model

Spark needs a model and an API key. API keys are only read from environment variables; Spark
never stores a key in its config file.

### Built-in providers

Export the key of your provider (for example in `~/.zshrc`) and pick a model:

| Provider | Key variable | Model names that select it |
| --- | --- | --- |
| OpenAI | `OPENAI_API_KEY` (`OPENAI_BASE_URL` changes the endpoint) | everything not listed below |
| Anthropic | `ANTHROPIC_API_KEY` | `claude…` |
| Google Gemini | `GEMINI_API_KEY` | `gemini…` |
| DeepSeek | `DEEPSEEK_API_KEY` | `deepseek…` |
| xAI | `XAI_API_KEY` | `grok…` |
| Groq | `GROQ_API_KEY` | `--provider groq` |
| Ollama (local) | none | `--provider ollama` |

```bash
export ANTHROPIC_API_KEY=...
spark --model claude-sonnet-5-5
```

The model comes from `--model`, then `SPARK_MODEL`, then `model` in the config file. In a session,
`/model` switches models and `/effort` (or `--thinking`) sets the reasoning effort: `auto`,
`off`, `low`, `medium`, `high`, `xhigh` or `max`. When a model does not support the effort you
ask for, Spark uses the next lower one.

### The config file

`~/.config/spark/config.toml` (or `$XDG_CONFIG_HOME/spark/config.toml`, or the path in
`$SPARK_CONFIG`) sets the defaults and adds your own providers, such as a company gateway or a
self-hosted server:

```toml
provider = "gateway"          # the default provider
model = "gpt-5.5"             # the default model
thinking = "high"             # the default reasoning effort

[providers.gateway]
adapter = "openai"                       # the API format, see below
base_url = "https://llm.example.com/v1"
api_key_env = "GATEWAY_API_KEY"          # the NAME of the environment variable with the key
models = ["gpt-5.5", "claude-sonnet-5-5", "gemini-3.8-flash"]   # shown in /model
```

`adapter` is one of `openai` (Chat Completions), `openai_resp` (the Responses API),
`anthropic`, `gemini`, `deepseek`, `groq`, `xai` or `ollama`. Select a provider with
`--provider gateway`, `SPARK_PROVIDER=gateway`, `provider = "gateway"`, or a model name with
the provider in front (`--model gateway/gpt-5.5`). `/provider` lists and switches them in a
session.

Other sections of the file: `[web_search]`, `[image]` (image generation), `[voice]` (dictation),
`[remote_control]` and `[mcp]`. `spark doctor` checks the file and tells you which keys are set.

## Your first session

```bash
cd your-project
spark                          # the full-screen session
spark "explain this repo"      # start with a prompt
spark -c                       # continue the last session in this folder
spark -r                       # pick a saved session to resume (or spark -r <name or id>)
```

Type what you want and press Enter. Spark plans, reads and edits files and runs commands, and
shows each step. In the prompt box:

| Key or text | What it does |
| --- | --- |
| `Enter` | send (while Spark works, the message waits in a queue; `↑` takes it back to edit) |
| `Shift+Enter` | new line (run `/terminal-setup` if your terminal needs it) |
| `Esc` | interrupt Spark |
| `Shift+Tab` | change the permission mode |
| `@path` | refer to a file (Tab completes paths); images, PDFs and audio are attached |
| `!command` | run a shell command yourself; its output goes to Spark with your next message |
| `#note` | save a note to `CLAUDE.md` |
| `Ctrl+V` | paste an image or a copied file |
| `Ctrl+R` | search your earlier prompts |
| `Ctrl+O` | the full transcript, with search |
| `←` (empty prompt) | the agent view, see [Background sessions](#background-sessions) |
| `?` | all keyboard shortcuts |
| `Ctrl+C` twice, `Ctrl+D` or `/quit` | exit |

Spark keeps the conversation of every session, so you can always continue it later with
`spark -c` or `spark -r`.

## Permission modes

Spark asks before it does things that can change your system. The permission mode decides how
much it asks:

| Mode | Behavior |
| --- | --- |
| `auto` (the default) | A safety check reviews each action. Spark runs actions that are low-risk and blocks risky actions and prompt injection. |
| `default` (manual) | Asks before edits and commands. |
| `acceptEdits` | Edits files without asking; still asks before commands. |
| `plan` | Only reads and plans. You approve the plan before Spark changes anything. |
| `dontAsk` | Denies what would need approval. |
| `bypassPermissions` | Never asks. Use only in a sandbox or container. |

Change the mode with `Shift+Tab`, `/mode`, `--permission-mode <mode>`, or set
`"permissions": {"defaultMode": "default"}` in your settings. Permanent rules go in
`settings.json` (`/permissions` edits them):

```json
{
  "permissions": {
    "allow": ["Bash(npm test:*)", "Bash(git diff:*)", "Edit"],
    "deny": ["Bash(rm -rf:*)", "Read(./.env)"]
  }
}
```

`--allowedTools` and `--disallowedTools` add rules for one run. `--profile readonly` (or `pure`)
removes the tools that change things altogether.

## Slash commands

Type `/` to see every command with a search. The ones you will use most:

| Command | What it does |
| --- | --- |
| `/help` | commands and keyboard shortcuts |
| `/model`, `/effort` | switch the model, set the reasoning effort |
| `/clear` | start a fresh session |
| `/resume` | continue a saved session |
| `/compact [focus]` | summarize the conversation to free context (Spark also does it automatically) |
| `/context`, `/usage` | what fills the context window; tokens and cost |
| `/rewind` | go back to an earlier point of the conversation (and undo file changes) |
| `/plan` | plan mode, or show the current plan |
| `/goal <condition>` | Spark keeps working until the condition is met |
| `/btw <question>` | ask a side question without interrupting Spark |
| `/diff` | a side panel with the changes |
| `/init` | write a `CLAUDE.md` for this project |
| `/memory` | open and edit `CLAUDE.md` files |
| `/review`, `/code-review` | review a pull request or your current changes |
| `/loop`, `/schedule` | run a prompt repeatedly or at set times |
| `/tasks` | background commands, agents and scheduled prompts |
| `/mcp`, `/plugin`, `/skills`, `/agents`, `/hooks` | manage MCP servers, plugins, skills, subagents and hooks |
| `/permissions` | permission rules and what auto mode blocked |
| `/config`, `/status` | settings; version, model, key and loaded files |
| `/theme`, `/vim`, `/voice`, `/statusline` | the look, vim keys, voice input, the status line |
| `/export`, `/copy` | save or copy the conversation or the last answer |
| `/rc` | control this session from your phone or browser |
| `/bg` | move this session to the background |

## Project instructions and Claude Code compatibility

Spark reads the same files as Claude Code, so a project set up for Claude Code works in Spark
without changes:

| What | Where |
| --- | --- |
| Instructions | `CLAUDE.md`, `.claude/CLAUDE.md` or `AGENTS.md` in the project (and its parent folders), `CLAUDE.local.md`, `~/.claude/CLAUDE.md`, `.claude/rules/` |
| Settings | `~/.claude/settings.json`, `.claude/settings.json`, `.claude/settings.local.json`; Spark-only settings can go in `~/.config/spark/settings.json` and `.spark/settings.json` |
| Skills | `.claude/skills/<name>/SKILL.md`, `~/.claude/skills/`, `.spark/skills/`, `~/.config/spark/skills/` |
| Slash commands | `.claude/commands/*.md`, `~/.claude/commands/` |
| Subagents | `.claude/agents/*.md`, `~/.claude/agents/` |
| Hooks | `"hooks"` in settings (all of Claude Code's events and hook types) |
| MCP servers | `.mcp.json`, `~/.claude.json`, `spark mcp add …` |
| Plugins | Claude Code plugins and marketplaces: `spark plugin` or `/plugin` |
| Environment variables | Claude Code's `CLAUDE_CODE_*` variables; each also works as `SPARK_CODE_*`, which wins when both are set |

Some examples:

```bash
# MCP servers (Claude Code's syntax)
spark mcp add -t http docs https://mcp.example.com/mcp
spark mcp add files -- npx -y @modelcontextprotocol/server-filesystem ~/Documents
spark mcp list

# Plugins
spark plugin marketplace add owner/repo
spark plugin install some-plugin@marketplace
spark plugin list
```

Spark also has Claude Code's built-in skills (`/code-review`, `/simplify`, `/security-review`,
`/init`, `/batch`, …), its built-in subagents (`Explore`, `Plan`, …), agent teams and
auto memory.

## Background sessions

Sessions can run in the background while you do something else (Claude Code's agent view):

```bash
spark --bg "fix the flaky parser test"   # start a background session
spark agents                             # every background session, grouped by what needs you
spark attach <id or name>                # open one in this terminal
spark logs <id or name>                  # its recent output
spark stop <id or name>                  # stop it
spark rm <id or name>                    # remove it from the list
```

In a session, press `←` on an empty prompt (or run `/bg`) to move it to the background; the
current turn keeps running there. The agent view shows each session's state (Needs input,
Working, Completed), lets you peek and reply, rename, pin and stop sessions, and starts new
ones. In a git repository, each new session can run in its own git worktree. `/fork` copies the
conversation into a new background session.

`spark -w [name]` runs a session in its own git worktree (`.claude/worktrees/<name>`), so
parallel sessions don't change the same files.

## Scripts and CI (print mode)

`-p` runs one prompt without the full-screen UI and prints the result, like `claude -p`:

```bash
spark -p "summarize the changes in the last commit"
spark -p < task.md                                      # the prompt from stdin (when there is no argument)
spark -p "list the TODOs" --output-format json          # the result and usage as JSON
spark -p "fix the lint errors" --permission-mode acceptEdits --max-turns 20
```

Useful options: `--output-format text|json|stream-json`, `--input-format stream-json`
(multi-turn input), `--json-schema` (structured output), `--max-turns`, `--max-budget-usd`,
`--allowedTools`, `--append-system-prompt`, `--mcp-config`, `--agents`, `--fallback-model`.
`--output-format stream-json` speaks the same protocol as Claude Code, so tools built for
`claude -p` and the Claude Agent SDK can drive Spark. `spark --help` lists every option.

## More features

- **Images, PDFs and audio**: paste with `Ctrl+V`, drag files in, or use `@file`.
- **Voice input**: `/voice`, then hold space to talk (or tap mode).
- **Remote control**: `/rc` shows a URL and QR code to continue the session from your phone or
  another computer's browser; `spark rc` serves the current folder the same way.
- **Side questions**: `/btw` asks something without interrupting the current work.
- **Scheduled prompts**: `/loop 10m check the deploy`, `/schedule every weekday at 9am …`.
- **Status line and themes**: `/statusline`, `/theme`, `/color`, `/vim`, `/focus`.
- **Spark's tools as an MCP server**: `spark mcp serve`.

## Updates

Spark updates itself: it checks for a new release when it starts and every 30 minutes,
installs it in the background, and shows `Restart to update` in the footer. To update now:

```bash
spark update
```

To turn automatic updates off, set `DISABLE_AUTOUPDATER=1`, or `"autoUpdates": false` in
`~/.claude/settings.json` (or `~/.config/spark/settings.json`). Only the latest release is
published, so `spark install latest` (or the install script) always gets the current version.

Every release's `manifest.json` is signed with Spark's release key (ed25519). Spark installs a
release only if the signature, the size and the sha256 checksum are correct and the new binary
runs.

## Files and folders

| Path | Contents |
| --- | --- |
| `~/.local/bin/spark` | a link to the current version |
| `~/.local/share/spark/versions/` | the installed versions |
| `~/.config/spark/config.toml` | providers, models and other defaults |
| `~/.config/spark/settings.json` | Spark-only settings (Claude Code's `~/.claude/settings.json` is read too) |
| `~/Library/Application Support/spark/sessions/` (macOS), `~/.local/share/spark/sessions/` (Linux) | saved conversations |
| `~/.config/spark/jobs/` | background sessions |
| `~/.config/spark/plugins/` | plugins installed with Spark |

## Uninstall

```bash
spark daemon stop                                 # stop background sessions, if any
rm -f ~/.local/bin/spark
rm -rf ~/.local/share/spark ~/.local/state/spark  # the installed versions (and, on Linux, saved conversations)
rm -rf ~/.config/spark                            # your config, settings and background sessions
rm -rf ~/Library/Application\ Support/spark       # macOS: saved conversations
```

Files Spark shares with Claude Code (`~/.claude/`, `.claude/` in your projects) are not Spark's
to delete.

## Troubleshooting

- **`spark: command not found`**: add `~/.local/bin` to your `PATH` (see [Install](#install)).
- **`API key environment variable '…' is not set`**: export the key for your provider in the
  shell where you start Spark, or check `api_key_env` in `config.toml`.
- **Check everything**: `spark doctor` in the shell, `/status` and `/doctor` in a session.
- **Linux: `GLIBC_2.xx not found`**: your system is older than glibc 2.35 (Ubuntu 22.04).
- **Startup is slow**: `SPARK_TRACE_STARTUP=1 spark` prints how long each step takes.
