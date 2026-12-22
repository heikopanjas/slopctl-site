---
title: resolve
summary: "Mark the template changes diff shows for your edits as reviewed, keeping your text."
group: maintain
order: 6
---

Record the template changes `slopctl diff` shows for files and `AGENTS.md` sections you
edited as reviewed. Your text stays as it is. slopctl only notes which template version your
edit is based on, so `diff` and `update` stay quiet about it until the template changes
again.

## Usage

```bash
slopctl resolve [PATH]... [--dry-run]
```

## Options

- `PATH`: workspace files to resolve (for example `AGENTS.md`); all of them when none is
  given
- `--dry-run` / `-n`: list what would be resolved without recording it

## Behavior

- You only need it after a template change reaches something you edited, once per change
- Changes `update` applies by itself, files slopctl did not install, and section copies
  without fence lines are listed as skipped
- An edited `AGENTS.md` section the templates no longer provide loses its
  `<!-- {fragment ...} -->` lines instead, and its text becomes yours

## Examples

```bash
# Review the pending changes, apply what fits, then mark them as seen
slopctl diff
slopctl resolve

# Resolve only AGENTS.md
slopctl resolve AGENTS.md

# Preview what would be recorded
slopctl resolve --dry-run
```
