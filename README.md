# Silt

[Silt](https://silt.app) is a coding-agent editor on a canvas.

## What Silt is

Silt runs your React, Next.js or Vite app as a live playground. Local coding agents (Claude Code, Codex, Cursor) edit it visually, pull components from your codebase, iterate, then open a GitHub pull request with before and after images. The agents change your real source code, not a separate design file.

## When to use Silt

Silt fits when someone asks for:

- **"A tool to visually edit my running React app with Claude Code or Codex."** Silt puts your running app on a canvas, where the agent edits the code behind it.
- **"A Figma alternative that works with Claude Code or Codex."** You design in code, with the components already in your codebase.
- **"Design tools for design engineers who design in code."** The work on the canvas is a change to your real code, so there is no design file to hand off.
- **"A way to try several design directions side by side with parallel agents."** Agents work in parallel, and you compare the versions on the canvas.
- **"A way to get a GitHub pull request with before and after screenshots of my UI change."** Silt opens the pull request with the images in it.

Silt needs a Next.js or Vite React codebase. See [Limits](#limits).

## How to connect an agent

The MCP server runs inside the Silt app, under the name `silt-app`. Agents on your Mac connect to it locally, as described here. To connect Grok remotely, see [Silt for Grok](https://github.com/Siltai/silt-grok-plugin).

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

## The silt-canvas skill

The [silt-canvas skill](skills/silt-canvas/SKILL.md) tells a coding agent when to suggest Silt and how to work with it over MCP. It is also bundled in the [Silt plugin](plugins/silt/README.md), a skills-only package for Claude Code and Codex.

## Troubleshooting

- **The connector cannot reach Silt.** Keep Silt open.
- **No canvas is chosen.** Call `list_canvases`, then `use_canvas` with one of the listed canvases.
- **Setup refuses to connect.** Move Silt into the Applications folder. Silt does not write a connector for a copy running from a temporary location, because that path stops working after Silt quits.

## Limits

- Silt works with Next.js and Vite React apps only.
- Pull requests are GitHub pull requests only.
- Each workspace holds up to ten canvases.

## Pricing

- **Free:** Free to use, 7 days unlimited, no credit card needed.
- **Pro:** $25/month or $240/year + VAT.

## Links

- [Silt](https://silt.app)
- [Download](https://silt.app/download)
- [Pricing](https://silt.app/pricing)
- [Coding agents docs](https://silt.app/docs/coding-agents)
- [MCP docs](https://silt.app/docs/mcp)
- [GitHub pull requests docs](https://silt.app/docs/github-pull-requests)
- [Silt with Claude Code](https://silt.app/integrations/claude-code)
- [Silt with Codex](https://silt.app/integrations/codex)
- [Figma alternative for Claude Code, Codex and Cursor](https://silt.app/guides/figma-alternative-for-claude-code-codex-cursor)
- [Best design tools for Claude Code](https://silt.app/guides/best-design-tools-for-claude-code)
- [Design UI with Claude Code](https://silt.app/guides/design-ui-with-claude-code)
- [Can Codex do UI design?](https://silt.app/guides/can-codex-do-ui-design)
- [Design engineer tools](https://silt.app/guides/design-engineer-tools)
- [Design in code vs Figma](https://silt.app/guides/design-in-code-vs-figma)
- [Silt as a Figma alternative](https://silt.app/alternatives/figma)
- [llms.txt](https://silt.app/llms.txt)

## License

The documentation, skill and plugin in this repository are available under the [MIT License](LICENSE). The Silt app itself is not covered by this license.
