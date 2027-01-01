# simple-modern-uv (tinof fork)

[![python](https://img.shields.io/badge/python-3.12%20%7C%203.13%20%7C%203.14%20%7C%203.15-blue?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![Copier](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-grayscale-border.json)](https://github.com/copier-org/copier)

## What Is This?

A minimal, modern **Python project template** (Python 3.12–3.15) built on
[**uv**](https://docs.astral.sh/uv/), designed for humans and AI coding agents (Claude
Code first) to work on Python projects together.

It is a fork of Joshua Levy’s excellent
[**jlevy/simple-modern-uv**](https://github.com/jlevy/simple-modern-uv) and tracks it
closely. Upstream improvements are merged in regularly; this fork adds a few opinions of
its own (see [Differences from Upstream](#differences-from-upstream)).

A generated project includes:

- [**uv**](https://github.com/astral-sh/uv) for Python, dependencies, and builds, with a
  committed `uv.lock` and a project-owned `uv.toml`.
- [**ruff**](https://github.com/astral-sh/ruff) for linting and formatting,
  [**codespell**](https://github.com/codespell-project/codespell) for spelling, and
  [**ty**](https://github.com/astral-sh/ty) for type checking.
- [**pytest**](https://github.com/pytest-dev/pytest) (strict mode) with
  [pytest-sugar](https://github.com/Teemu/pytest-sugar).
- **GitHub Actions** CI across Python 3.12–3.15 with SHA-pinned actions, a checksummed
  uv, and `uv sync --locked`, plus Dependabot to keep the pinned actions current.
- **Tag-driven releases** via
  [uv-dynamic-versioning](https://github.com/ninoseki/uv-dynamic-versioning/) and PyPI
  trusted publishing (optional; private projects skip it).
  One job checks and builds the package; a separate job with no source checkout holds
  the PyPI credential and uploads exactly those files.
- **Agent guidance**: `AGENTS.md` (the [AGENTS.md](https://agents.md) standard),
  `CLAUDE.md` that imports it, and `.claude/settings.json` with safe command
  pre-approvals and a SessionStart hook that sets up cloud sessions automatically.
  Claude Code’s ty language server and `make check` read the same type-checking rules.
  An `orca.yaml` installs dependencies in new [Orca](https://github.com/stablyai/orca)
  worktrees.
- **Supply-chain defaults**: a 14-day cool-off on new releases everywhere uv resolves
  dependencies.

## Quick Start

### With Claude Code (or Another Agent)

Install the [simple-modern-uv skill](skills/simple-modern-uv/SKILL.md) with the
[skills CLI](https://github.com/vercel-labs/skills).
It follows the [Agent Skills](https://agentskills.io) format and works with Claude Code,
Codex, Cursor, Gemini CLI, and other compatible agents.
It runs with [Bun](https://bun.sh)’s `bunx` (no npm needed), with lifecycle scripts off
and the same 14-day cool-off (in seconds) the template uses for Python packages.
Use Bun 1.4.4 or newer: older `bunx` versions silently ignore the cool-off.

```shell
bunx --ignore-scripts --minimum-release-age=1209600 skills@1.5.18 \
  add tinof/simple-modern-uv --skill simple-modern-uv --yes
```

Then describe the outcome you want:

| Goal | Example prompt | Result |
| --- | --- | --- |
| Start fresh | “Start a new Python project called `my-package` using simple-modern-uv.” | A complete, template-managed project |
| Add features ad hoc | “Add simple-modern-uv’s uv lock policy and CI to this repo, but keep its build backend.” | Only the selected, compatible feature bundles |
| Upgrade a project | “Migrate this package from Poetry to simple-modern-uv and preserve its public behavior.” | A full migration with future Copier updates |
| Update later | “Update this project to the latest simple-modern-uv template.” | Template changes reconciled with local adaptations |

No installer handy? Tell the agent to fetch
[`SKILL.md`](skills/simple-modern-uv/SKILL.md) and the reference it links for the chosen
workflow, from the same Git revision.
For a ready-made migration prompt, see [migrationprompt.md](migrationprompt.md).

The skill treats adoption as a choice, not pass/fail: **selective** (only named
features), **core toolchain** (uv, lock, lint, types, tests, CI, agent guidance), or
**full template-managed** (rendered structure plus `.copier-answers.yml` for
`copier update`). Changes to supported Python versions, layout, build backend,
versioning, license, publishing, or CI always stay your decision.

### By Hand with Copier

```shell
cd ~/projects   # Wherever you keep projects.
uvx --exclude-newer "14 days" copier@9.19.1 copy \
  gh:tinof/simple-modern-uv YOURNEWREPO
```

Answer the prompts (or press enter and search for `changeme` later), then:

```shell
cd YOURNEWREPO
git init --initial-branch=main
git add .
git commit -m "Initial commit from simple-modern-uv."
# Sync after the first commit so dynamic versioning gives a real version.
# This creates uv.lock; commit it so CI can install with --locked.
make install
git add uv.lock
git commit -m "Add uv.lock."
# Create an empty repo on GitHub (no README, .gitignore, or license), then:
git remote add origin git@github.com:OWNER/YOURNEWREPO.git
git push -u origin main
```

License and publishing are template questions: `package_license` (MIT, Apache-2.0,
BSD-3-Clause, AGPL-3.0-or-later, Proprietary, or None to decide later) and
`publish_to_pypi` (no omits the publish workflow and docs and adds the
`Private :: Do Not Upload` classifier).
Change them later by re-answering rather than deleting files, e.g.
`uvx --exclude-newer "14 days" copier@9.19.1 update --data package_license=Apache-2.0`.

## Daily Workflow in a Generated Project

```shell
make            # install, fmt, check
make install    # uv sync --all-extras --all-groups
make fmt        # auto-fix: codespell -w, ruff check --fix, ruff format
make check      # verify like CI: lockfile, codespell, ruff, ty, pytest
make test       # uv run pytest
make test-one PATTERN=test_name   # only the tests matching a name
make build      # wheel and sdist from the locked build backend
make upgrade    # upgrade deps within the 14-day cool-off

UV_CONFIG_FILE="$PWD/uv.toml" uv add requests            # add a dependency
```

Global Python CLI tools don’t need pipx or brew: `uv tool install ruff`,
`uv tool upgrade ruff`, `uv tool list`, or run once with `uvx ruff`.

## Differences from Upstream

| Area | jlevy/simple-modern-uv | This fork |
| --- | --- | --- |
| Python | 3.11+ | 3.12+ |
| Lint commands | `make lint` / `make lint-check` via `devtools/lint.py` (adds rich and funlog dev deps) | `make fmt` / `make check` calling the tools directly; `make lint` kept as an alias, and `make lint-check` skips the tests |
| Type checker | BasedPyright | ty |
| Ruff rules | E, F, UP, B, I | Adds SIM, C4, PT, RUF, ANN, SLF, and a 50-statement function limit (PLR0915) |
| pytest | `[tool.pytest.ini_options]`, collects every file in `src` and `tests` | Native `[tool.pytest]` with `strict = true`, collects `tests/test_*.py` |
| Claude Code | `CLAUDE.md` imports `AGENTS.md` | Also `.claude/settings.json` (command pre-approvals) and a SessionStart hook that installs the pinned uv and deps in cloud sessions; `orca.yaml` for Orca worktrees |
| Package skeleton | `from .module import *` | Explicit `__all__`, `__main__.py` for `python -m`, a smoke test that imports the package |
| Repo hygiene |  | `.editorconfig`, Dependabot for SHA-pinned actions (14-day cooldown), manual CI trigger |
| npm-registry tools | `npx` | Bun’s `bunx` with lifecycle scripts off and a 14-day cool-off |

## Updating Your Project

Projects created with Copier (or the agent skill) record their answers in
`.copier-answers.yml` and can pull template improvements at any time:

```shell
uvx --exclude-newer "14 days" copier@9.19.1 update --defaults --skip-answered
```

Or ask your agent: “Update this project to the latest simple-modern-uv template.”

What to expect when updating a project made from an older template:

- **PyPI publishing** now runs through a GitHub environment named `pypi`. Create it in
  the repository settings, and set the environment name to `pypi` in the project’s PyPI
  Trusted Publisher (a blank environment name still works).
- **ty replaces BasedPyright**: `[tool.basedpyright]` settings and `# pyright: ignore`
  comments no longer do anything.
  Move them to `[tool.ty]` and `# ty: ignore[rule]`.
- **`make check` is stricter**: it now also runs the tests, and fails on imports below
  other code (Ruff `E402`), missing annotations (`ANN`), private member access
  (`SLF001`), and functions over 50 statements (`PLR0915`).
- **pytest collects only `tests/test_*.py`**: tests inside `src/` or in files with other
  names stop running without an error.
  Compare the test count before and after the update.

The [FAQ](skills/simple-modern-uv/references/faq.md) covers each of these.

## Supply Chain Hardening

Dependencies are an attack surface.
This template follows Joshua Levy’s
[**supply-chain-hardening**](https://github.com/jlevy/supply-chain-hardening) guide:

- **Cool-off period:** no release younger than 14 days, via uv’s relative
  [dependency cooldown](https://docs.astral.sh/uv/concepts/resolution/#dependency-cooldowns)
  in the generated `uv.toml`. The Makefile and CI select that file explicitly, so
  ambient user settings cannot make `uv.lock` nonportable or loosen a stricter project
  setting.
- **Vet what you add:** only add dependencies you can verify upstream; prefer a little
  first-party code over a new dependency.
- **Pin and lock:** commit `uv.lock`, pin GitHub Actions to full commit SHAs, and verify
  the uv binary by checksum in CI.
- **Isolate publishing:** build offline from the locked build backend, and keep the PyPI
  credential in a job that never checks out the repository.

See [updating.md](updating.md#supply-chain-hygiene) for how the template applies these.

## Type Checking: Why ty?

[ty](https://github.com/astral-sh/ty) comes from the makers of uv and Ruff, and reached
1.0 in December 2026. One tool and one configuration serve `make check`, editors, and
Claude Code, whose Python language server plugins can run `ty server`. With a different
checker in the gate, an agent sees errors that the gate has accepted.

BasedPyright is still a little more thorough.
On 17 planted defects it caught all 17; ty with this template’s rules, plus Ruff’s `ANN`
and `SLF`, caught 16. See the
[type-checker research doc](docs/project/research/research-python-type-checkers.md) for
the comparison.

## What This Template Does Not Include

Docker, private package indexes (see
[uv’s alternative index docs](https://docs.astral.sh/uv/guides/integration/alternative-indexes/)),
docs sites, Conda, non-GitHub CI, and project-management boilerplate (issue templates,
contributing guides, and so on).
Add them per project as needed.

## Maintaining This Template

This repo is a [Copier](https://copier.readthedocs.io) template, not a Python package.
See [AGENTS.md](AGENTS.md) for how to render and test it, and
[**updating.md**](updating.md) for refreshing tool versions, merging upstream changes
from jlevy/simple-modern-uv, and cutting releases.
Copier uses the **latest git tag** of this repo, so changes reach new projects only
after a release tag is pushed.

## Credits

Created by [Joshua Levy](https://github.com/jlevy) as
[simple-modern-uv](https://github.com/jlevy/simple-modern-uv) (MIT licensed).
This fork is maintained by [tinof](https://github.com/tinof).
Other good uv templates: [cookiecutter-uv](https://github.com/fpgmaas/cookiecutter-uv)
and [copier-uv](https://github.com/pawamoy/copier-uv).

<!-- This document follows common-doc-guidelines.md.
See github.com/jlevy/practical-prose and review guidelines before editing.
-->
