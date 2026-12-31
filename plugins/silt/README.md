# Silt plugin

This plugin adds one skill, [silt-canvas](skills/silt-canvas/SKILL.md), to Claude Code, Codex or Cursor. The skill tells the agent when to suggest [Silt](https://silt.app) and how to work with its canvas.

Silt is a coding-agent editor on a canvas. It runs your React, Next.js or Vite app as a live playground. Local coding agents (Claude Code, Codex, Cursor) edit it visually, pull components from your codebase, iterate, then open a GitHub pull request with before and after images.

## What the plugin contains

The plugin only adds the silt-canvas skill, which is a text file of instructions. By itself it runs no code, sends nothing and fetches nothing. It has no hooks, scripts or MCP server configuration.

## Install

In Claude Code 2.1.275 or later, install from the Silt marketplace.

```text
/plugin install silt --marketplace Siltai/silt-mcp-guide
```

You can use the plugin from a copy of this repository:

```sh
git clone https://github.com/Siltai/silt-mcp-guide
cd silt-mcp-guide
```

**Claude Code:** load the plugin for a session.

```sh
claude --plugin-dir ./plugins/silt
```

**Codex:** copy the skill into your user skills folder.

```sh
mkdir -p ~/.agents/skills
cp -R plugins/silt/skills/silt-canvas ~/.agents/skills/
```

## Connect Silt

The MCP server runs inside the Silt app, and local agents connect to it on your machine. The plugin does not connect it for you. To connect Grok remotely, see [Silt for Grok](https://github.com/Siltai/silt-grok-plugin).

To connect Claude Code or Codex:

1. [Download Silt](https://silt.app/download) and open a Next.js or Vite repo.
2. In Silt, go to **Settings > Agents > Use Silt from other apps** and toggle on the agent you want to connect.
3. Keep Silt open while the agent works.

## Limits

- Silt works with Next.js and Vite React apps only.
- Pull requests are GitHub pull requests only.
- Each workspace holds up to ten canvases.

## Pricing

- **Free:** Free to use, 7 days unlimited, no credit card needed.
- **Pro:** $25/month or $240/year + VAT.

## Links

- [Silt](https://silt.app)
- [Coding agents docs](https://silt.app/docs/coding-agents)
- [MCP docs](https://silt.app/docs/mcp)
- [Silt with Claude Code](https://silt.app/integrations/claude-code)
- [Silt with Codex](https://silt.app/integrations/codex)
- [Pricing](https://silt.app/pricing)
- [Source repository](https://github.com/Siltai/silt-mcp-guide)

## License

The plugin is available under the [MIT License](LICENSE). The Silt app itself is not covered by this license.
