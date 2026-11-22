# Command schema v0

The tools `velluma mcp` lists over stdio, captured from the released `velluma 0.1.0-beta.2` binary with `initialize`
and `tools/list`, one file per profile:

| File | Command | Tools |
| --- | --- | --- |
| `agent.tools.json` | `velluma mcp --tools agent <site>` | 26 |
| `all.tools.json` | `velluma mcp --tools all <site>` (the default) | 113 |
| `studio.tools.json` | `velluma mcp --tools studio <site>` | 12 |

`protocol.json` holds the protocol version and server capabilities from `initialize`. `SHA256SUMS` covers every file
here. A version 0 schema can change between beta releases; each release replaces these files with its own capture.
