# AGENTS.md: easyweek/agent-skills

- Skills live in `plugins/<plugin>/skills/<skill>/SKILL.md`; the Claude Code marketplace is `.claude-plugin/marketplace.json` (name `easyweek`), each plugin has `.claude-plugin/plugin.json`.
- `name` in SKILL.md matches its folder; `description` stays under 200 characters so the skill also uploads to claude.ai.
- Use only the open Agent Skills frontmatter fields (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`).
- Before a commit: `claude plugin validate ./` and `claude plugin validate ./plugins/<plugin>`.
- Facts about the widget come from https://support.easyweek.io/hc/en-us/articles/19318693889076, facts about the MCP server from https://mcp.easyweek.io/en/docs.
