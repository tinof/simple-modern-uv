# FAQ: Common Problems

Failure modes seen in real setups and migrations, with fixes.
Check here before improvising.

## Build Fails: “This does not appear to be a Git project”

`uv-dynamic-versioning` reads the version from git.
The project must be a git repo with at least one commit before `uv build` (or any
build-backend invocation, including the editable install during `uv sync`) can resolve a
version. Fix:
`git init --initial-branch=main && git add . && git commit -m "Initial commit"`.

## Version Is 0.0.0, 0.1.devN, or Otherwise Wrong

No git tag yet: dynamic versioning derives the version from the latest `v*` tag.

- New project: tag `v0.1.0` when ready to release; dev versions before that are normal
  and harmless for CI.
- Migrated package already on PyPI at X.Y.Z: the first tag must be **greater** than
  X.Y.Z (e.g. `vX.Y.(Z+1)`), or the publish will be rejected as a duplicate/downgrade.
- Tag exists but ignored: tags must look like `v1.2.3`; also check CI uses
  `fetch-depth: 0` (the template’s workflows do) so tags are available.
- `importlib.metadata` still reports an old version after committing or tagging: the
  editable install’s metadata is captured at sync time and uv won’t refresh it on its
  own. Run `UV_CONFIG_FILE="$PWD/uv.toml" uv sync --reinstall-package <module>` (and sync
  only after the first commit on new projects).

## `uv sync` Fails on Python Version

The template requires Python 3.12+. `UV_CONFIG_FILE="$PWD/uv.toml" uv python install`
downloads a managed interpreter; pin one for the project with
`UV_CONFIG_FILE="$PWD/uv.toml" uv python pin 3.12` (writes `.python-version`). If uv
itself errors with “required-version”, upgrade uv: the template supports uv 0.13 from
0.13.10 and uv 0.14 (`>=0.13.10,<0.15`). If uv is newer than that range, update the
project from the template.
Versions older than uv 0.9.17 may instead fail while parsing the relative duration
`"14 days"`, before they can report the project’s required version.
Treat that parse error the same way and upgrade uv first.

## Copier Renders an Old Template Version

Copier uses the template repo’s latest git tag, not `main`. If a render lacks recent
changes (for example it still has `devtools/lint.py`), the newest changes are not yet
released. Use the latest release, or pass `--vcs-ref=main` deliberately to test
unreleased changes (record why; future updates follow tags again).

## Claude Code Cloud Session Has the Wrong uv

Cloud containers may ship an older uv than `uv.toml` requires.
The generated `.claude/hooks/session-start.sh` installs the pinned uv and runs
`make install` at session start when `CLAUDE_CODE_REMOTE=true`. If a project predates
the hook, run `uv self update <version>` (or the official installer for that version),
or adopt the hook from a fresh render.

## Ruff Rewrites Python Blocks in Markdown

Ruff 0.16 and later include Markdown by default and can format Python code fences.
The template gives Flowmark ownership of Markdown and sets
`[tool.ruff] extend-exclude = ["*.md"]` so the tools do not compete.
Add that setting when updating a project that adopted Ruff separately or predates this
template policy.

## Lint Fails After a Template Update (`E402`, `ANN`, `SLF001`, `PLR0915`)

Template updates tighten Ruff’s defaults in `pyproject.toml`: imports below other code
(`E402`), missing annotations (`ANN`), private member access outside tests (`SLF001`),
and functions over 50 statements (`PLR0915`) fail.
Because Copier applies clean hunks to untouched template lines, updating an existing
project can surface pre-existing code immediately on `make check`.

Fix the code where practical.
If legacy code cannot be cleaned up immediately, keep the global defaults strict and add
a scoped override (for example `[tool.ruff.lint.per-file-ignores]`, or
`# noqa: PLR0915 -- <tracker ID>` on one function) to ratchet out later.

## Moving from BasedPyright to ty

Releases up to v1.0.0 used BasedPyright.
After the update:

1. Run `uv run ty check`. ty ignores `[tool.basedpyright]` and every
   `# pyright: ignore`, so findings that those suppressed can come back.
