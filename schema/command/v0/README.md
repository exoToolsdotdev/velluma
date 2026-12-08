# Command schema v0

The tools `velluma mcp` lists over stdio, one file per profile. A release captures them from its packaged binary with
`initialize` and `tools/list`; between releases, main refreshes them from the frozen catalog fixtures:

| File | Command | Tools |
| --- | --- | --- |
| `agent.tools.json` | `velluma mcp --tools agent <site>` | 32 |
| `all.tools.json` | `velluma mcp --tools all <site>` (the default) | 126 |
| `studio.tools.json` | `velluma mcp --tools studio <site>` | 12 |

`velluma mcp --tools code <site>` lists seven tools and has no file of its own: `search` and `execute`, which reach every
tool in `all.tools.json`, and five it also offers directly, `write` (files in one undoable change), `undo` and `history`
(take a change back, list the receipts), `render` (pages at a phone and a desktop width) and `directions` (three
candidate first screens for a new site).

`protocol.json` holds the protocol version and server capabilities from `initialize`. `SHA256SUMS` covers every file
here. A version 0 schema can change between beta releases; each release replaces these files with its own capture.
