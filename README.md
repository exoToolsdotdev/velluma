# Velluma

Velluma edits a website's own files in a native window. An agent can drive the same guarded, undoable commands through MCP or the CLI.

This repository is the public part of Velluma: the agent plugins, the command schema, the reference and examples. It
is exported from the private source with each release and never edited directly.

## What this repository holds

- `plugin/` and `plugin-studio/`: the agent plugins for Claude Code and Codex.
- `schema/command/v0/`: the command schema, generated from the app's code.
- `reference/`: the MCP tool list and the CLI and MCP surface.
- `examples/`: small sites to open in Velluma.
- The motion runtime, later.

Velluma is free during the beta on Linux and Windows, with no key or sign-up. The desktop app is closed source; the
plugins, schema, reference and examples in this repository are MIT licensed. Details are at
https://velluma.exotools.dev.

## Install the beta

Linux on x86_64:

```sh
curl -fsSL https://exotools.dev/velluma/install.sh | sh
```

64-bit Windows 11, in PowerShell; Windows 10 (1809) or later should work:

```powershell
irm https://exotools.dev/velluma/install.ps1 | iex
```

Velluma for Windows is not signed yet, so Windows may ask before it runs. The [download page](https://velluma.exotools.dev/download)
has the requirements and the checksums. Velluma Web, for macOS and the browser, has a [waitlist](https://velluma.exotools.dev/web).

Then open a folder:

```sh
velluma path/to/site
```

## Plugin setup

The default plugin starts the MCP server with `velluma mcp --tools direct .`, so install Velluma first and run your agent from the site folder.

Claude Code, from a clone of this repository:

```sh
claude --plugin-dir /path/to/this/repository/plugin
```

Codex, or any MCP client, without the plugin:

```sh
codex mcp add velluma -- velluma mcp --tools direct .
```

`plugin/` has four optional skills (craft references, editing, restyling, shipping), an optional critic agent and three hooks, for Claude Code and Codex. The hooks hold agent writes while the person has paused edits in the Velluma window, close the turn the window keeps open for undo when the person sends the agent a new prompt, and note when a site file is written outside Velluma. Nothing in the plugin is a required step. `plugin-studio/` is the variant for the `studio` tool profile: `velluma mcp --tools studio .`.

`velluma mcp --tools direct .` exposes five fixed tools (`search`, `view`, `edit`, `write` and `undo`) and is the default launched by `plugin/` and Connect. `velluma mcp --tools batch .` is the experimental script surface (`search`, `query`, `execute`, `write` and `undo`). Earlier profiles (`--tools agent` and `--tools lean`) remain available.

## Reference

`reference/mcp-tools.md` lists the MCP tools and their parameters. `reference/cli-mcp-surface.md` maps each CLI command to its MCP tool.

## Support development

Velluma is built and maintained by one developer. Tips fund the work:

- Ko-fi: https://ko-fi.com/exotoolsdotdev

## Issues and contact

Issues are welcome in this repository. Email: support@exotools.dev. See `CONTRIBUTING.md` for what to send.

