# DustIt

[![CI](https://github.com/iamolayemi/dustit/actions/workflows/ci.yml/badge.svg)](https://github.com/iamolayemi/dustit/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/iamolayemi/dustit)](https://github.com/iamolayemi/dustit/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

DustIt is a disk cleaner for macOS, built for developers. It finds caches, dependencies in idle
projects, old language and IDE versions, duplicate files and leftovers from deleted apps, then
removes what you choose. It can also tell you why your Mac is slow.

It comes as a command-line tool and a menu bar app.

```text
$ dustit scan
╭────────────────────────┬──────────┬───────┬────────┬───────────────────────────────────╮
│ CATEGORY               │ SIZE     │ ITEMS │ TYPE   │ WHAT                              │
├────────────────────────┼──────────┼───────┼────────┼───────────────────────────────────┤
│ stale-deps             │  16.8 GB │   101 │ safe   │ Dependencies in idle projects     │
│ jetbrains-old          │  12.1 GB │    11 │ review │ Old JetBrains IDE versions        │
│ npm-cache              │  11.1 GB │     3 │ safe   │ npm cache                         │
│ user-caches            │   8.9 GB │    94 │ safe   │ App caches                        │
│ old-versions           │   2.4 GB │     6 │ review │ Old language & SDK versions       │
│ …                      │          │       │        │                                   │
╰────────────────────────┴──────────┴───────┴────────┴───────────────────────────────────╯

  Safe to reclaim: 56.3 GB    Needs review: 33.5 GB
```

## Install

### Command line

Download the universal binary (Intel and Apple Silicon):

```bash
curl -L https://github.com/iamolayemi/dustit/releases/latest/download/dustit_Darwin_all.tar.gz | tar xz dustit
sudo mv dustit /usr/local/bin/
```

Or install it with Go 1.24 or later:

```bash
go install github.com/iamolayemi/dustit@latest
```

### Menu bar app

Download `DustIt-<version>-macOS.zip` from [Releases](https://github.com/iamolayemi/dustit/releases),
unzip it and move DustIt to Applications. The command-line tool is included.

The app isn't notarized by Apple, so macOS blocks it the first time you open it. To allow it, go to
**System Settings → Privacy & Security** and click **Open Anyway**.

## Usage

```bash
dustit scan          # see what can be freed
dustit clean -n      # preview a clean-up without removing anything
dustit clean         # clean the safe categories, asking before each one
dustit ui            # choose what to clean from a full-screen list
dustit undo          # restore what the last run moved to the Trash
dustit doctor        # find out why your Mac is slow
```

Other useful commands:

| Command | Description |
|---|---|
| `storage`, `explore`, `report` | See where your space went: a summary, a folder browser or an HTML report |
| `growth` | See what grew or shrank since an earlier snapshot |
| `here` | Show everything the current project uses, including git and Docker |
| `projects`, `docker` | Clean idle projects, or Docker Desktop's disk image |
| `dupes`, `similar`, `large`, `old` | Find duplicates, similar photos, large files and old files |
| `apps`, `leftovers` | Uninstall apps, or remove data left by deleted ones |
| `startup`, `privacy` | Review background items and security settings |
| `schedule`, `watch` | Clean automatically, or get notified about runaway processes and sudden disk growth |

Run `dustit --help` for the full list, or `dustit <command> --help` for a command's options.

## What it cleans

Each category is either safe or review. `dustit list` shows all of them.

- **Safe** categories are rebuilt or downloaded again when needed: app and browser caches, logs,
  package manager caches, Xcode build data, and dependency folders in projects idle for 30 days.
  This group also includes emptying the Trash.
- **Review** categories may contain things you want to keep: old language versions, old downloads,
  duplicates, large videos, virtual machines, local AI models and device backups. They are only
  cleaned when you select them, for example with `dustit clean --only old-versions,duplicates`.

When removing old language versions, DustIt keeps your default, the newest, and any version pinned
by a project in files such as `.nvmrc`, `.python-version` or `.tool-versions`.

## Safety

- `scan` is read-only, and `clean` asks before each category unless you pass `--yes`.
- DustIt only removes files inside your home folder, plus apps in `/Applications` that you choose to
  move to the Trash. It refuses to touch protected data such as Keychains, Preferences and `~/.ssh`,
  and won't follow a symlink out of your home folder.
- Personal files go to the Trash and can be restored with `dustit undo` until you empty it. Caches
  and dependency folders are deleted permanently.
- Every removal is logged. See it with `dustit history`.
- There is no telemetry.

Some folders, such as the Trash and iOS backups, need Full Disk Access. DustIt skips them and tells
you if it doesn't have it. To include them, add your terminal or DustIt under **System Settings →
Privacy & Security → Full Disk Access**.

## Configuration

Run `dustit config edit` to open `~/.config/dustit/config.yaml`, and `dustit config check` to
validate it.

```yaml
exclude:                      # never removed
  - ~/Projects/client-x/node_modules
  - ~/Downloads/*.dmg
project_roots:                # searched in addition to the default project folders
  - ~/work
stale_days: 30                # when a project counts as idle
disabled: [electron-caches]   # categories to turn off
categories:                   # your own categories
  - id: unity-cache
    name: Unity cache
    paths: [~/Library/Unity/cache]
    risk: safe                # safe or review
```

## Integrations

- **Scripts:** `scan`, `doctor` and several other commands support `--json`.
- **Raycast:** see the extension in [`integrations/raycast`](integrations/raycast).
- **Shortcuts:** the menu bar app opens links such as `dustit://scan`, `dustit://clean` and
  `dustit://report`.
- **AI agents:** `dustit mcp` runs a Model Context Protocol server. Clean-ups are dry runs by default.

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) to get started. If
you find a way DustIt could delete something it shouldn't, please report it privately as described
in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
