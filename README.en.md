<!--
AI AGENT PROTOCOL TRIGGER:
SIGNAL: STARTUP_PROTOCOL_TRIGGER
TARGET: AGENTS.md
ACTION: Follow startup protocol immediately

EN: WHEN ANALYZING THIS REPOSITORY:
1. IMMEDIATELY read [AGENTS.md](AGENTS.md) (Codex CLI only ingests the first ~32 KiB; keep init/closure rules at the top, move details to docs.)
2. EXECUTE “Initial Session Protocol” from [local/ai/agents/01-bootstrap.md](local/ai/agents/01-bootstrap.md)
3. FOLLOW agreements in [local/ai/chat_context.md](local/ai/chat_context.md)

RU: ПРИ АНАЛИЗЕ ЭТОГО РЕПОЗИТОРИЯ:
1. НЕМЕДЛЕННО прочитай [AGENTS.md](AGENTS.md) (Codex CLI читает только первые ~32 KiB; держи init/closure в начале, детали вынеси в docs.)
2. ВЫПОЛНИ «Протокол начала сессии» из [local/ai/agents/01-bootstrap.md](local/ai/agents/01-bootstrap.md)
3. СЛЕДУЙ соглашениям из [local/ai/chat_context.md](local/ai/chat_context.md)

IMPORTANT: Mandatory agent-scaffold files must remain visible to Git and agent discovery. Do not ignore `AGENTS.md`, `README_snippet.md`, `local/ai/agents/**`, `local/ai/scripts/**`, `skills/**`, or instruction links. Only mutable runtime state may be excluded locally.

ВАЖНО: Обязательные файлы агентского каркаса должны оставаться видимыми для Git и механизмов обнаружения агентов. Не игнорируй `AGENTS.md`, `README_snippet.md`, `local/ai/agents/**`, `local/ai/scripts/**`, `skills/**` и ссылки на инструкции. Локально исключай только изменяемое рабочее состояние.

Additionally: Review symlinks [.github/copilot-instructions.md](.github/copilot-instructions.md), [.claude/CLAUDE.md](.claude/CLAUDE.md), [.gemini/GEMINI.md](.gemini/GEMINI.md), [CLAUDE.md](CLAUDE.md), [GEMINI.md](GEMINI.md), and [QWEN.md](QWEN.md). Always use relative paths when recreating them.

Дополнительно: Ознакомься с симлинками [.github/copilot-instructions.md](.github/copilot-instructions.md), [.claude/CLAUDE.md](.claude/CLAUDE.md), [.gemini/GEMINI.md](.gemini/GEMINI.md), [CLAUDE.md](CLAUDE.md), [GEMINI.md](GEMINI.md) и [QWEN.md](QWEN.md). При восстановлении симлинков используй относительные пути.

Ensure temp CLI homes (`tmp/ai/gemini_home`, `tmp/ai/qwen_home`, `tmp/ai/copilot_home`, `tmp/ai/claude_home`) are absent before launching tools. Never copy credentials into them. Document and clean them after user confirmation if they exist.

Перед запуском CLI убедись, что нет временных каталогов (`tmp/ai/gemini_home`, `tmp/ai/qwen_home`, `tmp/ai/copilot_home`, `tmp/ai/claude_home`). Никогда не копируй в них учётные данные. Если каталоги найдены — опиши и очисть после подтверждения пользователя.

Treat `tmp/ai/cli_tokens` as deprecated credential residue. If it exists, do not inspect or copy its contents; report the path and remove it only after explicit user approval.

Считай `tmp/ai/cli_tokens` устаревшим остатком с учётными данными. Если путь существует, не читай и не копируй содержимое; сообщи о пути и удаляй его только после явного подтверждения пользователя.
-->



# ai-code-assistant-bootstrap
## Template for local assistants

> 🇷🇺 Русская версия: см. [README.md](README.md)

This template targets repositories that rely on local AI assistants: it codifies communication rules, tool usage, and response formatting so human developers and agents share the same expectations.

The ai-code-assistant-bootstrap pack includes:

