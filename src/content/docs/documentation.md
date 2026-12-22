---
title: Documentation
summary: "How slopctl works, what every command does, and how to extend it with your own templates, skills and agents."
---

## What slopctl does

Every coding agent looks for instructions in a different place. Claude Code reads `CLAUDE.md`, Copilot reads `.github/copilot-instructions.md`, Cursor reads `.cursorrules`, and most of the others read `AGENTS.md`, the file defined by the [agents.md](https://agents.md) standard. Keeping all of those in sync by hand works for about a week.

slopctl gives each workspace one `AGENTS.md` and files everything else around it. Agents that read `AGENTS.md` natively need nothing more. Claude Code, Copilot and Cursor load their own file first, so they get a short stub that points back to `AGENTS.md`. Skills, prompts and config files go into the folders each agent expects.

Three things make that work:

- **The template catalog** is a set of files cached on your machine. It holds the `AGENTS.md` fragments, language conventions, agent prompts and skills, and a `templates.yml` that says where each one goes.
- **The workspace** is your project. `init` assembles `AGENTS.md` from catalog fragments and copies the other files in.
- **The tracker** is a small file in `.slopctl/` that records what slopctl installed, a hash of each file and of each section it wrote into `AGENTS.md`, and the template system each file came from. Later commands use it to tell your edits from untouched files.

slopctl works on the nearest directory at or above the current one that holds `.slopctl/`, so you can run it from any subdirectory of a project. It never writes outside the workspace and never through a symbolic link. If you link `CLAUDE.md` to `AGENTS.md`, every command leaves the link alone.

slopctl never commits anything. The templates it installs also tell agents to wait for an explicit request before committing, and every destructive command asks before it acts. `--dry-run` previews any of them.

## Installation

slopctl runs on macOS, Linux and Windows. Download the archive for your platform from the [latest GitHub release](https://github.com/heikopanjas/slopctl/releases/latest). The assets are `slopctl-macos.zip`, `slopctl-linux.zip` and `slopctl-windows.zip`. Each contains the binary and the license, and the macOS and Linux archives also hold a man page for every command (`man slopctl-init`).

```bash
# macOS (use slopctl-linux.zip on Linux)
curl -LO https://github.com/heikopanjas/slopctl/releases/latest/download/slopctl-macos.zip
unzip slopctl-macos.zip
chmod +x slopctl
sudo mv slopctl /usr/local/bin/
```

```powershell
# Windows (PowerShell). Add the folder to your PATH afterwards.
Invoke-WebRequest https://github.com/heikopanjas/slopctl/releases/latest/download/slopctl-windows.zip -OutFile slopctl-windows.zip
Expand-Archive slopctl-windows.zip -DestinationPath $env:LOCALAPPDATA\slopctl
```

To build from source instead, you need a Rust toolchain:

```bash
git clone https://github.com/heikopanjas/slopctl.git
cd slopctl
cargo build --release
sudo cp target/release/slopctl /usr/local/bin/
# or: cargo install --path .
```

## Your first project

Download the catalog once. It lands in a global cache, so every project on the machine shares it.

```bash
slopctl templates --update
```

Then go to a project and run `init`. You must give it a language, an agent, or both.

```bash
cd your-project
slopctl init --lang rust --agent claude   # Rust conventions plus Claude prompts
slopctl init --agent cursor               # agent only, no language files
```

If you skip the first step, `init` downloads the catalog for you.

### What init installs

For `slopctl init --lang rust`, the workspace ends up like this:

```text
my-rust-project/
├── AGENTS.md                      # the one instruction file
├── UPDATES.md                     # append-only log of updates and decisions
├── .rustfmt.toml                  # Rust formatting config
├── .editorconfig
└── .agents/skills/
    ├── rust-coding-conventions/
    ├── rust-build-commands/
    ├── git-workflow/
    ├── github-workflow/
    ├── semantic-versioning/
    └── recent-updates/
```

`AGENTS.md` is built from several fragments. The mission and technology stack go in first, then the core principles, a short hint telling agents which coding skills exist, and summaries of the git workflow, GitHub workflow, versioning and update-log conventions. The Rust conventions themselves live in skills, not in `AGENTS.md`, which keeps the file short.

`UPDATES.md` is the log agents append to when they make a decision. Everything below its changelog marker belongs to you, and slopctl never writes there.

Add `--agent` and you also get that agent's files. The agent's marker directory (`.cursor`, `.claude`, `.opencode` and so on) is created too, which is how later commands notice the agent is installed.

### Checking that an agent reads it

Open the project in your agent and ask it to confirm it has read `AGENTS.md`. A correct answer mentions the no-auto-commit rule, the available coding skills, the git workflow and the build requirements. After that, work as usual. The agent follows the conventions in the file, including conventional commits and waiting for your go-ahead before it commits.

### Picking up template changes

When the catalog changes upstream, refresh the cache first and then the workspace:

```bash
slopctl templates --update   # download the new catalog
slopctl update               # copy changes into this workspace
```

`update` restores missing files and refreshes the ones you have not touched. In `AGENTS.md` it adds, refreshes and removes the sections slopctl wrote and leaves your own text alone. It skips files and sections you edited, and lists them while their template has changed. To pick those changes up, see [Review template changes to your edits](#review-template-changes-to-your-edits).

`init` is for adding something new. If everything you ask for is already installed, it stops and points you at `update`, `diff` or `--force`.

## Concepts

### The template catalog

The cache lives at `$HOME/.cache/slopctl/templates/` on every platform, or under `$XDG_CACHE_HOME` if that is set. Three YAML files describe what is in it:

- `templates.yml` maps source files to workspace paths. It defines the main `AGENTS.md`, each agent's files, languages, shared groups, principles, mission text and skills.
- `agent-defaults.yml` records each agent's conventions. That means its prompt and skill directories, the marker directories that show it is installed, and whether it also reads `.agents/skills/`.
- Each template system's `templates.yml` also carries an `id`, which is recorded as the origin of every file it installs.

The default catalog is the starter set in the [`starter/`](https://github.com/heikopanjas/slopctl/tree/main/starter) folder of the slopctl repository. Every release publishes it as `https://slopctl.me/starter/slopctl-starter.tar.gz`, and `templates --update` downloads it from there, with the GitHub folder as fallback. It is a starter set, not a fixed list. Languages and agents are entries in YAML, so you can point slopctl at your own catalog or add entries without touching the CLI. [Template format](#template-format) covers the syntax.

### AGENTS.md is yours

`init` assembles `AGENTS.md` from fragments. Each fragment sits between two comment lines that Markdown viewers do not show:

```markdown
<!-- {fragment git-workflow-summary.md} -->
## Git Workflow
...
<!-- {/fragment} -->
```

The tracker records what slopctl wrote between each pair. That lets slopctl edit the file one section at a time and leave the rest alone:

- While `AGENTS.md` is still exactly what slopctl wrote, `init` and `update` regenerate it.
- Once you edit it, `update` adds new sections, refreshes sections you did not touch and removes sections the catalog dropped. Your own text, outside the fences or inside a section you changed, is never written.
- A section you edited is listed only while its template has changed. `slopctl diff` shows the change and `slopctl resolve` records it as reviewed. `--force` replaces it with the template.

Move a section together with its two lines, or delete it whole. Keep the lines when you edit the text between them. An `AGENTS.md` slopctl did not install is left alone completely, and only `init --force` replaces it.

Files that carry a changelog marker, like `UPDATES.md`, are split in two. The header above the marker comes from the template, and `update` keeps it current while you have not edited it. The log below the marker is yours, and nothing in slopctl writes there, under any flag.

slopctl calls no LLM and needs no API key. The `merge`, `models` and `doctor --smart` commands that did were retired in v27.0.0. Files `merge` wrote count as edited from then on.

### Placeholders

Paths in `templates.yml` use placeholders that resolve at install time. `$workspace` is the workspace root, and nothing is installed outside it. A target of `$instructions` means the file is a fragment to merge into `AGENTS.md`, not a file to copy. Since v24.0.0 a `$userprofile` target is an error.

### Agent Skills

[Agent Skills](https://agentskills.io) are directories with a `SKILL.md` that agents load on demand. slopctl installs them from the catalog with the language, agent or top-level set you chose, and puts them where the installed agents will look. [Skills](#skills) explains the routing rules.

## Everyday tasks

### Add or switch an agent

```bash
slopctl init --agent claude
```

With no `--lang`, `init` reads the language from the tracker and keeps it. A Rust project that used Cursor stays a Rust project when you add Claude. The agent's prompts and skills are added, and for agents that only read their own skill folder, the language skills are copied there too.

### Switch languages

```bash
slopctl remove --lang rust    # deletes .rustfmt.toml, .editorconfig and the language skills
slopctl init --lang c++
```

`remove --lang` deletes the language's files from disk and takes its sections out of `AGENTS.md`. A section you edited stays unless you add `--force`.

### Start without a language

```bash
slopctl init --agent cursor
```

You get `AGENTS.md` with the mission, principles and integration notes, plus the agent's prompts and the top-level skills. There are no coding conventions or config files. That suits documentation repos and projects that mix several languages.

### Review template changes to your edits

`update` keeps what you edited. When the template behind one of those files or sections changes, it says so, and `diff` shows you what changed:

```bash
slopctl diff --name-only            # which files and sections have pending changes
slopctl diff > template-changes.diff
```

The output is a plain unified diff from your workspace to the templates, with no colors. Hand it to the coding agent you already use, with a prompt like "Apply the template changes in template-changes.diff that fit this project, and keep our own rules." Then record the changes as reviewed:

```bash
slopctl resolve
```

`diff` and `update` stay quiet about those edits until the template changes again. If you would rather throw your edits away, `slopctl update --force` takes the templates.

### Check the workspace

```bash
slopctl doctor --verbose   # list every managed file and its state
slopctl doctor --fix       # repair what can be repaired
```

### Use your own templates

```bash
slopctl templates --update --from https://github.com/yourteam/templates/tree/main/templates
slopctl init --lang rust
```

To make that the default for every command, set `templates.uri` with [config](#config). The source can also be a git URL or a `.tar.gz` archive, and needs a `templates.yml`. To keep the default catalog and add your own on top, use a [template layer](#template-layers).

### Remove slopctl files

```bash
slopctl remove --agent claude   # one agent's files
slopctl remove --all            # every agent's files, keeps AGENTS.md
slopctl remove --purge          # everything, including AGENTS.md
```

`remove` only deletes files slopctl installed and you did not edit. Files you changed stay unless you add `--force`. Files slopctl did not install are never deleted. `--purge` keeps a customized `AGENTS.md` and your `UPDATES.md` log unless you add `--force`. Add `--yes` to skip the confirmation in scripts.

### Habits that help

- Run `init` early, before the project has history to untangle.
- Commit `AGENTS.md`, the agent files and `.slopctl/`, so the whole team shares one setup and one tracker.
- Give the team one template source, either through `templates.uri` in the workspace config or by committing the config.
- Use `--dry-run` before anything that writes, and `--force` only when you know which files it overwrites.
- Let git be your safety net. slopctl asks before it deletes, but a commit is the better undo.

## Command reference

Every command also has its own page with the complete option list. The sections here explain what each command does and when you would reach for it. `--dry-run` works on anything that writes, and `slopctl <command> --help` always shows the options of your installed version.

### `init`

Installs instructions, config files and skills into the workspace. [Command page](/commands/init/).

```bash
slopctl init --lang <language> [--agent <agent>] [--mission <text|@file>] [--force] [--dry-run]
slopctl init --agent <agent> [--mission <text|@file>] [--force] [--dry-run]
```

- `--lang` picks a language or framework, such as `rust`, `c++`, `swift` or `shell`.
- `--agent` picks an agent, such as `claude`, `copilot`, `codex` or `cursor`.
- `--mission` replaces the default mission statement. Pass text inline, or `@mission.md` to read it from a file. It is stored in `.slopctl/config.yml`, so later runs keep it.
- `--force` replaces files you modified, files slopctl did not install and a customized `AGENTS.md`, and skips the already-initialized check.
- `--dry-run` lists what would be created or changed. It never downloads anything.

You need at least one of `--lang` and `--agent`. With only `--agent`, `init` keeps the language the tracker already knows, or installs no language files in a fresh project. If the catalog is not cached yet, `init` downloads it first.

What happens next depends on the options:

- `AGENTS.md` is assembled from the sections of every installed language and agent, the ones this run adds, and the stored mission. If you already edited it, `init` adds only the new sections and keeps your text.
- `--lang` adds the language's config files and its skills, including skills inherited through `includes`.
- `--agent` adds that agent's instruction stub, prompts and skills, and creates its marker directory and any directories the agent declares, such as `.cursor/plans`.
- Tracked files you modified are kept. `slopctl diff` shows how the template differs, and `--force` overwrites them.
- A file already at a template target that slopctl did not install is yours. If it matches the template byte for byte, it is recorded as installed. If it differs, `init` stops and suggests `slopctl diff`, moving the file aside, or `--force`.

If every language and agent you name is already installed, `init` stops with a pointer to `update`, `diff` or `--force`. Adding anything new goes ahead as normal.

```bash
slopctl init --lang rust --mission "A command-line tool for managing agent instructions"
slopctl init --lang rust --mission @mission.md
slopctl init --lang swift --force
```

### `update`

Refreshes installed files from the local template cache. It never touches the network. [Command page](/commands/update/).

```bash
slopctl update                                   # whole workspace
slopctl update --skill rust-coding-conventions   # one skill
slopctl update --file .rustfmt.toml              # one file
slopctl update --force                           # also overwrite customized files
```

- `--file <path>` refreshes one workspace file. It can be repeated.
- `--skill <name>` (`-s`) refreshes one skill as a whole. It can be repeated.
- `--lang` (`-l`) and `--agent` (`-a`) narrow the scope, which otherwise covers every installed language and agent. Both must name something already installed.
- `--force` (`-f`) overwrites files and sections you customized, and files the tracker does not know.
- `--dry-run` (`-n`) previews.

With no selectors, `update` goes through every installed language and agent. It restores tracked files that went missing, refreshes files that are still pristine, syncs the sections of `AGENTS.md` and the header of `UPDATES.md`, and reports what it skipped. With selectors, it handles only those targets, and a customized target is an error unless you add `--force`.

A few rules are worth knowing:

- `--file AGENTS.md` is refused, because a bare `update` already syncs its sections. `--file UPDATES.md` refreshes only the header above the marker. The log below it is never written.
- A `--file` path inside a skill directory is rejected. Refresh the skill with `--skill`, so files removed upstream get deleted too. Files you added to a skill directory yourself are kept.
- An agent counts as installed only when `init` installed it. A marker directory like `.claude/`, which the agent app creates itself, is not enough. `update` installs nothing for such an agent, and `status` lists it as "Detected, not installed".

### `diff`

Shows the template changes waiting for your review, as plain unified diffs from the workspace to the templates. It writes nothing and downloads nothing. [Command page](/commands/diff/).

```bash
slopctl diff                  # every pending change
slopctl diff AGENTS.md        # one file
slopctl diff --name-only      # just the files and sections
slopctl diff --all            # everything update --force would write
```

It covers every file `update` would write, files slopctl did not install that differ from their template, and files and `AGENTS.md` sections you edited whose template changed since slopctl wrote them or since your last `resolve`. For `AGENTS.md` you get one diff per section. For `UPDATES.md` you only see the part above the marker. `--all` (`-a`) also includes your own edits whose template did not change.

The output has no colors, so it can go into a file or straight into a prompt for your coding agent.

### `resolve`

Marks the template changes `diff` shows for your edits as reviewed. Your text is not touched. slopctl notes which template version your edit is now based on, so `diff` and `update` stay quiet until the template changes again. [Command page](/commands/resolve/).

```bash
slopctl resolve               # everything diff shows for your edits
slopctl resolve AGENTS.md
slopctl resolve --dry-run
```

You need it once per template change that reaches something you edited. An edited `AGENTS.md` section that the templates no longer provide loses its fence lines instead, and its text becomes yours.

### `remove`

Deletes agent, language, layer or all slopctl files from the workspace. [Command page](/commands/remove/).

```bash
slopctl remove --agent claude
slopctl remove --lang rust
slopctl remove --lang rust --agent cursor
slopctl remove --source my-private
slopctl remove --all
slopctl remove --purge
```

- `--agent` removes the agent's instruction, prompt and skill files.
- `--lang` removes the language's config files and skills, and takes its sections out of `AGENTS.md`.
- `--source <id>` removes every file a template system installed, for example after you drop a layer.
- `--all` removes every agent's files and skills and keeps `AGENTS.md`.
- `--purge` does what `--all` does and removes `AGENTS.md` as well.
- `--force` also deletes files you modified. With `--purge` it also deletes a customized `AGENTS.md` and `UPDATES.md`.
- `--yes` (`-y`) answers the confirmation with yes, for scripts.
- `--dry-run` shows what would go.

`--source`, `--all` and `--purge` cannot be combined with each other or with `--agent` and `--lang`. You must give at least one selector.

`remove` shows the list of files and asks before deleting, then cleans up empty parent directories. It only deletes files slopctl installed. A file without a tracker entry is never deleted, even with `--force`, and kept files are listed with the reason. Removing an agent or language also releases its ownership on shared files, so files shared with another agent stay in place, and skill copies move to where the remaining agents look for them. The global cache is never touched.

### `doctor`

Looks for stale or broken managed files. [Command page](/commands/doctor/).

```bash
slopctl doctor              # report problems
slopctl doctor --verbose    # also list every file checked
slopctl doctor --fix        # repair what can be repaired
slopctl doctor --fix --dry-run
```

| Problem | Meaning | What `--fix` does |
| --- | --- | --- |
| Missing (`✗`) | The tracker lists a file that no longer exists. | Restores it from the cache, or prunes the entry if the catalog dropped the file. |
| Unmerged (`✗`) | `AGENTS.md` still contains the template marker. | Strips the marker. Run `slopctl update` afterwards to assemble the file. |
| Owners (`✗`) | The tracker entry is missing a language or agent that provides the file. | Adds the owner. The file is not touched. |
| Modified (`!`) | A file changed since install. | Nothing. `slopctl diff` shows the template changes. |
| Orphaned (`!`) | The catalog no longer provides a tracked file. | Nothing. Remove it with `remove --lang`, `--agent` or `--source`. |
| Unowned (`!`) | An orphaned file no language or agent owns. | Nothing. |
| Outside (`!`) | An older slopctl tracked a file outside the workspace. | Nothing. It is never deleted. |
| Untracked (`!`) | A file slopctl did not install sits at a catalog target. | Nothing. |
| Fence (`!`) | A section fence in `AGENTS.md` is broken or a section name is used twice. | Nothing. Repair the lines by hand. |

`AGENTS.md` and changelog-marker files never show up as Modified, since you are expected to edit them. `doctor` also warns about a backed-up tracker, a template layer that is not fetched or was fetched from another source, a language or agent the catalog no longer has, and an agent whose marker directory exists but that is not installed.

```text
Checking workspace files:

  ✓ OK:       .cursor/commands/init-session.md
  ✗ Missing:  .editorconfig
  ✗ Unmerged: AGENTS.md
  ! Modified: .rustfmt.toml

  ✗ 1 missing file
  ✗ 1 file with unmerged template marker
  ! 1 modified file (no automatic fix available)

→ Run 'slopctl doctor --fix' to automatically fix issues
```

### `status`

Shows what is installed, globally and in this workspace. [Command page](/commands/status/).

```bash
slopctl status      # summary
slopctl status -v   # plus every managed file
```

The output has two parts. The global part says whether the catalog is installed and where, which template version it uses, and which agents and languages it offers. The project part says whether `AGENTS.md` exists and is customized, which agents and languages are installed (from the tracker), which skills, and which agents were detected through their marker directory but never installed.

```text
Global Templates:
  ✓ Installed at: /Users/.../slopctl/templates
  → Template version: 5
  → Available agents: claude, cline, codex, copilot, cursor, goose, kiro, opencode, pi, vibe
  → Available languages: c, c++, rust, shell, swift, swiftui

Project Status:
  ✓ AGENTS.md: exists (customized)
  ✓ Installed agents: claude, cursor
  ✓ Installed languages: rust
  ✓ Installed skills: 6
```

To browse the catalog on its own, use `slopctl templates --list`.

### `templates`

Manages the global template catalog. [Command page](/commands/templates/).

```bash
slopctl templates --update [--from <path or url>] [--dry-run]
slopctl templates --verify [--from <path or url>] [--strict]
slopctl templates --list
slopctl templates --update --verify --list
```

- `--update` (`-u`) downloads the catalog and replaces the cached copy. It also refreshes `agent-defaults.yml` and fetches every configured template layer.
- `--verify` (`-V`) checks the cached catalog and exits non-zero on any problem, so it works in CI.
- `--strict` makes `--verify` fail when the source cannot be reached, instead of warning.
- `--list` (`-l`) shows the available agents, languages and skills, which template system each comes from, and what a layer overrides.
- `--from` (`-f`) sets the source for `--update`, or the source to compare against for `--verify`.
- `--dry-run` (`-n`) shows the source and target without downloading.

Give it at least one of `--update`, `--verify` and `--list`. When combined they always run in that order.

Without `--from`, the source is `templates.uri` from the config, or the starter archive on slopctl.me. If the primary source fails, `templates.fallbackUri` is tried next, or the starter folder on GitHub. Nothing in your project directory changes.

`--verify` parses `templates.yml`, checking the version, duplicate targets and that every skill name has one source. It confirms that every local `source` file exists in the cache, checks each template layer, and cross-checks that every agent appears in both `templates.yml` and `agent-defaults.yml`, including [user-defined agents](#adding-a-user-defined-agent). Last, it compares the cache with its source: git sources by commit, GitHub folders by their newest commit, and local folders and archives by a hash over every file.

slopctl does not use GitHub tokens, so unauthenticated limits apply: about 60 API requests an hour per IP, and throttling on `raw.githubusercontent.com`. To stay within them, GitHub folders and skill repositories given as URLs are fetched with one tarball download per repository, and HTTP 429 and 503 responses are retried with backoff. If you still hit the limit, wait and run `templates --update` again. `update` needs no network, so refreshing a workspace from the cache is always possible.

### `agents`

Manages the global agent defaults, `agent-defaults.yml`. [Command page](/commands/agents/).

```bash
slopctl agents --update [--from <path or url>] [--dry-run]
slopctl agents --verify [--from <path or url>] [--strict]
slopctl agents --list
```

The options match `templates`. `--list` prints each known agent with its prompt directory, skill directory and marker paths. [User-defined agents](#adding-a-user-defined-agent) appear in the list with their origin.

`templates --update` refreshes `agent-defaults.yml` as well, from `agents.uri` if set, else from the copy the template catalog ships, else from the starter catalog. `agents --update` refreshes it on its own.

### `config`

Reads and writes persistent settings. [Command page](/commands/config/).

```bash
slopctl config --set <key> <value>      # write to the workspace config
slopctl config --global --set <k> <v>   # write to the global config
slopctl config <key>                    # effective value
slopctl config --list                   # all effective values, with origin
slopctl config --list --all             # also the keys that are not set
slopctl config --delete <key>           # remove from the workspace config
```

Keys look like `<command>.<parameter>`. There are two scopes. The workspace config is `.slopctl/config.yml` in the project. The global config is `~/.config/slopctl/config.yml`, or under `$XDG_CONFIG_HOME` if set. Writes go to the workspace unless you pass `--global`. Reads return the effective value, where the workspace wins and the global file is the fallback. `--list` tags each key with `[workspace]` or `[global]`.

| Key | What it sets |
| --- | --- |
| `templates.uri` | Default source for `templates --update`, and for `init` when it has to download the catalog. |
| `templates.fallbackUri` | Source to try when the primary one fails. |
| `templates.ref` | Branch or tag when `templates.uri` is a git URL. |
| `templates.path` | Folder below `templates.uri` that holds `templates.yml`. |
| `templates.layers.<id>.uri` | Source of a [template layer](#template-layers). Setting it for a new id appends the layer. |
| `templates.layers.<id>.ref`, `.path` | Branch or tag, and folder, of that layer. |
| `agents.uri` | Source for `agent-defaults.yml`. |
| `agents.fallbackUri` | Fallback for agent defaults. |
| `agents.ref`, `agents.path` | Branch or tag, and folder or file, for a git `agents.uri`. |
| `mission` | Mission statement for `AGENTS.md`. Workspace only. |

Every `uri` accepts a GitHub tree URL, a git URL, an `http(s)` URL of a `.tar.gz` archive, or a local path. Git sources are cloned with your installed `git`, so your SSH keys or credential helper handle private repositories and slopctl never sees credentials. A config file that is not valid YAML, or holds a key slopctl does not know, stops every command with an error naming the file. An empty config file is valid and means all defaults.

The `merge.*` and `models.*` keys were retired in v27.0.0. Until v28.0.0 a section that sets them is ignored with a warning.

```bash
# a template source for this project only
slopctl config --set templates.uri /Users/me/work/my-templates

# a team-wide source from a private git repository, with a fallback
slopctl config --global --set templates.uri git@github.com:myteam/templates.git
slopctl config --global --set templates.path templates
slopctl config --global --set templates.fallbackUri https://github.com/heikopanjas/slopctl/tree/main/starter/templates

# drop the workspace override and fall back to the global value
slopctl config --delete templates.uri
```

### `completions`

Prints a completion script for your shell. [Command page](/commands/completions/).

```bash
slopctl completions zsh > ~/.zsh/completions/_slopctl
slopctl completions bash > ~/.bash_completion.d/slopctl
slopctl completions fish > ~/.config/fish/completions/slopctl.fish
slopctl completions powershell > slopctl.ps1
```

## Supported agents and languages

### Agents

One `AGENTS.md` serves every agent in the default catalog:

| Agent | Vendor | Session prompt | Skill folder | Reads `.agents/skills/` |
| --- | --- | --- | --- | --- |
| Claude Code | Anthropic | `.claude/commands/` | `.claude/skills/` | no |
| Cursor | Anysphere | `.cursor/commands/` | `.cursor/skills/` | yes |
| GitHub Copilot | GitHub | native prompt folder | `.github/skills/` | yes |
| Codex | OpenAI | skill | `.codex/skills/` | yes |
| Mistral Vibe | Mistral | skill | `.vibe/skills/` | yes |
| OpenCode | OpenCode | `.opencode/commands/` | `.opencode/skills/` | yes |
| Pi | earendil-works | native prompt folder | `.pi/skills/` | yes |
| Kiro | Amazon Web Services | native prompt folder | `.kiro/skills/` | no |
| Goose | Agentic AI Foundation | skill | `.goose/skills/` | yes |
| Cline | Cline Bot Inc. | skill | `.cline/skills/` | no |

The "session prompt" column is how the `init-session` helper reaches each agent. Claude, Cursor, Copilot, OpenCode, Pi and Kiro have a native place for reusable prompts, so slopctl puts it there. Codex, Vibe, Goose and Cline lack an equivalent, so they get an `init-session` skill instead.

Claude Code, Copilot and Cursor each load a file of their own before they would find `AGENTS.md`. For those three, slopctl installs a short redirect stub (`CLAUDE.md`, `.github/copilot-instructions.md` and `.cursorrules`), all generated from one shared template.

The list is data, not code. It comes from `agent-defaults.yml` and `templates.yml`, so it can change without a new slopctl release, and you can add agents of your own. See [Adding a user-defined agent](#adding-a-user-defined-agent).

### Languages

The default catalog covers these:

| Language | Skills | Config files |
| --- | --- | --- |
| C | `c-coding-conventions`, `cmake-build-commands` | `.clang-format`, `.editorconfig` |
| C++ | `cpp-coding-conventions`, `cmake-build-commands` | `.clang-format`, `.editorconfig` |
| Rust | `rust-coding-conventions`, `rust-build-commands` | `.rustfmt.toml`, `.editorconfig` |
| Shell | `shell-coding-conventions`, `shell-build-commands` | none |
| Swift | `swift-coding-conventions`, `swift-build-commands`, `swift-concurrency-pro`, `swift-testing-pro` | `.swift-format`, `.editorconfig` |
| SwiftUI | everything from Swift, plus `swiftui-pro` | everything from Swift |

Conventions and build commands ship as skills rather than as text inside `AGENTS.md`. Only a short hint is merged in, telling agents that the skills exist. Any other language is one more entry under `languages:` in `templates.yml`, together with the files it references. [Template format](#template-format) shows an example for Elixir.

## Skills

A skill is a directory with a `SKILL.md` file. The file starts with YAML frontmatter holding a name and a description, followed by Markdown instructions. A skill can also include `scripts/`, `references/` and `assets/` folders. The format is the open [Agent Skills](https://agentskills.io) standard, and agents load a skill when its description matches the task.

### Where skills come from

Skills are declared in `templates.yml` with a single `source` field, which is a path in the catalog or a full GitHub URL. The skill's name is the name of its source directory. There are four places to declare one:

- Under `agents.<name>.skills`, for a skill that belongs to one agent.
- Under `languages.<name>.skills`, for a skill that comes with a language.
- Under `shared.<name>.skills`, for a skill that several languages reuse through `includes`.
- In the top-level `skills` section, for skills that apply to every project.

A skill from an included language is inherited too, depth first. SwiftUI includes Swift, so it gets Swift's skills. slopctl detects include cycles and stops with an error.

URL-based skills are downloaded as one tarball per repository during `templates --update` and stored under `skills/<name>/` in the cache. `init` and `update` install them only from that cache, and a URL skill the cache does not hold is an error that points to `templates --update`. Installed skills are tracked like any other file, so slopctl notices local edits.

An agent skill named like a language or top-level skill overrides it for that agent. The agent gets its own variant and stops using the shared copy. `templates --verify` lists such variants.

### Where skills are installed

Agents disagree about where to look. Some read the shared `.agents/skills/` folder, and some read only their own. slopctl sorts this out per installation.

| Agent | Workspace folder | Reads `.agents/skills/` |
| --- | --- | --- |
| Cursor | `.cursor/skills/` | yes |
| Claude Code | `.claude/skills/` | no |
| Codex | `.codex/skills/` ¹ | yes |
| Copilot | `.github/skills/` | yes |
| Mistral Vibe | `.vibe/skills/` ¹ | yes |
| OpenCode | `.opencode/skills/` | yes |
| Pi | `.pi/skills/` | yes |
| Kiro | `.kiro/skills/` | no |
| Goose | `.goose/skills/` | yes |
| Cline | `.cline/skills/` | no |

slopctl installs only into the workspace. Skills in your home folder, such as `~/.claude/skills/`, are your own, and slopctl neither writes nor deletes them.

¹ Codex and Vibe scan both their own folder and `.agents/skills/`. Their agent-specific skills go to the native folder, while language and top-level skills go to `.agents/skills/` to avoid duplicates next to other agents.

The rules for language, shared and top-level skills:

- With no agent installed, they go to `.agents/skills/`.
- With only agents that read `.agents/skills/`, they go there, once.
- With only agents that read their own folder, each of those agents gets a copy in its folder.
- With a mix, you get the shared copy and one copy per agent that needs it.
- Every `init` and `remove` reconciles the copies against the agents that are installed. Adding a native-only agent copies the shared skills into its folder, and removing the last one moves them back to `.agents/skills/`. Unedited copies that are no longer needed are deleted, and copies you modified are kept and reported.

Skills declared under `agents.<name>.skills` always go to that agent's own workspace folder, whatever else is installed. `remove --agent` takes them out again.

`templates --list` shows the skills in the catalog, and `status` shows what is installed.

### Adding a skill

Add it under the right `skills:` section of your `templates.yml`, run `slopctl templates --update`, then run `slopctl init` for the language or agent it belongs to. Top-level skills come with every `init`.

```yaml
agents:
  cursor:
    skills:
      - source: 'https://github.com/user/cursor-skills/tree/main/create-rule'

languages:
  rust:
    skills:
      - source: 'https://github.com/user/rust-skills/tree/main/rust-analyzer'

skills:
  - source: 'skills/my-local-skill'
```

## Template format

`templates.yml` is the file that drives everything `init` does. The current format is version 5, and a missing `version` means 5. `status` shows the version of your cache.

The [catalog that ships with slopctl](https://github.com/heikopanjas/slopctl/blob/main/starter/templates/templates.yml) is a good model. You can replace it or extend it without changing slopctl, as long as every referenced source exists in your cache or is a full GitHub URL.

### Sections

| Section | Contents |
| --- | --- |
| `id` | The name of this template system, recorded as the origin of every file it installs. |
| `main` | The main `AGENTS.md` file. |
| `preamble` | Fragments inserted at the top of `AGENTS.md`, such as a session-start guard. |
| `agents` | Per agent: `instructions`, `prompts`, `skills`, and `directories` to create during `init`. |
| `shared` | Reusable groups of `files` and `skills` that languages pull in with `includes`. |
| `languages` | Per language: `files`, `skills` and `includes`. |
| `integration` | Tool and workflow groups. These can be fragments for `AGENTS.md`, such as the git workflow summary, or real files, such as `UPDATES.md`. They install on every `init`. |
| `principles` | Core principles, merged into `AGENTS.md`. |
| `mission` | Mission statement and project overview, merged into `AGENTS.md`. |
| `skills` | Top-level skills, routed as described above. |

A file entry has a `source` and a `target`. The source is a path inside the catalog or a full GitHub URL. The `user/repo` shorthand is not supported, and that is deliberate. A typo in a local path should fail loudly instead of being read as a repository name and fetched from somewhere else.

### Fragments

A target of `$instructions` means the file is merged into `AGENTS.md` at a marker in the main template, wrapped in `<!-- {fragment <name>} -->` fence lines so `update` can find it again. Each section merges at its own marker:

| Marker | Receives |
| --- | --- |
| `<!-- {preamble} -->` | preamble fragments |
| `<!-- {mission} -->` | mission and overview |
| `<!-- {principles} -->` | principles |
| `<!-- {languages} -->` | language fragments and the skill hint |
| `<!-- {integration} -->` | integration summaries |

### An example catalog

```yaml
version: 5
id: my-catalog

main:
  source: AGENTS.md
  target: '$workspace/AGENTS.md'

agents:
  claude:
    prompts:
      - source: claude/commands/init-session.md
        target: '$workspace/.claude/commands/init-session.md'
  copilot:
    instructions:
      - source: copilot/copilot-instructions.md
        target: '$workspace/.github/copilot-instructions.md'
  cursor:
    prompts:
      - source: cursor/commands/init-session.md
        target: '$workspace/.cursor/commands/init-session.md'
    directories:
      - target: '$workspace/.cursor/plans'
  codex:
    skills:
      - source: 'skills/init-session'

shared:
  cmake:
    files:
      - source: cmake-build-commands.md
        target: '$instructions'

languages:
  c:
    includes: [cmake]
    files:
      - source: c-coding-conventions.md
        target: '$instructions'
  rust:
    files:
      - source: rust-coding-conventions.md
        target: '$instructions'
      - source: rust-format-instructions.toml
        target: '$workspace/.rustfmt.toml'

principles:
  - source: core-principles.md
    target: '$instructions'

mission:
  - source: mission-statement.md
    target: '$instructions'
```

### Agent directories

Some agents expect a folder that git does not track, like Cursor's `.cursor/plans`. List it under `directories` and `init --agent cursor` creates it next to the other files. If it already exists, nothing happens. `--dry-run` shows these steps too.

### Adding a language

A language is only data. For Elixir, add an entry, put the referenced files in your template source, and run `slopctl init --lang elixir`.

```yaml
languages:
  elixir:
    files:
      - source: elixir-skills-hint.md
        target: '$instructions'
      - source: elixir-format.exs
        target: '$workspace/.formatter.exs'
    skills:
      - source: 'skills/elixir-coding-conventions'
      - source: 'skills/mix-build-commands'
```

### Reusing files with includes

A language can list other definitions under `includes` to inherit their files and skills. There are two kinds of target.

A shared group has no meaning of its own. It exists to be reused, like a mixin. In the catalog above, `c` includes `cmake`. If `c++` also includes it, both get the CMake build notes and the CMake skills without repeating them.

A language can also include another language, which suits a superset. SwiftUI is Swift plus its own conventions:

```yaml
languages:
  swift:
    files:
      - source: swift-coding-conventions.md
        target: '$instructions'
    skills:
      - source: 'https://github.com/user/swift-skills/tree/main/swift-analyzer'
  swiftui:
    includes: [swift]
    files:
      - source: swiftui-coding-conventions.md
        target: '$instructions'
    skills:
      - source: 'https://github.com/user/swift-skills/tree/main/swiftui-components'
```

`slopctl init --lang swiftui` installs Swift's conventions and its `swift-analyzer` skill first, then the SwiftUI conventions and the `swiftui-components` skill.

Included items always come before the language's own. With several includes, they resolve left to right and depth first, so if `top` includes `mid` and `mid` includes `base`, you get `base`, then `mid`, then `top`. A language can mix both kinds, as in `includes: [cmake, swift]`. Two entries that write to the same `$workspace` path are an error, though `$instructions` fragments are exempt.

## Extending slopctl

### Your own templates

Point `--from` at a local folder, a GitHub URL, a git URL or a `.tar.gz` archive. The source needs a `templates.yml`.

```bash
slopctl templates --update --from /path/to/your/templates
slopctl templates --update --from https://github.com/yourname/your-templates/tree/main/templates
```

To build your own catalog, copy the [`starter/`](https://github.com/heikopanjas/slopctl/tree/main/starter) folder into a repository, change the `id` in `templates/templates.yml`, and add your files. For an agent, also add an entry to `defaults/agent-defaults.yml`, because `init` rejects an agent that exists only in `templates.yml` and `templates --verify` flags it. Then point slopctl at it:

```bash
slopctl config --global --set templates.uri git@github.com:you/your-catalog.git
slopctl config --global --set templates.path templates
```

You can also edit the cached files directly in `$HOME/.cache/slopctl/templates/` and run `slopctl update` in your projects, but the next `templates --update` will replace your edits.

### Contributing to the default catalog

The default catalog lives in the [`starter/`](https://github.com/heikopanjas/slopctl/tree/main/starter) folder of the slopctl repository. To improve it for everyone, change it there and open a pull request.

If the agent or skill is only for you or your team, skip the fork and use an overlay or a template layer.

### Template layers

A template layer is a complete catalog of its own, stacked on top of the baseline from `templates.uri`. You keep the default or team catalog and add your own content, private skills included, without forking it.

A layer's `templates.yml` declares an `id` and only what it adds or changes:

```yaml
version: 5
id: my-private
languages:
  swift:                                   # extends the baseline's swift entry
    files:
      - source: swift-private-notes.md
        target: '$instructions'
    skills:
      - source: skills/my-swiftui-review   # new skill, installed with --lang swift
      - source: skills/swift-coding-conventions   # replaces the baseline skill of that name
```

Configure private layers globally, since the workspace config is committed. Workspace layers are for systems the whole team can reach.

```bash
slopctl config --global --set templates.layers.my-private.uri git@github.com:me/slopctl-private.git
slopctl config --global --set templates.layers.my-private.path templates   # optional folder
slopctl config --global --set templates.layers.my-private.ref main         # optional branch or tag
slopctl templates --update      # fetches the baseline and every layer
slopctl templates --list        # shows the systems, where each skill comes from, and overrides
slopctl init --lang swift       # installs baseline and layer content together
```

A layer source can be a local folder, a GitHub tree URL, a `.tar.gz` archive or a git URL on any host. Git sources are cloned with your installed `git`, so your SSH keys or credential helper authenticate, and slopctl never handles credentials.

Layers apply in configuration order, global ones first, and for every item the later system wins:

- `main` is replaced. `$instructions` fragments with the same source path are replaced, and new ones are appended. Other files are matched by target.
- `languages`, `shared`, `integration` and `agents` entries are merged field by field, and new entries are added.
- A skill name has one source across the whole catalog, so a layer that defines skill `x` replaces `x` everywhere.
- A layer's `agent-defaults.yml` is merged by agent name, so a layer can bring a complete new agent.

Every installed file records the template system it came from. `update` reports when that changes, `doctor` lists files no configured system provides as Orphaned, and `remove --source <id>` removes everything a system installed, which is the cleanup after dropping a layer. Layers are cached in `~/.cache/slopctl/layers/<id>/`.

### Adding a user-defined agent

An overlay adds an agent without forking anything. Create `agents/<name>/agent.yml` in one of two places:

- `<workspace>/.slopctl/agents/<name>/` belongs to one project. You can commit it so the team shares the agent, and it wins over a global overlay with the same name.
- `$XDG_CONFIG_HOME/slopctl/agents/<name>/`, or `~/.config/slopctl/agents/<name>/`, is available in every workspace.

The file combines the fields of `agent-defaults.yml` with an agent section of `templates.yml`:

```yaml
# .slopctl/agents/myagent/agent.yml
markers: [.myagent]                       # directories that show the agent is in use
prompt_dir: $workspace/.myagent/commands   # optional: omit it if the agent has no prompt files
skill_dir: $workspace/.myagent/skills
reads_cross_client_skills: false          # true if the agent also scans .agents/skills/
instructions:
  - source: instructions.md               # relative to this directory
    target: $workspace/.myagent/instructions.md
prompts: []
skills:
  - source: skills/helper                 # a directory containing SKILL.md
```

After that the agent behaves like a built-in one. `init --agent myagent`, `update`, `diff`, `remove --agent myagent`, `status` and `agents --list` all know about it.

The rules:

- Overlays only add. A name that matches a shipped agent is an error.
- `name` is optional, and must match the directory name if present. Unknown keys are rejected.
- `source` paths are relative to the agent's directory. Absolute paths, `..` and URLs are rejected.
- Overlays, global and workspace alike, can only use `$workspace` targets.
- The default catalog must still be installed. A broken overlay makes every slopctl command fail with an error that names the file.

#### Example: an in-house agent called acme

Say your team uses an agent called `acme` that reads `.acme/instructions.md` and loads skills from `.acme/skills/`. Put the overlay in the workspace and commit it:

```text
my-project/
└── .slopctl/
    └── agents/
        └── acme/
            ├── agent.yml
            ├── instructions.md
            └── skills/
                └── team-conventions/
                    └── SKILL.md
```

```yaml
# .slopctl/agents/acme/agent.yml
markers: [.acme]
prompt_dir: $workspace/.acme/commands
skill_dir: $workspace/.acme/skills
reads_cross_client_skills: false
instructions:
  - source: instructions.md
    target: $workspace/.acme/instructions.md
skills:
  - source: skills/team-conventions
```

```bash
slopctl agents --list         # shows "acme (overlay: workspace)" with its origin path
slopctl init --agent acme     # AGENTS.md, .acme/instructions.md, .acme/skills/team-conventions
slopctl update                # after editing the overlay files
slopctl templates --verify    # catches missing sources and colliding targets
slopctl remove --agent acme   # removes only acme's files
```

To make `acme` available in every project, move the `acme/` directory to `~/.config/slopctl/agents/`.

## Building from source

slopctl is written in Rust (edition 2024) with clap for the command line, reqwest for HTTP, and serde for YAML and JSON. Skill tarballs are unpacked with pure-Rust `flate2` and `tar`.

```bash
git clone https://github.com/heikopanjas/slopctl.git
cd slopctl
cargo build             # debug build
cargo test
cargo run -- init --lang rust
cargo build --release   # optimized, also generates man pages
cargo fmt
cargo clippy
```
