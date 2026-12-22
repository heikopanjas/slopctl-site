---
title: init
summary: "Initialize agent instructions and skills in a project."
group: setup
order: 3
---

Initialize instruction files and skills for AI coding agents in your project.

## Usage

```bash
# Specify at least one of --lang or --agent

# With language conventions
slopctl init --lang <language> [--agent <agent>] [--mission <text|@file>] [--force] [--dry-run]

# Agent only (preserves existing language, or language-independent if fresh)
slopctl init --agent <agent> [--mission <text|@file>] [--force] [--dry-run]
```

## Options

- `--lang <string>`: programming language or framework (e.g. `c++`, `rust`, `shell`,
  `swift`, `c`). Optional; omit for language-independent setup
- `--agent <string>`: AI coding agent (e.g. `claude`, `copilot`, `codex`, `cursor`).
  Optional; when specified alone, preserves the existing language when switching agents
- `--mission <string>`: custom mission statement to override the template default. Use
  `@filename` to read from a file (e.g. `--mission @mission.md`). The mission is stored as
  `mission` in `.slopctl/config.yml`, so later `init` and `update` runs keep it; change it
  with another `--mission` or `slopctl config --set mission <text>`
- `--force`: replace files you modified, files slopctl did not install, and a customized
  `AGENTS.md`; also bypasses the already-initialized guard for reinstalls
- `--dry-run`: preview changes without applying them

## Examples

```bash
# Initialize a Rust project (works with all agents)
slopctl init --lang rust

# Initialize a C++ project
slopctl init --lang c++

# Agent only (AGENTS.md + agent prompts, no language files)
slopctl init --agent cursor

# Switch from Cursor to Claude (keeps existing language, e.g. Rust)
slopctl init --agent claude

# Custom mission statement (inline)
slopctl init --lang rust --mission "A CLI tool for managing AI agent instructions"

# Mission statement from a file (multi-line support)
slopctl init --lang rust --mission @mission.md

# Force overwrite existing local files
slopctl init --lang swift --force

# Preview what would be created/modified
slopctl init --lang rust --dry-run
```

## Behavior

- Uses global templates to set up agent instructions in the workspace
- If global templates don't exist, downloads them from the configured source or the default
  starter catalog
- **Must specify at least one** of `--lang` or `--agent`
- **With `--agent` only** (no `--lang`): creates `AGENTS.md` with mission, principles and
  integration sections (no language files); preserves the existing language if one is
  installed; installs agent-associated skills; creates agent-declared directories (e.g.
  `.cursor/plans`) and the agent's marker directory
- **With `--lang`**: creates a single `AGENTS.md` plus language config files; installs
  language-associated skills (own + inherited through `includes`); optional `--agent` adds
  agent prompts and agent skills
- **Already-initialized guard**: when every requested `--lang`/`--agent` is already installed
  (per the file tracker), `init` errors with guidance pointing to `slopctl update`,
  `slopctl diff`, or `--force`; adding anything new proceeds normally
- `AGENTS.md` is assembled from everything installed: the sections of every installed
  language and agent plus the ones this run adds, and the stored mission
- Each section slopctl writes into `AGENTS.md` sits between `<!-- {fragment <name>} -->` and
  `<!-- {/fragment} -->`. You can move a section with its two lines or delete it whole; keep
  the two lines when you edit the text inside, so slopctl can tell your text from its own.
  Markdown viewers do not show them
- While `AGENTS.md` is the unedited version slopctl wrote, `init` regenerates it. Once you
  edited it, `init` adds only the sections of the new language or agent and keeps your text.
  An `AGENTS.md` slopctl did not write is kept (`--force` overwrites it)
- Tracked files with local modifications are kept, and a language or agent that also
  installs them is recorded as an owner; `slopctl diff` shows the template changes,
  `--force` overwrites
- **Files slopctl did not install** belong to you. A file at a template target that is
  byte-identical to the template is recorded as installed. One that differs stops `init`.
  `slopctl diff` shows how it differs. Move it aside, or replace it with `--force`. slopctl never records your existing files on its own, so no command overwrites
  or deletes them without `--force`
- `--force` never overwrites changelog-marker files or symbolic links
- A dry run never downloads. Without a template cache, or with a template layer that is not
  fetched yet, it stops with a hint to run `slopctl templates --update` first
- Files are placed according to `templates.yml`; `$workspace` resolves to the workspace and
  nothing is written outside it
