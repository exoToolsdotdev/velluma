# Velluma

Velluma edits a website's own files in a native window. An agent can drive the same guarded, undoable commands through MCP or the CLI.

This repository is the public part of Velluma, a paid and supported product: the agent plugins, the command schema,
the reference and examples. It is exported from the private source with each release and never edited directly.

## What this repository holds

Everything here is MIT licensed.

- `plugin/` and `plugin-studio/`: the agent plugins for Claude Code and Codex.
- `schema/command/v0/`: the command schema, generated from the app's code.
- `reference/`: the MCP tool list and the CLI and MCP surface.
- `examples/`: small sites to open in Velluma.
- The motion runtime, later.

The app itself is a paid product with a 7-day trial and passes of 6 months, 12 months or forever. It runs on Linux today; Windows arrives as a free update for every pass. Details are at https://velluma.exotools.dev. The app's source is closed.

## Install the trial

```sh
curl -fsSL https://exotools.dev/velluma/install.sh | sh
```

Then open a folder:

```sh
velluma path/to/site
```

## Plugin setup

The plugins start the MCP server with `velluma mcp --tools agent .`, so install Velluma first and run your agent from the site folder.

Claude Code, from a clone of this repository:

```sh
claude --plugin-dir /path/to/this/repository/plugin
```

Codex, or any MCP client, without the plugin:

```sh
codex mcp add velluma -- velluma mcp --tools agent .
```

`plugin/` has the skills, the critic agent and the safety hooks for Claude Code and Codex. `plugin-studio/` is the variant for the `studio` tool profile: `velluma mcp --tools studio .`.

## Reference

`reference/mcp-tools.md` lists the MCP tools and their parameters. `reference/cli-mcp-surface.md` maps each CLI command to its MCP tool.

## Support development

Velluma is built and maintained by one developer. A pass from https://velluma.exotools.dev funds the work, and so do
tips:

- Ko-fi: https://ko-fi.com/exotoolsdotdev

## Issues and contact

Issues are welcome in this repository. Email: support@exotools.dev. See `CONTRIBUTING.md` for what to send.

