# devclean

A small CLI tool for developer machines that finds stale build artifacts and
caches, shows them in an interactive TUI, and lets you delete the ones you no
longer need — reclaiming disk space from projects you haven't touched in a
while.

## Why

On a busy dev machine you accumulate gigabytes of `node_modules`, Rust `target`
directories, Python venvs, Maven repositories, and similar one-time-use caches.
If a project hasn't been touched in a couple of months, all that space is just
sitting there. `devclean` surfaces it and gets out of the way.

## What it scans

**Project artifacts** — found by recursively walking your project directories
(default: `~/Development`). A directory is reported only when its *containing
git repo* has been inactive for longer than the age threshold (defaults to 60
days) **and** the directory is larger than the size floor (default: 50 MB).

| Directory | Type |
|---|---|
| `node_modules` | JS deps |
| `.venv` / `venv` | Python venv |
| `target` | Rust / Java build |
| `.gradle` | Gradle |
| `vendor` | Go / PHP vendor |
| `.next` / `.nuxt` | Next.js / Nuxt.js build |
| `.dart_tool` | Flutter |
| `.tox` / `.pytest_cache` / `.mypy_cache` / `.ruff_cache` | Python tooling |
| `__pycache__` | Python bytecode |
| `build` / `dist` / `.eggs` | Generic build output |

**Home-level caches** — fixed well-known paths, always shown if they exist and
exceed the size floor (no age filter, since these are global):

`~/.npm/_cacache` · `~/.yarn/cache` · `~/.pnpm-store` · `~/.bun/install/cache`
· `~/.cache/pip` · `~/.cache/uv` · `~/.cache/pypoetry` · `~/.gradle/caches`
· `~/.gradle/wrapper` · `~/.m2/repository` · `~/.ivy2/cache`
· `~/.cargo/registry` · `~/.cargo/git` · `~/.pub-cache`
· `~/.cache/ms-playwright` · `~/.cache/Cypress` · `~/.cache/electron`

## Installation

Requires Python 3.8+. No third-party dependencies.

```sh
curl -o ~/.local/bin/devclean \
  https://raw.githubusercontent.com/jcmendez/devclean/main/devclean
chmod +x ~/.local/bin/devclean
```

Or clone and symlink:

```sh
git clone https://github.com/jcmendez/devclean.git
ln -s "$PWD/devclean/devclean" ~/.local/bin/devclean
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

```
devclean [options] [DIR ...]
```

Run with no arguments to scan `~/Development` and check all home caches:

```sh
devclean
```

Preview without deleting anything:

```sh
devclean --dry-run
```

Scan custom directories and raise the age threshold:

```sh
devclean ~/work ~/side-projects --days 90
```

Raise the minimum size floor so only large artifacts appear:

```sh
devclean --min-size 200
```

Skip home caches and look at project artifacts only:

```sh
devclean --no-home-caches
```

Plain numbered list instead of TUI (useful in scripts or over SSH):

```sh
devclean --no-tui
```

### Options

| Flag | Default | Description |
|---|---|---|
| `DIR ...` | `~/Development` | One or more directories to scan |
| `--days N` | `60` | Minimum project inactivity in days |
| `--min-size MB` | `50` | Minimum directory size in MB |
| `--no-home-caches` | — | Skip home-level cache scan |
| `--no-tui` | — | Use plain numbered list |
| `--dry-run` | — | Show what would be deleted, don't delete |

## TUI controls

| Key | Action |
|---|---|
| `↑` / `↓` or `k` / `j` | Move cursor |
| `Space` | Toggle selection |
| `a` | Select / deselect all |
| `d` or `Enter` | Delete selected (asks for confirmation) |
| `q` or `Esc` | Quit without deleting |
| `PgUp` / `PgDn` | Scroll page |

Home-level cache entries are highlighted in a distinct colour so you can tell
them apart from project artifacts at a glance.

## Running weekly

Add a crontab entry to get a weekly reminder (Sunday at 10 am):

```sh
crontab -e
# add:
0 10 * * 0 devclean --no-tui --dry-run >> ~/devclean.log 2>&1
```

Or simply alias it to something you'll remember:

```sh
alias cleanup='devclean --dry-run'
```

## License

[MIT](https://jcmendez.mit-license.org/)
