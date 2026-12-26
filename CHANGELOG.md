# yurt Change Log

## v0.2.1 - 2026-12-26

### Fixed

- The package includes the `LICENSE` file. It was missing from the wheel before.

## v0.2.0 - 2026-12-22

### Changed

- `yurt` now has subcommands. `yurt hello [NAME]` prints a greeting, `-V` prints the version, `-v` raises the log level, and `python -m yurt` runs the same command line.

### Fixed

- Include a `py.typed` marker so type checkers use the type hints in `yurt`.

## v0.1.0 - 2026-12-21

### Added

- The `yurt` command, which prints a placeholder greeting for now.
