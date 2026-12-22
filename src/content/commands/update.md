---
title: update
summary: "Refresh installed templates from the local global template cache."
group: maintain
order: 4
---

Refresh installed templates from the **local global template cache**. Without selectors,
`slopctl update` refreshes the whole workspace: every installed language and agent is
resolved, missing or deleted tracked files are restored, missing agent directories are
created, unmodified files are brought up to the cached template state, and locally modified
or untracked files are skipped with a report (use `--force` to overwrite them). With
`--file`/`--skill` selectors it refreshes only the selected targets.

Run `slopctl templates --update` first to refresh the global catalog. `update` never fetches
from GitHub or other remote sources. It copies only the selected targets from that cache
into the workspace.

Files and skills are routed to the same workspace locations as `init`. The scope defaults to
the installed languages and agents (from the file tracker); `--lang`/`--agent` narrow it and
must name an installed language or agent. Explicitly selected targets are overwritten
directly, but a customized or untracked selected target is an error unless `--force` is
given; in full-workspace mode such files are skipped with a report instead.

## AGENTS.md and UPDATES.md

`update` keeps a customized `AGENTS.md` current section by section, without touching your
text. Each section slopctl writes sits between `<!-- {fragment <name>} -->` and
`<!-- {/fragment} -->` lines:

- New sections are added after the last section of their kind (mission, principles,
  languages, integration)
- Sections you did not edit are refreshed
- Sections the catalog dropped are removed
- A section you edited or deleted is kept and listed, but only while its template changed;
  `slopctl diff` shows the change, `slopctl resolve` marks it as reviewed, and `--force`
  replaces or restores it

An unedited, missing or deleted `AGENTS.md` is regenerated. One slopctl did not install is
left alone; only `init --force` replaces it. An `AGENTS.md` from before the fence lines is
registered on the first `update`. Sections that still match their template word for word get
fenced, and a section whose heading you extended (`## Commit Protocol (CRITICAL)`) is kept
instead of added a second time.

In changelog-marker files such as `UPDATES.md`, `update` refreshes only the part above the
marker while it is unedited (`--force` replaces an edited one) and never writes the log below
it, under any flag.

```text
$ slopctl update
  ● AGENTS.md: section 'github-workflow-summary.md' added
  ○ AGENTS.md: section 'rust-skills-hint.md' (skipped - you edited it; 'slopctl diff' shows the template, --force replaces or removes it)
```

## Usage

```bash
slopctl templates --update                            # Refresh global cache first
slopctl update                                      # Refresh the whole workspace
slopctl update --dry-run                            # Preview the full refresh
slopctl update --force                              # Also overwrite customized files
slopctl update --skill rust-coding-conventions      # Refresh a single skill
slopctl update --file .rustfmt.toml                 # Refresh a single file
slopctl update --skill git-workflow --file .editorconfig   # Refresh several at once
slopctl update --file .editorconfig --lang rust     # Narrow the language scope
slopctl update --skill init-session --agent cursor  # Narrow the agent scope
slopctl update --file .rustfmt.toml --force         # Overwrite a customized file
slopctl update --skill git-workflow --dry-run       # Preview without writing
```

## Options

- `--file <path>`: workspace file path to refresh (repeatable)
- `--skill` / `-s <name>`: skill name to refresh (repeatable)
- `--lang` / `-l`: language scope (defaults to the installed languages); the language must
  already be installed, `slopctl init --lang <lang>` adds one
- `--agent` / `-a`: AI coding agent scope (defaults to the installed agents); the agent must
  already be installed
- `--force` / `-f`: overwrite locally customized or untracked files
- `--dry-run` / `-n`: preview changes without applying them

## Behavior

- An agent is installed when it owns at least one tracker entry, and only `init` installs
  one. A marker directory such as `.claude/`, created when you run the agent app, never
  counts. `update` creates no files and places no skills for such an agent, and `status`
  lists it as "Detected, not installed". Run `slopctl init --agent <name>` to install it
- When a skill is refreshed, slopctl-managed files removed upstream are also deleted from
  the workspace and pruned from the tracker. Files you added to the skill directory are
  preserved. A narrowed run prunes only inside the skill directories it refreshes, so
  `--agent`/`--lang` never delete another agent's copy of a skill with the same name
- A `--file` path inside a skill directory is rejected with a hint to use `--skill <name>`,
  so skills refresh as whole units and upstream-removed files get pruned
- `update --file AGENTS.md` is refused, because a bare `update` syncs its sections.
  `--file UPDATES.md` refreshes only the part above the marker
- Files the retired `merge` command wrote count as customized. `update` keeps them, and
  `--force` replaces them with the plain template
- `update` reports when the template system that provides a file changes, for example after
  adding, removing or reordering a template layer

This differs from `templates --update`, which downloads the *global* catalog, and from
`init`, which installs something *new*: a language or an agent.