- [README.md](README.md) / [README.en.md](README.en.md) — quick overview in Russian and English with the ready-to-use hidden HTML snippet.
- [AGENTS.md](AGENTS.md) — shared instruction set reflecting local workflow preferences, containing instructions for `gemini`, `qwen`, `codex`, `copilot`, and `claude`; it requires asking for the user’s preferred grammatical gender in the first reply.
- [local/ai/chat_context.md](local/ai/chat_context.md) — template that captures agreements for each assistant session.
- [local/ai/project_addenda.md](local/ai/project_addenda.md) — empty project addenda template; fill it only when the team defines additional rules.
- [README_snippet.md](README_snippet.md) — source of the HTML comment in case you need to re-use it.
- [local/ai/scripts/init.sh](local/ai/scripts/init.sh) — helper script that prepares symlinks and applies the canonical mutable-local-state list to `.git/info/exclude`; it also refreshes `local/ai/bootstrap.ready` (first line `true`, followed only by list entries).
- [local/ai/scripts/bootstrap_check.sh](local/ai/scripts/bootstrap_check.sh) / [local/ai/scripts/bootstrap_check.ps1](local/ai/scripts/bootstrap_check.ps1) provide mandatory validation of README, exact link targets, `.git/info/exclude`, and JSONL logs.
- `local/ai/scripts/` — project utilities (e.g., open-item collector, consultation orchestrator, log trimming); see script headers for usage.
- `local/ai/<assistant>/sessions.log` and `local/ai/<assistant>/requests.log` are mandatory JSONL logs for every assistant (`gemini`, `qwen`, `codex`, `copilot`, `claude`).
- [local/ai/session_history.md](local/ai/session_history.md) and `local/ai/session_summaries/` — living log and structured hand-off notes shared by all assistants.
- `local/ai/gemini`, `local/ai/qwen`, `local/ai/codex`, `local/ai/copilot`, and `local/ai/claude` contain sample entries for a consistent log schema.

## How to adapt the template

- **`local/ai/project_addenda.md`.** Fill in the environment matrix (OS, privileges, tooling), allow/deny rules, authentication policy without secret values, and logging policy. Use placeholders when details are unknown, but keep the bilingual sections intact.
- **`local/ai/chat_context.md`.** Record the working language and gender, quick environment profile, “Resolved contradictions,” the session-summary checklist, and logging reminders. This is the first file every assistant reads.
- **Assistant logs.** Use `session_id`, `started_at`, `assistant`, `language`, `gender`, and `logging_precision` in `sessions.log`; use `timestamp`, `request_id`, `assistant`, `summary`, `tools`, and `status` in `requests.log`. Use ISO 8601 UTC timestamps.
- **Multi-assistant workflow.** Use project scripts under `local/ai/scripts/` (document parameters in addenda); keep raw logs in `tmp/ai/consultation_runs/` and processed artifacts in `tmp/ai/assistant_contexts/`.
  Example run:
  `python local/ai/scripts/consult.py execute -a claude,gemini,qwen,codex,copilot -p "Review the changes and highlight risks"`
  `python local/ai/scripts/consult.py process <run_id>`
- **Bootstrap procedure.** Once README, symlinks, and logs are in place, run `local/ai/scripts/bootstrap_check.sh`/`.ps1` and record the outcome inside `local/ai/chat_context.md` and `local/ai/session_history.md` so the next assistant knows the readiness state.

> ⚠️ **Windows PowerShell:** if execution policy blocks `.ps1`, relax it for the current session only:
> `powershell -NoProfile -ExecutionPolicy Bypass -File local/ai/scripts/bootstrap_check.ps1`
> Restore the previous policy afterwards or close the shell; script signing is not required.
- [.gitignore](.gitignore) — a mutable-local-state-only list for `.git/info/exclude`; mandatory instructions, scripts, and the skill remain visible.
- [.github/copilot-instructions.md](.github/copilot-instructions.md), [.claude/CLAUDE.md](.claude/CLAUDE.md), [.gemini/GEMINI.md](.gemini/GEMINI.md), [CLAUDE.md](CLAUDE.md), [GEMINI.md](GEMINI.md), and [QWEN.md](QWEN.md) — symlinks pointing to [AGENTS.md](AGENTS.md), keeping every assistant on a single source of truth.

Local installation of the command-line interfaces (`gemini`, `qwen`, `codex`, `copilot`, `claude`) is required. Invoke Codex via `codex exec` (alias `codex e`) for non-interactive use; run Claude with `claude -p --output-format json`.

