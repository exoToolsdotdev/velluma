# Command schema v0

The tools `velluma mcp` lists over stdio, one file per profile. A release captures them from its packaged binary with
`initialize` and `tools/list`; between releases, main refreshes them from the frozen catalog fixtures:

| File | Command | Tools |
| --- | --- | --- |
| `agent.tools.json` | `velluma mcp --tools agent <site>` | 33 |
| `all.tools.json` | `velluma mcp --tools all <site>` (the default) | 133 |
| `direct.tools.json` | `velluma mcp --tools direct <site>` | 5 |
| `studio.tools.json` | `velluma mcp --tools studio <site>` | 12 |

`velluma mcp --tools code <site>` lists seven tools and has no file of its own: `search` and `execute`, which reach every
tool in `all.tools.json`, and five it also offers directly, `write` (files in one undoable change), `undo` and `history`
(take a change back, list the receipts), `render` (pages at a phone and a desktop width) and `directions` (three
candidate first screens for a new site).

`velluma mcp --tools lean <site>` lists thirteen tools in under 4,000 tokens and has no file of its own either: nine
it offers directly (`brief`, `look`, `render`, `write`, `style`, `apply`, `check`, `undo`, `history`), `find`, which
names the tool for a task in plain words, `read` and `change`, which run any tool in `all.tools.json`, and `execute`.

`velluma mcp --tools direct <site>` (the default launched by `plugin/` and `velluma` Connect) exposes five fixed tools
(`search`, `view`, `edit`, `write`, `undo`) with `listChanged: false` and closed argument schemas.
`velluma mcp --tools batch <site>` is the experimental five-tool script surface (`search`, `query`, `execute`, `write`,
`undo`) sharing the same observation and transactional single-Undo engine.

`protocol.json` holds the protocol version and server capabilities from `initialize`. `SHA256SUMS` covers every file
here. A version 0 schema can change between beta releases; each release replaces these files with its own capture.
