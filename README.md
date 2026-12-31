# yurt

[![Tests](https://github.com/FlavioAmurrioCS/yurt/actions/workflows/main.yaml/badge.svg?branch=main)](https://github.com/FlavioAmurrioCS/yurt/actions/workflows/main.yaml?query=branch%3Amain)
[![PyPI - Version](https://img.shields.io/pypi/v/yurt.svg)](https://pypi.org/project/yurt)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/yurt.svg)](https://pypi.org/project/yurt)

A Python command-line tool.

## Installation

```sh
uv tool install yurt
# or
pipx install yurt
```

## Usage

```console
$ yurt hello
Hello, world!
$ yurt hello Ana
Hello, Ana!
$ yurt --help
```

`python -m yurt` works the same way.

## Development

`.config/mise/config.toml` pins the tools.

```sh
mise install
mise run setup  # sync vale styles, install the git hooks
mise run lint   # every pre-commit hook on every file
mise run test
```

## Changelog and releases

[changie](https://changie.dev) generates `CHANGELOG.md`. Don't edit it by
hand.

- **Add an entry** for every user-facing change with `changie new`. It writes
  a file to `.changes/unreleased/`. The `changelog-check` hook requires one
  when a branch changes `src/`. Changes to docs, tests or CI don't need one.
- **The entry kinds set the next version.** Removed is a major bump. Added,
  Changed and Deprecated are minor. Fixed and Security are patch.
- **Releases happen automatically.** When entries reach `main`,
  `prepare-release.yaml` opens or updates a `chore(release): vX.Y.Z` PR. It
  updates the changelog and sets the version in `pyproject.toml` and
  `uv.lock`. Merging it makes `release.yaml` tag the merge commit, create the
  GitHub Release, and publish the package to PyPI.
- **To pick the version,** run the workflow by hand:
  `gh workflow run prepare-release.yaml -f version=minor`.
- **Locally,** `mise run release [version]` does the same roll-up.

## License

`yurt` is distributed under the terms of the [MIT](LICENSE) license.
