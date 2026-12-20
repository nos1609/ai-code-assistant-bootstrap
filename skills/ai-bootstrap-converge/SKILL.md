---
name: ai-bootstrap-converge
description: Use when installing, updating, auditing, planning, applying or verifying ai-code-assistant-bootstrap in a target repository. Preserve project rules and local state.
---

# AI Bootstrap Converge

The scaffold is mandatory. Do not ask whether to install it. Never copy a template tree over the target.

## Workflow

1. Set `$target` to the repository. Set `$template` only for an explicit directory or Git URL. Use absolute local paths.
2. Read [file policy](references/file-policy.md) before classifying files. Use the [workflow](references/workflow.md) section for the requested mode.
3. Use `Audit` to inspect drift and `Plan` to preview changes. Both are read-only.
4. For installation or update, run `Audit`, review `Plan`, then run `Apply`. Follow every `Apply` with `Verify`, even after partial changes.
5. Report scaffold changes, preserved project content and unresolved paths separately.

## Run the loaded skill

Set `$skillFile` (pwsh) or `$skill_file` (POSIX) to the absolute path of the **loaded** `SKILL.md`.
Run only the adjacent bundled script. Stop if unavailable. Never search the working directory, target or template for another copy.
Replace `Audit` with the selected mode. Override Git refs with `-SourceRef` or `--source-ref` only on request.

Source priority: `$template`, then `AI_BOOTSTRAP_TEMPLATE`. Otherwise fetch the installed commit from GitHub.
Use the loaded plugin's verified Git origin and HEAD, or its Claude, Qwen Code or Antigravity installation record
(Python 3 on POSIX without Git metadata).
Report the URL and SHA. Keep them fixed through Verify. If resolution fails, ask for a source and ref.
Never substitute the cache or `main`.

```powershell
if (!$target) { throw 'Set target' }
if (!$skillFile -or ![IO.Path]::IsPathFullyQualified($skillFile)) { throw 'Expected absolute SKILL.md path' }
if ([IO.Path]::GetFileName($skillFile) -cne 'SKILL.md' -or ![IO.File]::Exists($skillFile)) { throw 'Missing SKILL.md' }
$skill = Split-Path -LiteralPath $skillFile
$sourceArgs = if (Get-Variable template -ValueOnly -ErrorAction SilentlyContinue) { '-Template', $template }
& pwsh -NoProfile -File "$skill/scripts/converge.ps1" -Mode Audit -Target $target @sourceArgs
if ($LASTEXITCODE) { throw "Converge exited with $LASTEXITCODE" }
```

```sh
case ${skill_file-} in
  /*/SKILL.md) skill=${skill_file%/*} ;;
  *) echo 'Expected absolute SKILL.md path' >&2; exit 1 ;;
esac
[ -f "$skill_file" ] || { echo 'Missing SKILL.md' >&2; exit 1; }
sh "$skill/scripts/converge.sh" --mode audit --target "${target:?Set target}" ${template:+--template "$template"}
```

## Safeguards

- Apply only safe operations. Preserve project rules, README bodies, overrides, context and logs. Ask before merging or overwriting project content.
- Reject unsafe paths, unknown hardlinks and ambiguous markers. Preserve declared instruction hardlinks. Report link conflicts; never substitute copies.
- Replace all of `AGENTS.md` only on explicit request with `-ForceManagedExact` or `--force-managed-exact`.
- Patch the resolved Git `info/exclude` only at the target worktree root. Never change the target `.gitignore` or parent Git metadata.
- Report tracked local state and the presence of `tmp/ai/cli_tokens` without inspecting credentials. Require explicit approval for index removal or credential cleanup.

## Validation

After editing this skill, run these checks from the template root. Set `$skillCreator` to the installed `skill-creator` directory.
Use Python with PyYAML already installed, or run the validator with `uv run --with pyyaml python`.

```powershell
Invoke-Pester skills\ai-bootstrap-converge\tests
shellcheck skills/ai-bootstrap-converge/scripts/converge.sh
python "$skillCreator/scripts/quick_validate.py" skills/ai-bootstrap-converge
plugin-eval analyze skills\ai-bootstrap-converge --format markdown
```

Use OpenAI's Codex docs when changing behavior tied to AGENTS.md discovery, `.agents/skills`, or `.codex/config.toml`; current relevant references are `https://developers.openai.com/codex/skills`, `https://developers.openai.com/codex/guides/agents-md`, and `https://developers.openai.com/codex/config-reference#configtoml`.