2. Fix real findings, and convert the rest to `# ty: ignore[rule-name]`. A comment
   without a rule name fails (`blanket-ignore-comment`), and so does an obsolete one.
3. Delete leftover `[tool.basedpyright]` settings and `# pyright: ignore` comments.

To stay on BasedPyright, keep the project’s `[tool.basedpyright]` block, dev dependency,
and the type-check lines in the `Makefile` and CI, and record it as a deliberate
deviation. Claude Code’s ty language server will then report errors the gate does not.

## ty Reports Hundreds of Errors on Legacy Code

Expected on first run over older code.
Don’t rewrite the codebase to satisfy it, and don’t turn it off.
Set the loudest rules to `"ignore"` in `[tool.ty.rules]`, or only for the affected paths
in `[[tool.ty.overrides]]`, and leave a comment to ratchet later.

## Tests Disappeared After a Template Update

pytest collects only `test_*.py` files under `tests/`, so that one focused test does not
import every module in `src/`. Move tests out of `src/` and rename files to `test_*.py`,
or set `testpaths` and `python_files` in `[tool.pytest]` back to what the project needs.

## codespell Flags Names or Legacy Prose

Add exceptions in `pyproject.toml`: `[tool.codespell] ignore-words-list = "word1,word2"`
or `skip = "path1,path2"`.

## Conflicts During `copier update`

Copier writes inline conflict markers by default (or `*.rej` files when invoked with
`--conflict rej`) where the template and local edits collide.
Resolve every conflict marker (and delete any `*.rej` files), keeping the project’s
intent, then re-run `make fmt` and `make check`. A dirty working tree also blocks
updates; commit or stash first.

## `publish.yml` Came Back or License Reverted After an Update

The project predates the `publish_to_pypi` and `package_license` questions and the
update filled them with defaults.
Re-run the update passing the project’s reality, e.g.
`uvx --exclude-newer "14 days" copier@9.19.1 update --data publish_to_pypi=false`, and
see “Reconciling New Questions on Update” in [customize.md](customize.md).

## Publish Workflow Fails with OIDC or Permission Errors

Check three things in order:

1. The `pypi` environment exists in GitHub repository **Settings → Environments**.
2. The one-time PyPI Trusted Publisher matches the exact GitHub owner, **repository
   name** (not package name if they differ), workflow filename (`publish.yml`), and
   environment name (`pypi`).
3. The run was triggered by a published GitHub Release (`release: [published]`).

Follow `docs/publishing.md` in the project; no API tokens are needed.

## Lockfile Resolution Seems Stale or Refuses a Brand-New Release

The checked-in `uv.toml` sets a 14-day supply-chain cooling-off window, so releases
newer than that are deliberately invisible.
The Makefile and CI select that file exclusively with `UV_CONFIG_FILE` (without setting
`UV_EXCLUDE_NEWER` in generated workflows), keeping `uv.toml` as the single source of
truth so stricter project cooldowns are never silently overridden.
(In `publish.yml`, `jobs.build` sets `UV_CONFIG_FILE`, while the checkout-free
`jobs.publish` job sets `UV_NO_CONFIG: "1"` because no `uv.toml` is on disk.)
This is a balanced default against newly compromised or broken releases; do not disable
the global gate to pull in a fresh package.

For an approved exception (such as a CVE fix or a first-party package you maintain), add
a package-scoped entry in `uv.toml` (for example
`exclude-newer-package = { my-pkg = "2026-12-14T18:00:00Z" }` for a third-party release,
or `false` only for a standing first-party exemption), resolve only that package with
`UV_CONFIG_FILE="$PWD/uv.toml" uv lock --upgrade-package my-pkg`, and commit `uv.toml`
and `uv.lock` together so `--locked` CI stays reproducible.
Remove time-bounded third-party exceptions once the release clears the normal window.

## Tests Pass Locally but CI Fails on a Python Version

The CI matrix runs 3.12–3.15. Most failures are version-specific syntax/stdlib use; run
the failing version locally with
`UV_CONFIG_FILE="$PWD/uv.toml" uv run --python 3.12 pytest`.

<!-- This document follows common-doc-guidelines.md.
See github.com/jlevy/practical-prose and review guidelines before editing.
-->
