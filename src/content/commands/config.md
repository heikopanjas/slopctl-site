---
title: config
summary: "Manage persistent configuration with Git-style dotted keys."
group: inspect
order: 10
---

Manage persistent configuration settings using Git-style dotted keys.

Configuration supports two scopes: **workspace** (per-project, stored in
`.slopctl/config.yml`) and **global** (user-wide, stored in `~/.config/slopctl/config.yml`).
Without `--global`, writes target the workspace config. Reads return the *effective* merged
value: workspace wins, global is the fallback.

## Usage

```bash
slopctl config --set <key> <value>    # Set a workspace configuration value
slopctl config --global --set <k> <v> # Set a global configuration value
slopctl config <key>                  # Get effective value (workspace > global)
slopctl config --list                 # List effective configuration with origin labels
slopctl config --global --list        # List global configuration only
slopctl config --list --all           # Also list every key that is not set
slopctl config --delete <key>         # Delete from workspace configuration
slopctl config --global --delete <k>  # Delete from global configuration
```

## Options

- `<key>`: configuration key to get (e.g. `templates.uri`)
- `--set <key> <value>` (`-s`): set a configuration value
- `--list` (`-l`): list all configuration values
- `--all` (`-a`): with `--list`, also list every key that is not set, marked `(not set)`;
  template layer keys appear for configured layers only
- `--delete <key>` (`-d`): delete a configuration key
- `--global` (`-g`): operate on the global config instead of the workspace config

Configuration keys follow the convention `<command>.<parameter>`, e.g. `templates.uri`
configures the `templates` command and `agents.uri` the `agents` command.

Every `uri` and `fallbackUri` key accepts a GitHub tree URL, a git URL, an `http(s)` URL of a
`.tar.gz` or `.tgz` archive, or a local filesystem path. Git sources take a `ref`; git,
archive and local sources can take a `path` below their root (a GitHub tree URL names its
folder itself). An archive must hold exactly one top-level directory, which `path` is
relative to.

## Examples

```bash
# Set a workspace-local template source (only affects this project)
slopctl config --set templates.uri /Users/me/work/my-templates

# Set a global template source (shared across all projects)
slopctl config --global --set templates.uri https://github.com/myteam/templates/tree/main/templates

# Get effective value (workspace overrides global)
slopctl config templates.uri

# List effective configuration with [workspace] / [global] origin labels
slopctl config --list

# List every key, unset ones as (not set)
slopctl config --list --all

# Delete workspace override (falls back to global value)
slopctl config --delete templates.uri

# Use a git repository as the baseline (cloned with your git, so private repos work)
slopctl config --global --set templates.uri git@github.com:heikopanjas/slopctl.git
slopctl config --global --set templates.path starter/templates
slopctl config --global --set templates.ref develop

# Set fallback source for resilience (global)
slopctl config --global --set templates.fallbackUri https://github.com/heikopanjas/slopctl/tree/main/starter/templates

# Add a private template layer on top of the baseline (global, so it stays yours)
slopctl config --global --set templates.layers.my-private.uri git@github.com:me/slopctl-private.git
slopctl config --global --set templates.layers.my-private.path templates

# Remove the layer again
slopctl config --global --delete templates.layers.my-private
```

## Valid configuration keys

- `templates.uri`: default template source used by `templates --update` and `init` when
  `--from` is not specified
- `templates.fallbackUri`: fallback source used when the primary source fails or is
  unreachable
- `templates.ref`: branch or tag when `templates.uri` is a git URL (default: the remote's
  default branch)
- `templates.path`: subdirectory of `templates.uri` that holds `templates.yml`; `ref` and
  `path` are read from the same config scope as `templates.uri`
- `templates.layers.<id>.uri`: source of template layer `<id>`; setting it for a new id
  appends the layer
- `templates.layers.<id>.ref`: branch or tag of a git layer
- `templates.layers.<id>.path`: subdirectory that holds the layer's `templates.yml`
- `agents.uri`: agent defaults source used by `agents --update` and `templates --update`
- `agents.fallbackUri`: fallback source for agent defaults
- `agents.ref`, `agents.path`: branch or tag of a git `agents.uri`, and the folder holding
  `agent-defaults.yml` (or the file itself)
- `mission`: mission statement for `AGENTS.md`; set by `init --mission` or
  `config --set mission` (then run `update`), read from the workspace configuration only

A configuration file that is not valid YAML, or contains a key slopctl does not know
(usually a typo), stops every command that reads it with an error naming the file. slopctl
never falls back to its defaults silently.

The `merge.*` and `models.*` keys were retired in v27.0.0. Through 27.x a `merge:` or
`models:` section is ignored with a warning; delete it, or let the next `config --set` drop
it. From v28.0.0 both are errors.

## Configuration file locations

- Workspace: `<project>/.slopctl/config.yml` (committed to repo alongside `tracker.yml`)
- Global (Linux): `$XDG_CONFIG_HOME/slopctl/config.yml` or `~/.config/slopctl/config.yml`
- Global (macOS): `~/.config/slopctl/config.yml`

## Precedence

Consumer commands (`templates --update`, `agents --update`, `init`, `update`) read the
effective merged config. For each key, the workspace value wins; if not set there, the
global value is used. This lets you set shared defaults globally while overriding
per-project as needed.

Template layers don't override each other per key. Global layers come first, then workspace
layers, and the same id in both scopes is an error. Private layers belong in the global config,
since the workspace config is committed.

## Behavior

- Configuration persists between sessions
- If the primary source fails and a `fallbackUri` is configured, slopctl automatically tries
  the fallback
- `templates --update` also fetches every configured template layer; `init` fetches layers
  that were never fetched or whose configuration changed
- `config --list` marks a `ref` or `path` as inactive when it is set in a scope that does
  not set that section's `uri`
- An empty configuration file is valid (all defaults used)
- `--list` (without `--global`) annotates each key with `[workspace]` or `[global]` to show
  its origin
