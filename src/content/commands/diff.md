---
title: diff
summary: "Show the template changes waiting for review, as plain unified diffs."
group: maintain
order: 5
---

Show, as plain unified diffs from your workspace to the templates, the template changes
waiting for your review. Nothing is written and nothing is downloaded.

## Usage

```bash
slopctl diff [PATH]... [--name-only] [--all]
```

## Options

- `PATH`: workspace files to show (for example `AGENTS.md` or `.rustfmt.toml`); all of them
  when none is given
- `--name-only`: print only the files and `AGENTS.md` sections that differ
- `--all` / `-a`: show everything `slopctl update --force` would write, including your own
  edits whose template did not change

## What it shows

- Every file `slopctl update` would write, and files slopctl did not install that differ
  from their template
- Files and `AGENTS.md` sections you edited, but only while their template changed since
  slopctl wrote them or you last ran `slopctl resolve`. A section where you filled in
  placeholders stays out of the diff until the template changes it again
- For an `AGENTS.md` you edited, one diff per section slopctl would add, refresh or remove,
  or that you edited or deleted and the template changed. A section with no fence lines in
  the file, or without its section marker, is shown as all added, next to the copy you keep
- For `UPDATES.md` and other changelog-marker files, only the part above the marker; the log
  is never shown
- Symbolic links are left out, because slopctl never writes through them

The output has no colors, so it can go straight into a file or a prompt.

## Handing template changes to your coding agent

`update` keeps your edits and lists them as skipped. Instead of overwriting them with
`--force`, show your agent what changed upstream and let it merge what fits:

```bash
slopctl diff > template-changes.diff
# Then ask your agent: "Apply the template changes in template-changes.diff
# that fit this project, and keep our own rules."
slopctl resolve
```

## Examples

```bash
# Every pending template change
slopctl diff

# Only the files and sections that differ
slopctl diff --name-only

# Changes for AGENTS.md only
slopctl diff AGENTS.md

# Everything update --force would write, your own edits included
slopctl diff --all
```
