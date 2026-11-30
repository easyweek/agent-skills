# EasyWeek Agent Skills for Claude Code, Cursor, Codex and GitHub Copilot

Ready skills that teach your coding agent to work with [EasyWeek](https://easyweek.io/business), the online booking software for service businesses:

| Skill | What the agent does |
| --- | --- |
| [add-easyweek-booking](plugins/easyweek-booking/skills/add-easyweek-booking/SKILL.md) | Adds EasyWeek online booking to your website: a floating "Book now" button, your own booking buttons, a booking form inside a page or a full booking page. Works for plain HTML, Next.js, React, Vue, Nuxt, Astro, WordPress themes, Shopify themes, Laravel, Django and Rails |
| [connect-easyweek-mcp](plugins/easyweek-mcp/skills/connect-easyweek-mcp/SKILL.md) | Connects the [EasyWeek MCP server](https://github.com/easyweek/easyweek-mcp) to Claude Code, Cursor, VS Code, claude.ai or ChatGPT, so you manage bookings, clients and staff from your assistant |

The skills follow the open [Agent Skills](https://agentskills.io) format: a folder with a `SKILL.md`.

## Claude Code

```text
/plugin marketplace add easyweek/agent-skills
/plugin install easyweek-booking@easyweek
/plugin install easyweek-mcp@easyweek
```

Then ask: "Add EasyWeek online booking to this site" or "Connect EasyWeek MCP". You can also call a skill directly: `/easyweek-booking:add-easyweek-booking`.

From a shell:

```bash
claude plugin marketplace add easyweek/agent-skills
claude plugin install easyweek-booking@easyweek
```

## Codex, GitHub Copilot, Cursor and other agents

Copy a skill folder into the skills folder of your project or your home directory:

```bash
git clone https://github.com/easyweek/agent-skills.git
mkdir -p .agents/skills
cp -r agent-skills/plugins/easyweek-booking/skills/add-easyweek-booking .agents/skills/
cp -r agent-skills/plugins/easyweek-mcp/skills/connect-easyweek-mcp .agents/skills/
```

Codex reads `.agents/skills` and `~/.agents/skills`; GitHub Copilot reads `.github/skills`, `.claude/skills` and `.agents/skills`. Check the documentation of your agent for its folder.

## claude.ai and the Claude apps

Zip a skill folder so that the folder itself is the top entry, then upload it in Customize › Skills:

```bash
cd agent-skills/plugins/easyweek-booking/skills
zip -r add-easyweek-booking.zip add-easyweek-booking
```

## No skill support?

Every EasyWeek repository has an `AGENTS.md` that coding agents read by themselves:

- [easyweek/widget-example-integration](https://github.com/easyweek/widget-example-integration): booking widget for any website
- [easyweek/booking-widget-react](https://github.com/easyweek/booking-widget-react): React and Next.js
- [easyweek/wordpress-booking-plugin](https://github.com/easyweek/wordpress-booking-plugin): WordPress
- [easyweek/easyweek-mcp](https://github.com/easyweek/easyweek-mcp): MCP server

## About EasyWeek

EasyWeek is online booking and business management software for beauty salons, barbershops, nail and lash studios, massage and spa, clinics, fitness and yoga studios, schools and rentals. More than 50,000 users run their bookings, clients, payments and reminders in it. Online booking is part of every plan, the [free one](https://easyweek.io/business/free) included. All features: [github.com/easyweek](https://github.com/easyweek).

## License

[MIT](LICENSE). EasyWeek is a registered trademark of EasyWeek GmbH.
