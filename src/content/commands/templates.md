---
title: templates
summary: "Manage the global template catalog."
group: setup
order: 1
---

Download, update, verify, or browse the global template catalog.

## Usage

```bash
slopctl templates --update [--from <PATH or URL>] [--dry-run]
slopctl templates --verify [--from <PATH or URL>] [--strict]
slopctl templates --list
slopctl templates --update --verify --list
```

## Options

- `--update` / `-u`: download or update global templates from source; also refreshes
  `agent-defaults.yml` and fetches every configured template layer
- `--verify` / `-V`: validate the local template catalog (YAML structure, local file
  integrity, layers, agent catalogs, source freshness). Returns a non-zero exit code if any
  issue is found (useful for CI)
- `--strict`: with `--verify`, fail when the source cannot be reached instead of warning
- `--list` / `-l`: show available agents, languages, and skills, the template systems they
  come from, and which baseline items a layer overrides
- `--from` / `-f`: path or URL used by `--update` (download source) and `--verify`
  (freshness check). Without it, `--verify` compares with the source the cache was fetched
  from and notes when that is not the configured one
- `--dry-run` / `-n`: preview what would be downloaded (requires `--update`)

At least one of `--update`, `--verify`, or `--list` is required. All three can be combined;
execution order is `--update` → `--verify` → `--list`.

## Examples

```bash
# Update global templates from the default starter catalog
slopctl templates --update

# Update from a custom URL
slopctl templates --update --from https://github.com/user/repo/tree/branch/templates

# Update from a local path
slopctl templates --update --from /path/to/templates

# Preview what would be downloaded
slopctl templates --update --dry-run

# Validate local catalog (YAML structure, file integrity, source freshness)
slopctl templates --verify

# Fail in CI when the source cannot be reached
slopctl templates --verify --strict

# Browse available agents, languages, and skills
slopctl templates --list

# Update, validate, and then show what is available
slopctl templates --update --verify --list
```

## Sources

Without `--from`, the source is `templates.uri` from the config, or the built-in starter
catalog:

- **Default**: `https://slopctl.me/starter/slopctl-starter.tar.gz`, published from the
  [`starter/`](https://github.com/heikopanjas/slopctl/tree/main/starter) folder of the slopctl
  repository with every release
- **Fallback**: `https://github.com/heikopanjas/slopctl/tree/main/starter/templates`, unless
  `templates.fallbackUri` names another

A source can be a GitHub tree URL, a git URL (cloned with your installed `git`, so private
repositories work), an `http(s)` URL of a `.tar.gz` archive, or a local folder. The source
needs a `templates.yml`.

## Behavior

- Downloads `templates.yml` and all template files
- Stores templates in the global cache directory: `$HOME/.cache/slopctl/templates`
  (`$XDG_CACHE_HOME/slopctl/templates` if `XDG_CACHE_HOME` is set), same on all platforms
- Fetches every configured template layer into `~/.cache/slopctl/layers/<id>/`
- Refreshes `agent-defaults.yml` from `agents.uri`, else from the copy the template catalog
  ships, else from the starter catalog
- With `--dry-run`, shows the source URL and target directory without downloading
- Overwrites existing global templates with new versions
- Does **not** modify any files in the current project directory

**`--verify` checks these things in sequence:**

- **YAML structure**: parses `templates.yml`, checks version, checks for duplicate targets,
  and checks that each skill name has one source
- **Local file integrity**: every non-URL `source` referenced in `templates.yml` must exist
  in the local cache
- **Template layers**: per configured layer, that it is fetched and in sync with its config,
  id and version, file integrity and freshness; then every baseline item a layer overrides
  is listed
- **Agent catalogs**: every agent is known to both `templates.yml` and
  `agent-defaults.yml`; user-defined agents are checked too
- **Source freshness**: compares the cache with its source (git sources by commit, GitHub
  tree URLs by the newest commit of the catalog folder, local folders and archives by a hash
  over every file); a mismatch recommends `slopctl templates --update`. An unreachable
  source is a warning, or an issue with `--strict`

Run `templates --update` first to download templates before using `init` to set up a project.

## GitHub rate limits

slopctl does not use GitHub authentication tokens. Unauthenticated access is subject to
GitHub limits (~60 REST API requests/hour per IP, plus throttling on
`raw.githubusercontent.com`). During `templates --update`, a GitHub tree URL source and the
URL-based skill repositories are fetched with **one tarball download per repository**
instead of per-file downloads. HTTP 429/503 responses are retried with backoff. If limits
are still exceeded, wait and retry. Use `update` to refresh workspace files from the local
cache without additional network calls.
