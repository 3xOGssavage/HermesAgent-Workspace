---
name: opencode
description: "Delegate coding to OpenCode CLI (features, PR review)."
version: 1.2.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Coding-Agent, OpenCode, Autonomous, Refactoring, Code-Review]
    related_skills: [claude-code, codex, hermes-agent]
---

# OpenCode CLI

Use [OpenCode](https://opencode.ai) as an autonomous coding worker orchestrated by Hermes terminal/process tools. OpenCode is a provider-agnostic, open-source AI coding agent with a TUI and CLI.

## When to Use

- User explicitly asks to use OpenCode
- You want an external coding agent to implement/refactor/review code
- You need long-running coding sessions with progress checks
- You want parallel task execution in isolated workdirs/worktrees

## Prerequisites

- OpenCode installed: `npm i -g opencode-ai@latest` or `brew install anomalyco/tap/opencode`
- Auth configured: `opencode auth login` or set provider env vars (OPENROUTER_API_KEY, etc.)
- Verify: `opencode auth list` should show at least one provider
- Git repository for code tasks (recommended)
- `pty=true` for interactive TUI sessions

## Binary Resolution (Important)

Shell environments may resolve different OpenCode binaries. On Windows, resolve Bash’s actual executable before invoking it even for `--version`: `C:/Windows/System32/bash.exe` launches WSL. When WSL is out of scope, skip the probe or use the already verified Git Bash binary by absolute path. If behavior differs between your terminal and Hermes, check:

```
terminal(command="which -a opencode")
terminal(command="opencode --version")
```

If needed, pin an explicit binary path:

```
terminal(command="$HOME/.opencode/bin/opencode run '...'", workdir="~/project", pty=true)
```

## One-Shot Tasks

Use `opencode run` for bounded, non-interactive tasks:

```
terminal(command="opencode run 'Add retry logic to API calls and update tests'", workdir="~/project")
```

Attach context files with `-f`:

```
terminal(command="opencode run 'Review this config for security issues' -f config.yaml -f .env.example", workdir="~/project")
```

Show model thinking with `--thinking`:

```
terminal(command="opencode run 'Debug why tests fail in CI' --thinking", workdir="~/project")
```

Force a specific model:

```
terminal(command="opencode run 'Refactor auth module' --model openrouter/anthropic/claude-sonnet-4", workdir="~/project")
```

## Interactive Sessions (Background)

For iterative work requiring multiple exchanges, start the TUI in background:

```
terminal(command="opencode", workdir="~/project", background=true, pty=true)
# Returns session_id

# Send a prompt
process(action="submit", session_id="<id>", data="Implement OAuth refresh flow and add tests")

# Monitor progress
process(action="poll", session_id="<id>")
process(action="log", session_id="<id>")

# Send follow-up input
process(action="submit", session_id="<id>", data="Now add error handling for token expiry")

# Exit cleanly — Ctrl+C
process(action="write", session_id="<id>", data="\x03")
# Or just kill the process
process(action="kill", session_id="<id>")
```

**Important:** Do NOT use `/exit` — it is not a valid OpenCode command and will open an agent selector dialog instead. Use Ctrl+C (`\x03`) or `process(action="kill")` to exit.

### TUI Keybindings

| Key | Action |
|-----|--------|
| `Enter` | Submit message (press twice if needed) |
| `Tab` | Switch between agents (build/plan) |
| `Ctrl+P` | Open command palette |
| `Ctrl+X L` | Switch session |
| `Ctrl+X M` | Switch model |
| `Ctrl+X N` | New session |
| `Ctrl+X E` | Open editor |
| `Ctrl+C` | Exit OpenCode |

### Resuming Sessions

After exiting, OpenCode prints a session ID. Resume with:

```
terminal(command="opencode -c", workdir="~/project", background=true, pty=true)  # Continue last session
terminal(command="opencode -s ses_abc123", workdir="~/project", background=true, pty=true)  # Specific session
```

## Common Flags

| Flag | Use |
|------|-----|
| `run 'prompt'` | One-shot execution and exit |
| `--continue` / `-c` | Continue the last OpenCode session |
| `--session <id>` / `-s` | Continue a specific session |
| `--agent <name>` | Choose OpenCode agent (build or plan) |
| `--model provider/model` | Force specific model |
| `--format json` | Machine-readable output/events |
| `--file <path>` / `-f` | Attach file(s) to the message |
| `--thinking` | Show model thinking blocks |
| `--variant <level>` | Reasoning effort (high, max, minimal) |
| `--title <name>` | Name the session |
| `--attach <url>` | Connect to a running opencode server |

## Procedure

1. Verify tool readiness:
   - `terminal(command="opencode --version")`
   - `terminal(command="opencode auth list")`
2. For bounded tasks, use `opencode run '...'` (no pty needed).
3. For iterative tasks, start `opencode` with `background=true, pty=true`.
4. Monitor long tasks with `process(action="poll"|"log")`.
5. If OpenCode asks for input, respond via `process(action="submit", ...)`.
6. Exit with `process(action="write", data="\x03")` or `process(action="kill")`.
7. Summarize file changes, test results, and next steps back to user.

## PR Review Workflow

OpenCode has a built-in PR command:

```
terminal(command="opencode pr 42", workdir="~/project", pty=true)
```

Or review in a temporary clone for isolation:

```
terminal(command="REVIEW=$(mktemp -d) && git clone https://github.com/user/repo.git $REVIEW && cd $REVIEW && opencode run 'Review this PR vs main. Report bugs, security risks, test gaps, and style issues.' -f $(git diff origin/main --name-only | head -20 | tr '\n' ' ')", pty=true)
```

## Parallel Work Pattern

Use separate workdirs/worktrees to avoid collisions:

```
terminal(command="opencode run 'Fix issue #101 and commit'", workdir="~/.hermes/cache/scratch/issue-101", background=true, pty=true)
terminal(command="opencode run 'Add parser regression tests and commit'", workdir="~/.hermes/cache/scratch/issue-102", background=true, pty=true)
process(action="list")
```

## Session & Cost Management

List past sessions:

```
terminal(command="opencode session list")
```

Sessions live in one global store (`~/.local/share/opencode/opencode.db`, tables `session`, `project`, `project_directory`) with `session.project_id` + `session.directory` columns — the TUI only shows the current project, so a missing session is usually filtered, not gone. Query the DB by title across all `project_id` values before concluding it is lost.

Check token usage and costs:

```
terminal(command="opencode stats")
terminal(command="opencode stats --days 7 --models anthropic/claude-sonnet-4")
```

## Agent Modes (plan, build, subagents)

Build is for changes; Plan is for exploration. A role name is not a safety guarantee: OpenCode V2 Plan can write plan files, and child agents use their own permissions. Check the installed version and its effective rules. For a true review-only setup, explicitly deny writes and unrestricted shell actions, restrict out-of-project access, and check those denials with harmless fixtures in an isolated workspace before relying on them. Tab switches roles in the TUI; `--agent` selects the role for run commands. For an approved build handoff, verify Build is visibly active in the intended chat before the brief is sent. If it was sent in Plan, switch modes in that same chat and reuse the approved brief; a plan acknowledgement is not a started build. See https://opencode.ai/docs/agents and https://opencode.ai/docs/permissions.

## Sibling Handoffs (Neocoder runs this same opencode setup)

Neocoder handles any coding project, not only its main portal project — never assume portal-only scope from its default workdir. When writing a task prompt for the sibling agent: state end-state plus required proof (exact diff, per-server test table, live listing), never step-by-step instructions — it plans its own house better than it follows yours. Name the stop conditions (needs a key, a login click, a restart) and where to halt instead of guessing. One verification round of its evidence closes the loop; a second opinion model adds nothing over live tests. When the owner keeps the harness projects separate or explicitly excludes Neocoder, do not launch it, assign work to it, or ask the owner to relay a handoff. Mark any pending handoff withdrawn. Continue in Neohelper's scope; if implementation is blocked without Neocoder, report that instead of routing around the owner's decision. If the owner later approves a one-time exception in a fresh chat, make a new scoped brief and keep the withdrawn one historical. A new chat prevents context mixing; it does not isolate filesystem or account access. Separate permission to prepare from permission to upload, run, or change either live setup. If relaying to an existing OpenCode terminal tab in VS Code, verify the exact chat and selected terminal immediately before text input and again before submitting; an approval prompt can return focus to the assistant’s own terminal. If background text delivery is refused, give the owner one paste-ready handoff rather than interrupting their foreground work unless they separately authorize foreground delivery. Tool approval can select the Hermes tab within the same VS Code window between capture and actual typing. After foreground typing, verify the exact OpenCode chat and the exact unsent text together before submitting. If any text landed in Hermes instead, never press Enter or queue it; stop the automatic handoff and report what is unsent. Do not claim delivery without observing the submitted message in the intended chat. On Windows, selecting the VS Code terminal tab may leave the OpenCode input unfocused. If approved foreground typing reports success but fresh capture shows an empty composer, target the exact terminal input and verify focus before one retry; a click can report partial delivery yet focus the input. Check the entire composed message in a fresh capture, since its rendering can lag. If the final submit approval is denied or times out, stop and report the message as staged, not sent; never retry or switch submission methods. A Windows VS Code terminal-list click can select the correct OpenCode chat while `Chrome_WidgetWin_1` still refuses background `text_input`; capture to confirm the input remained empty, and do not send Enter, start a duplicate session, or retry in the foreground without separate approval.

## Motion Graphics Video (free code-to-video)

Treat Claude-style motion graphics as code plus local render, not text-to-video models. Write Remotion for clean titles charts and captions, Manim for math and explainers, or p5.js single HTML for generative and audio-reactive loops, then render with ffmpeg to MP4. Always run a render, inspect frames, fix, re-render loop and start with a low-quality draft before final HD, because blind single-pass renders ship flat timing and broken layouts. This path needs only Node or Python plus ffmpeg and free models plus free TTS, so never require a paid API for it.

## Pitfalls

- Interactive `opencode` (TUI) sessions require `pty=true`. The `opencode run` command does NOT need pty.
- `/exit` is NOT a valid command — it opens an agent selector. Use Ctrl+C to exit the TUI.
- PATH mismatch can select the wrong OpenCode binary/model config. Pin the binary and check that version's `run --help`; V1 documents a separate `--variant`, while V2 documents `--model provider/model#variant`. See https://opencode.ai/v1/docs/cli and https://opencode.ai/docs/models.
- For upgrade benchmarks, isolate the server, config, sessions, and task tree before starting either arm; a V2 private server (`run --standalone` on supported builds) does not by itself isolate storage, and V1/V2 share config locations. Never run a candidate against production state. Use a fresh synthetic tree per run and pair old/new with the same model, prompt, and grader; test any model swap separately so you do not credit the setup for the model's improvement. See https://opencode.ai/docs/cli and https://opencode.ai/docs/migrate-v1.
- If OpenCode appears stuck, inspect logs before killing:
  - `process(action="log", session_id="<id>")`
- Avoid sharing one working directory across parallel OpenCode sessions.
- Enter may need to be pressed twice to submit in the TUI (once to finalize text, once to send).

## Verification

Smoke test:

```
terminal(command="opencode run 'Respond with exactly: OPENCODE_SMOKE_OK'")
```

Success criteria:
- Output includes `OPENCODE_SMOKE_OK`
- Command exits without provider/model errors
- For code tasks: expected files changed and tests pass

## Rules

1. Prefer `opencode run` for one-shot automation — it's simpler and doesn't need pty.
2. Use interactive background mode only when iteration is needed.
3. Always scope OpenCode sessions to a single repo/workdir.
4. For long tasks, provide progress updates from `process` logs.
5. Report concrete outcomes (files changed, tests, remaining risks).
6. Exit interactive sessions with Ctrl+C or kill, never `/exit`.
