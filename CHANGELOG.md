# Changelog

Changes to this repository's contents, by Velluma version. The format follows Keep a Changelog 1.1.0. Versions follow
Semantic Versioning 2.0.0; the command schema keeps its own major version in its path (`schema/command/v0`).

## [0.1.0-beta.5] - 2026-11-26

### Added

- `look` in the `all` and `agent` tool lists: phone and desktop crops of a page or section, with its hierarchy, style
  owners, failed checks and the element and page digest the edit tools take.

### Changed

- The command schema is captured from Velluma 0.1.0-beta.5 (`all` lists 121 tools).
- The `agent` list carries `look` in place of `find_elements`, which stays in `all` and runs through `more`.
- The website build, edit and restyle skills and the website critic start from `look` and check the result with it.
- The CLI and MCP reference describes the command surface only.

## [0.1.0-beta.2] - 2026-11-22

### Added

- First public release, for Velluma 0.1.0-beta.2: the agent plugins for Claude Code and Codex, the command schema
  (`schema/command/v0`: the agent, all and studio tool lists and the protocol), the MCP and CLI reference, and two
  example sites.
