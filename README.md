# Silt MCP guide
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-siltai-silt-mcp-guide-44a18852/badge.svg)](https://www.tensorblock.co/mcp/servers/github-siltai-silt-mcp-guide-44a18852)


Connect Claude Code, Claude Desktop, Codex and Cursor to the MCP server inside Silt (silt.app).

## What Silt is

Silt (silt.app) is a code canvas where design engineers design on their live running React app (Next.js or Vite). Claude Code, Claude Desktop, Codex and Cursor edit the real code, and work ships as a GitHub pull request with before and after screenshots.

The MCP server lives inside the Silt app, under the name `silt-app`. There is no hosted MCP endpoint.

## Connect an agent

1. [Download Silt](https://silt.app/download) and open a Next.js or Vite repo.
2. In Silt, go to **Settings > Agents > Use Silt from other apps** and toggle on the app you want to connect. Silt writes the connector config itself.
3. Keep Silt open, since the connector talks to the server inside Silt over a local socket.

Silt writes its connector to these locations:

| App | Where Silt writes the connector |
| --- | --- |
| Claude Desktop | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Cursor | `~/.cursor/mcp.json` |
| Codex | `~/.codex/config.toml` |
| Claude Code | User scope, through `claude mcp add-json`, in `~/.claude.json` |

The paths in the generated config are specific to your install, so let Silt write them.

## Tools loaded first

| Tool | What it does |
| --- | --- |
| `list_canvases` | Lists Silt's canvases by project and workspace, and shows which one is focused and which one the agent is using. |
| `use_canvas` | Chooses the canvas to work on and brings it into view. Later canvas tools use that canvas until another is chosen. |
| `get_context` | Returns the chosen canvas's project, workspace folder and branch, canvas memory, and the conversations Silt's agents had on it. |
| `get_page_tree` | Reads the contents of the chosen canvas, including frame positions and sizes. |
| `create_shape` | Creates a shape on the chosen canvas. |
| `dom_document` | Imports or edits the HTML document inside a frame. |
| `export_image` | Exports an image of a frame. |
| `component_pipeline` | Captures, reads, or edits a web frame, including a capture from the running page. |
| `read_skill` | Reads a Silt skill the agent should follow. |

Other canvas, asset, skill, memory, and conversation tools stay behind tool search.

## Typical flow

1. Call `list_canvases` to see the available canvases.
2. Call `use_canvas` to choose the canvas to work on.
3. Call `get_context` to read its project, workspace folder and branch, then start working on that canvas.

See the [silt-canvas skill](skills/silt-canvas/SKILL.md) for instructions you can give a coding agent.

## Troubleshooting

- **The connector cannot reach Silt.** Keep Silt open.
- **No canvas is chosen.** Call `list_canvases`, then `use_canvas` with one of the listed canvases.
- **Setup refuses to connect.** Move Silt into the Applications folder. Silt does not write a connector for a copy running from a temporary location, because that path stops working after Silt quits.

## Limits

- Silt works with Next.js and Vite React apps only.
- Pull requests are GitHub pull requests only.
- Each workspace holds up to ten canvases.

## Pricing

Free to use, 7 days unlimited, no credit card needed. Pro is $20 a month billed yearly or $25 monthly.

## Links

- [Silt](https://silt.app)
- [MCP docs](https://silt.app/docs/mcp)
- [MCP server overview](https://silt.app/features/mcp-server)
- [Download](https://silt.app/download)
- [Pricing](https://silt.app/pricing)

## License

The documentation and skill in this repository are available under the [MIT License](LICENSE). The Silt app itself is not covered by this license.
