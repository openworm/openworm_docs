# openworm_docs

Documentation for OpenWorm, hosted at <https://docs.openworm.org>.

[![Make Documentation][CI-badge]][CI]

The site is built with [MkDocs] from the markdown files in [docs/](docs/); the
navigation is defined in [mkdocs.yml](mkdocs.yml). Merging changes to `master`
automatically rebuilds the site and publishes it to <https://docs.openworm.org>
via GitHub Pages. More information on contributing to this documentation is
available at [docs.openworm.org/community][Contributing] (which is generated
from [docs/community.md][Contributing-local]).

For information on OpenWorm itself and contributing in general, see
<https://openworm.org> and [getting involved].

[MkDocs]: https://www.mkdocs.org
[Contributing]: https://docs.openworm.org/community/#contributing-to-the-openworm-documentation
[Contributing-local]: docs/community.md
[getting involved]: https://openworm.org/get_involved.html
[CI-badge]: https://github.com/openworm/openworm_docs/actions/workflows/mkdocs.yml/badge.svg
[CI]: https://github.com/openworm/openworm_docs/actions/workflows/mkdocs.yml

## Building

Every push and pull request to `master` or `development` is built by
[GitHub Actions][CI]:

- **Pull requests** from branches in this repository get a preview of the
  built site at `https://docs.openworm.org/preview/<branch-name>/` (characters
  other than letters, digits and `-` in the branch name become `-`). The link is
  posted as a comment on the PR, and the preview is removed when the PR is
  closed. Pull requests from forks can't get a preview, because GitHub doesn't
  give them permission to push to `gh-pages`.
- **Pushes to `master`** are deployed to the `gh-pages` branch, which serves
  <https://docs.openworm.org>.

Each build also regenerates the [Repos page](https://docs.openworm.org/Community/repositories/)
from metadata in the OpenWorm GitHub repositories (root files matching
`.openworm.*`, such as this repo's [.openworm.yml](.openworm.yml)). Metadata
changes in other repositories are picked up the next time this repository is
built.

### Local development

Requirements:

- `python` (including `pip`)
- `make` or `pymake` (`pip install py-make`)
- the Cairo graphics library and `pkg-config`, needed to install `pycairo`
  (for example `brew install cairo pkg-config` on macOS, or
  `apt install libcairo2-dev pkg-config` on Debian/Ubuntu)

```
(py)make install        # installs other dependencies
(py)make check          # lints build.py (black, flake8)
(py)make build          # generates the Repos page (see below), then builds site/
(py)make serve          # runs make build, then hosts the site at http://127.0.0.1:8000
```

`make build` runs `build.py`, which generates the Repos page from the GitHub API.
Without a `GITHUB_TOKEN` in the environment it skips the API and writes a short
placeholder page instead, so the rest of the site still builds. To generate the
real page locally:

```
export GITHUB_TOKEN=<your token>
make serve
```