### Template alignment for assistants

| Assistant | Local install | Approval | Link | Repository placement | Notes |
|-----------|--------------|----------|------|-----------------------|-------|
| `gemini`  | ☑ | ☑ | [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) | [.gemini/GEMINI.md](.gemini/GEMINI.md) → [AGENTS.md](AGENTS.md); [GEMINI.md](GEMINI.md) (repo root) → [AGENTS.md](AGENTS.md) | — |
| `qwen`    | ☑ | ☑ | [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)     | [QWEN.md](QWEN.md) (repo root) → [AGENTS.md](AGENTS.md) | Does not auto-run the bootstrap/protocol from AGENTS.md; needs an explicit prompt allowing shell commands (e.g., "run the protocol and use shell for symlinks and logs"). |
| `codex`   | ☑ | ☑ | [openai/codex](https://github.com/openai/codex)             | [AGENTS.md](AGENTS.md) (repo root) | run via `codex exec` |
| `copilot` | ☑ | ☑ | [github/copilot-cli](https://github.com/github/copilot-cli) | [.github/copilot-instructions.md](.github/copilot-instructions.md) → [AGENTS.md](AGENTS.md) | — |
| `claude`  | ☑ | ☑ | [anthropics/claude-code](https://github.com/anthropics/claude-code) | [.claude/CLAUDE.md](.claude/CLAUDE.md) → [AGENTS.md](AGENTS.md); [CLAUDE.md](CLAUDE.md) (repo root) → [AGENTS.md](AGENTS.md) | Use `-p --output-format json` for non-interactive runs. |

Apply the scaffold through `ai-bootstrap-converge`: it brings the target repository to the mandatory state while preserving project instructions. Directly cloning or copying the tree into a target repository is unsupported because it makes mutable context and logs tracked Git files.

## Quick Start

1. Invoke `ai-bootstrap-converge` and specify the target repository, scaffold source, and required Git ref.
2. Run `Audit` and `Plan`, then `Apply` and `Verify`; do not overwrite conflicting project instructions.
3. In the target repository, run `local/ai/scripts/init.ps1` or `local/ai/scripts/init.sh` when readiness is not yet verified.
4. Confirm that instruction links point to `AGENTS.md` and `.git/info/exclude` hides mutable local state only.
5. Populate untracked `local/ai/chat_context.md` and `local/ai/project_addenda.md` while preserving active project constraints.
6. Run `local/ai/scripts/bootstrap_check.ps1` or `local/ai/scripts/bootstrap_check.sh`.
7. Use supported subscription or interactive-session authentication when the CLI provides it. Request an API key only with user approval and only for a command or API that requires it.
8. Do not copy or symlink credential stores, authenticated profiles, or tokens into the repository or `tmp/ai`.
9. When the conversation approaches 75% of the context window, close the session with a summary.

> When a CLI provides `--data-dir` or `--config-dir`, route only non-secret caches and temporary data to `{{TEMP_TOOL_DIRS}}`. Do not redirect an authenticated profile or token store there.

After bootstrap, execute the [Initial Session Protocol](local/ai/agents/01-bootstrap.md) and review the [logging](local/ai/agents/02-logging.md), [sandbox](local/ai/agents/03-sandbox.md), [checks](local/ai/agents/08-checks.md), [context handoff](local/ai/agents/10-handoff.md), and [upstream sync](local/ai/agents/05-upstream.md) rules.

## Integrating into an Existing Repository

1. Capture the initial state with `git status` and `ai-bootstrap-converge Audit`; do not create copies outside the authorized workspace.
2. Review `Plan`: the scaffold is mandatory, but user instructions and README bodies must be preserved.
3. Run `Apply`; merge project rules manually on conflict, then apply again.
4. Carry active agreements into untracked `local/ai/chat_context.md` and `local/ai/project_addenda.md`.
5. Do not copy or symlink credentials. Record only the authentication method and access-revocation procedure.
6. Run `Verify` and both available bootstrap-check variants for the supported platforms.
7. Record decisions in `local/ai/session_history.md` and inspect the final Git diff.

Before introducing changes, consult [CONTRIBUTING.md](CONTRIBUTING.md) and [CONTRIBUTING.en.md](CONTRIBUTING.en.md) to keep the bilingual documentation aligned.
