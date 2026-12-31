# Submission notes (internal)

Internal notes for the Silt team. Plugin users can ignore this file.

Submit after this folder is on `main`. This is a skills-only plugin: it has no MCP server configuration, hooks, scripts or binaries.

## Claude directory

1. Open https://claude.ai/directory/manage.
2. Choose **Submit new > Plugin bundle**.
3. Enter:
   - Repository: `Siltai/silt-mcp-guide`
   - Plugin path: `plugins/silt`
   - Branch: `main`

Before submitting, run `claude plugin validate ./plugins/silt` from the repository root.

The directory finds the icon at `.claude-plugin/icon.png`. It may only read it on the first save or submission, so check the icon before then.

## OpenAI plugin directory

1. Make a ZIP of `plugins/silt`, including the hidden `.codex-plugin` folder.
2. Upload it as a skills-only plugin.

The listing text and icon (`assets/icon.png`) come from `extensions.com.openai.interface` in `plugin.json`. `.codex-plugin/plugin.json` holds the same values as a fallback. OpenAI does not currently support adding an MCP server to an existing skills-only plugin.

## Before each release

- Use the same version in `.claude-plugin/plugin.json`, `plugin.json` and `.codex-plugin/plugin.json`.
- Keep `skills/silt-canvas/SKILL.md` at the repository root and the bundled copy identical.
- Keep the OpenAI listing fields the same in `plugin.json` and `.codex-plugin/plugin.json`.
