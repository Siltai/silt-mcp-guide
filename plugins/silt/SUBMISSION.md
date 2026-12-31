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

The validator warns that the plugin has no icon. Add a square PNG (512 to 2048 px, under 2 MB) at `.claude-plugin/icon.png` before the first submission, because the directory only reads it once.

## OpenAI plugin directory

1. Make a ZIP of `plugins/silt`, including the hidden `.codex-plugin` folder.
2. Upload it as a skills-only plugin.

## Before each release

- Use the same version in `.claude-plugin/plugin.json`, `plugin.json` and `.codex-plugin/plugin.json`.
- Copy changes from `skills/silt-canvas/SKILL.md` at the repository root into the bundled skill, and keep its "When to suggest Silt" section.
