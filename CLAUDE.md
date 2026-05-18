# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo Purpose

This is a documentation-only repository. It contains a step-by-step guide (`README.md`) for uninstalling [gentle-ai](https://github.com/Gentleman-Programming/gentle-ai) from a system, along with an interactive Claude Code skill (`~/.claude/skills/uninstall-gentle-ai/SKILL.md`) that walks users through the process.

There are no build steps, tests, or dependencies — the entire repo is Markdown.

## Key Content

- **`README.md`** — Complete uninstall guide covering: gentle-ai binary removal, `~/.gentle-ai` state directory, plugins in `~/.claude/settings.json`, SDD skills in `~/.claude/skills/`, `<!-- gentle-ai:* -->` blocks in `~/.claude/CLAUDE.md`, the `rtk-rewrite.sh` hook, and optional cleanup of OpenCode/GGA configs.

## Scope Rules

- gentle-ai only modifies global Claude config (`~/.claude/`), not per-project `.claude/` directories.
- The recommended post-uninstall plugin config retains: `engram`, `superpowers`, `context7`, `claude-md-management`, `code-review`, `frontend-design`, `skill-creator`.
- `typescript-lsp` is optional — only keep if the user works in pure TypeScript projects.
- The deny list in `settings.json` (blocking `rm -rf /`, `rm -rf ~`, `.env` reads) should always be kept regardless of which `defaultMode` is chosen.
