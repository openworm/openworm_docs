# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, etc.) when working with code in this repository. `CLAUDE.md` is a gitignored local stub that just imports this file.

## Overview

Source for the OpenWorm documentation site, <https://docs.openworm.org>. It is an MkDocs site (`mkdocs-material` theme) built from the Markdown files in `docs/`. The only code is `build.py`, which generates one page (the OpenWorm repository index) from GitHub metadata before MkDocs runs.

## Commands

The Makefile calls `python` by default; pass `PYTHON=` to use a specific interpreter (e.g. `make build PYTHON=/path/to/env/bin/python`).

```bash
make install        # pip install -r requirements.txt
make check          # black --check + flake8 (max line 88, ignore E203) on build.py only
make build          # python build.py, then mkdocs build -> site/
make build-mkdocs   # mkdocs build only (no GitHub API calls)
make serve          # make build, then mkdocs serve on http://127.0.0.1:8000
```

There is no test suite: `make check` lints `build.py` only, and CI's real check is that `make build` succeeds.

`make build` works without any setup. If `GITHUB_TOKEN` is not set, `build.py` makes no GitHub API calls and writes a placeholder `docs/Community/repositories.md` saying no token was found. With a token it generates the real page, which takes a few minutes for the 100+ repos in the org. `REPO_METADATA_SHAS` is optional (CI sets it). `make install` needs the Cairo library and `pkg-config` installed first (for `pycairo`); see the README.

## Architecture

### Generated repository page (`build.py`)

- `build.py` walks every repo in the GitHub `OpenWorm` org and reads root files named `.openworm.*`, for example this repo's own `.openworm.yml`.
  - A `.yml` file is rendered through `resources/repos.md.template` (Jinja2).
  - A `.md` file is included verbatim.
  - `parent`/`children` keys build a dependency graph.
- With no `GITHUB_TOKEN` it only writes a placeholder `repositories.md` and returns. The anonymous API limit (60 calls an hour) is far too low for a full run, so it doesn't attempt one.
- All GitHub access must go through the PyGithub client so the token applies. A plain `requests` call is unauthenticated and uses up the anonymous limit.
- It writes two outputs, both generated and gitignored in `docs/Community/.gitignore`:
  - `docs/Community/repositories.md`
  - `docs/Community/repos-graph.html`, a Plotly graph embedded in that page by an iframe
- If `$REPO_METADATA_SHAS` is set, it also writes the metadata file SHAs there. CI uses that file to skip redeploying when nothing has changed.

### Navigation and links

- The site navigation is set explicitly in `mkdocs.yml`'s `nav:`. A new page must be added there or it won't appear in the menus. (`Live-Video-Protocol.md` is currently outside the nav.)
- Enabled Markdown extensions: `toc` (with permalinks), `admonition` (`!!! note "Title"` boxes, using the Material types such as `note`, `info`, `tip`, `warning`, `danger`), `pymdownx.details` (collapsible `???` / `???+` boxes) and `pymdownx.superfences`.
- Directory names under `docs/` are capitalised (`Projects/`, `Community/`, `Resources/`), and URLs are case-sensitive on the deployed site.
- **Link to other pages with relative `.md` paths** (`[c302](c302.md)`, `[history](../fullhistory.md)`), not directory-style URLs like `fullhistory/`. MkDocs checks and rewrites `.md` links. Directory-style ones resolve relative to the current page's URL and return 404 from any page that isn't at the site root (fixed across 6 pages in commit b843372).

### CI / deployment (`.github/workflows/mkdocs.yml`)

- Runs on push and on PRs to `master` and `development`: `make check`, then `make build`.
- **PRs**: a preview is built with `site_url` set to `https://docs.openworm.org/preview/<branch>/` (non-alphanumeric characters other than `-` in the branch name become `-`), pushed to `preview/<branch>/` on the `gh-pages` branch, and its URL is posted as a PR comment. The preview is removed when the PR closes. PRs from forks get a read-only token, so they can't push a preview.
- **Pushes to `master`**: `site/` is deployed to `gh-pages` with `ghp-import`. The `preview/` directory is backed up and restored around the deploy so open PR previews survive.
- There is no scheduled trigger, so metadata changes in other repos only show up on the next build of this repo. The site was once hosted on Read the Docs; `docs/readthedocs.yml` is a leftover from that.

### Other files

- `show-gh-actions-logs.py` is a maintainer debugging script that reads a token from `~/.gh-token` and shows why recent CI runs deployed.
- `github.auth` is gitignored and may hold a maintainer's local GitHub token; nothing in the repo reads it. Never commit or print it.
- `site/` is build output and is gitignored.
