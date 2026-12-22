---
title: doctor
summary: "Check the workspace for stale or broken managed files."
group: inspect
order: 8
---

Check the workspace for stale or broken managed files and optionally fix them.

## Usage

```bash
slopctl doctor [--fix] [--dry-run] [--verbose]
```

## Options

- `--fix`: automatically repair detected issues where safe to do so
- `--dry-run`: preview what `--fix` would do without applying changes (requires `--fix`)
- `--verbose`: print every checked file and its result during the scan

## Issue categories

| Kind | Condition | Symbol |
| --- | --- | --- |
| **Missing** | File is tracked but no longer exists on disk | `✗` |
| **Unmerged** | `AGENTS.md` exists but still contains the template marker | `✗` |
| **Owners** | The catalog provides the file for an installed language or agent that its tracker entry does not record, so `remove --lang`/`--agent` would skip it | `✗` |
| **Modified** | File exists but changed since installation (informational; `AGENTS.md` and changelog-marker files are excluded since customization is expected) | `!` |
| **Orphaned** | File is tracked and present, but the current catalog no longer provides it for the installed languages and agents (e.g. a skill dropped upstream) | `!` |
| **Unowned** | An orphaned file that no language or agent owns, so no `remove` reaches it | `!` |
| **Outside** | Tracked outside the workspace by an older slopctl; it is refreshed but never deleted | `!` |
| **Untracked** | A file slopctl did not install sits where the catalog would install one | `!` |
| **Fence** | A section fence in `AGENTS.md` is broken: a `<!-- {fragment ...} -->` line without its `<!-- {/fragment} -->`, or the other way round, or a section name used twice | `!` |

Doctor also warns about a backed-up tracker (`.slopctl/tracker.yml.bak`), a template layer
that is not fetched or was fetched from another source, an installed language or agent the
catalog no longer has, an agent whose marker directory exists but that is not installed, and
an `AGENTS.md` slopctl did not install or has no tracker entry for, which `update` leaves
alone.

**What `--fix` repairs:**

- **Missing**: restores the file from the local template cache. When the catalog no longer
  provides it, the tracker entry is pruned instead; a missing `AGENTS.md` is left for
  `slopctl update`, which recreates it
- **Owners**: adds the missing languages and agents to the tracker entry; the file itself is
  not touched
- **Unmerged**: strips the template marker in place and records the new checksum. Run
  `slopctl update` afterward to assemble `AGENTS.md` from the installed templates
- **Modified**: no automatic fix. `slopctl diff` shows the template changes,
  `slopctl update --force` overwrites if intended
- **Orphaned**: no automatic fix; `update` deliberately leaves such files alone. Remove them
  with `slopctl remove --lang`/`--agent`/`--source`, or delete them by hand
- **Unowned**, **Outside**, **Untracked**, **Fence**: no automatic fix; repair broken fence
  lines by hand

## Examples

```bash
# Check workspace for issues
slopctl doctor

# Show every file checked alongside its result
slopctl doctor --verbose

# Automatically fix what can be fixed
slopctl doctor --fix

# Preview fixes without applying them
slopctl doctor --fix --dry-run
```

## Example output (with `--verbose` and issues present)

```text
Checking workspace files:

  ✓ OK:       .cursor/commands/init-session.md
  ✓ OK:       .agents/skills/git-workflow/SKILL.md
  ✗ Missing:  .editorconfig
  ✗ Unmerged: AGENTS.md
  ! Modified: .rustfmt.toml

Issues found:

  ✗ Missing:  .editorconfig (tracked but deleted)
  ✗ Unmerged: AGENTS.md (template marker still present)
  ! Modified: .rustfmt.toml (changed since install)

  ✗ 1 missing file
  ✗ 1 file with unmerged template marker
  ! 1 modified file (no automatic fix available)

→ Run 'slopctl doctor --fix' to automatically fix issues
```

The `--smart` flag, which asked an LLM to review `AGENTS.md`, was retired in v27.0.0. Ask
your coding agent for that review instead.
