---
title: remove
summary: "Remove agent, language, layer, or all managed files from a workspace."
group: maintain
order: 7
---

Remove agent-specific or language-specific files from the workspace. Use `--purge` to also
remove `AGENTS.md` (full cleanup).

## Usage

```bash
# Remove a specific agent's files
slopctl remove --agent <agent> [--force] [--yes] [--dry-run]

# Remove language disk files (e.g. .rustfmt.toml, .editorconfig)
slopctl remove --lang <lang> [--force] [--yes] [--dry-run]

# Remove all agent-specific files and skills (keeps AGENTS.md)
slopctl remove --all [--force] [--yes] [--dry-run]

# Remove everything including AGENTS.md (full purge)
slopctl remove --purge [--force] [--yes] [--dry-run]

# Remove every file a template system (e.g. a layer) provided
slopctl remove --source <id> [--force] [--yes] [--dry-run]
```

## Options

- `--agent <string>`: AI coding agent (e.g. `claude`, `copilot`, `codex`, `cursor`)
- `--lang <string>`: language to remove disk files and language-associated skills for (e.g.
  `rust`, `c++`, `shell`, `swift`). Its sections leave `AGENTS.md`; a section you edited
  stays unless `--force` is given
- `--source <id>`: remove every tracked file whose recorded template system is `<id>`;
  `AGENTS.md` and changelog-marker files are kept. Mutually exclusive with the other
  selectors
- `--all`: remove all agent-specific files and skills (keeps `AGENTS.md`). Mutually
  exclusive with `--agent`, `--lang`, and `--purge`
- `--purge`: remove all slopctl files including `AGENTS.md` (full cleanup). Mutually
  exclusive with `--agent`, `--lang`, and `--all`
- `--force`: also delete installed files you modified; combined with `--purge`, also deletes
  a customized `AGENTS.md` and changelog-marker files. It does not skip the confirmation;
  add `--yes` for that
- `--yes` / `-y`: answer the confirmation prompt with yes, for scripts
- `--dry-run`: preview what would be deleted without making changes

## Examples

```bash
# Remove Claude-specific files with confirmation
slopctl remove --agent claude

# Remove Rust language files (.rustfmt.toml, .editorconfig, etc.)
slopctl remove --lang rust

# Remove language files and agent files together
slopctl remove --lang rust --agent cursor

# Remove all agent-specific files (keeps AGENTS.md)
slopctl remove --all

# Remove all agents, also files you modified, without asking
slopctl remove --all --force --yes

# Remove the files a dropped template layer installed
slopctl remove --source my-private

# Remove everything including AGENTS.md (full purge)
slopctl remove --purge

# Force-purge even if AGENTS.md was customized
slopctl remove --purge --force

# Preview what would be deleted
slopctl remove --lang rust --dry-run
slopctl remove --purge --dry-run
```

## Behavior

- **Only slopctl's own, unedited files are deleted.** A file slopctl did not install (no
  tracker entry) is never deleted, not even with `--force`. A file slopctl installed that you
  modified is kept unless `--force` is given. Kept files are listed with the reason in the
  preview, the confirmation list, and the summary
- `--agent`: removes agent instruction, prompt, and skill files; candidates come from the
  catalog, tracked files solely owned by the agent, and files inside the agent's catalog
  directories (markers, skill dir, prompt dir)
- Removing an agent or language releases its ownership across **all** tracker entries, so
  shared files keep correct owners and `status`/re-init stay truthful. This also happens
  when its files were already deleted by hand
- `--lang`: resolves the language's complete file list (honoring `includes` chains),
  removes language-associated skill directories (files you added to a skill directory are
  kept and reported), and takes the language's sections out of `AGENTS.md`
- `--all`: removes all agent files and skills from all agents; **never touches `AGENTS.md`**
- `--purge`: removes everything `--all` removes **plus** `AGENTS.md`; a customized
  `AGENTS.md` is preserved unless `--force` is also given
- Changelog-marker files (e.g. `UPDATES.md`) are preserved by `remove` and `--purge`
  regardless of tracked modification status; `--purge --force` overrides
- slopctl reconciles skill copies against the agents that remain. Removing the last
  native-only agent moves the shared skills back to `.agents/skills/`
- Shows the list before deletion and asks for confirmation unless `--yes` is given
- Automatically cleans up empty parent directories
- Does **not** affect the global template cache
- Must specify one of `--agent`, `--lang`, `--source`, `--all`, or `--purge`
