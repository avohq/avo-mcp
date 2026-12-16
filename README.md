# Avo skills and MCP

mcp-name: io.github.avohq/avo

This repository is the home of the **Avo MCP** and the [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) that make it better to work with.

- The **Avo MCP server** (`https://mcp.avo.app/mcp`) lets Claude, Codex, Cursor, Gemini, and other MCP clients read and edit your [Avo](https://www.avo.app) tracking plan.
- The **skills** teach your agent how to design tracking well: how to read a tracking plan, follow the patterns it already has, and ask the right questions before adding anything.

## What you can do here

| You want to | Start with | Needs Avo |
|---|---|---|
| Find the conventions your tracking plan already follows and turn them into a data design skill for your team | [`tracking-plan-patterns`](#tracking-plan-patterns-learn-your-plans-patterns-and-get-a-design-skill-of-your-own) | No |
| Connect your agent to your Avo tracking plan | [Installing the Avo MCP server](#installing-the-avo-mcp-server) | Yes |
| Get the server and all the skills in one step | [Use as a Claude Code plugin](#use-as-a-claude-code-plugin) | Yes |
| Explore your plan and design tracking for a new feature | [`data-designer`](#data-designer--work-with-an-existing-avo-tracking-plan) | Yes |
| Start a tracking plan from scratch | [`data-designer-new-plan`](#data-designer-new-plan--bootstrap-a-brand-new-avo-tracking-plan) | Yes |
| Use the skills on their own | [Install skills only (no plugin)](#install-skills-only-no-plugin) | No |

## With Avo, and without

You can use the skills with or without Avo. `tracking-plan-patterns` reads a tracking plan in whatever format it lives in: a spreadsheet, a Confluence or Notion page, Amplitude, Mixpanel, Segment Protocols, or the track calls in your code. The data design skill it writes for your team works in that same format.

Some parts of the skills are specific to Avo. `data-designer` and `data-designer-new-plan` read and write your plan through the Avo MCP, and all three skills use Avo's branches, naming rules and validation when they are there.

The skills work best together with Avo. A skill guides the design. Avo governs the plan after that: it enforces your naming rules, reviews every change on a branch, and validates the data your product sends against the plan.

Each skill is a self-contained directory with a `SKILL.md` (instructions and metadata) and bundled resources. Your agent loads a skill when a request calls for it.

## Installing the Avo MCP server

The Avo MCP server is a remote, OAuth-protected HTTP server at `https://mcp.avo.app/mcp`. Add it to your MCP client:

**Claude Code (CLI)**

```bash
claude mcp add --transport http avo https://mcp.avo.app/mcp
```

You'll sign in through the browser on first use. The first time you make a change, you'll also get a one-time read → write re-auth prompt.

**Claude.ai / Claude Desktop**

Add a custom connector pointing at `https://mcp.avo.app/mcp` (Settings → Connectors → Add custom connector). Authenticate when prompted.

**Cursor and other MCP clients**

Add a remote (streamable HTTP) MCP server to your client's config:

```json
{
  "mcpServers": {
    "avo": { "type": "http", "url": "https://mcp.avo.app/mcp" }
  }
}
```

> If you install the Claude Code **plugin** (below), it registers this server for you — these steps are for connecting the server directly (other clients, or Claude Code without the plugin).

## Skills

### `data-designer` — Work with an existing Avo tracking plan

Explore, search, and design against an existing Avo tracking plan: look events / properties / metrics up by name, id, meaning, or structural filter; review, prioritize, and implement branches; design tracking for a new feature or PRD against what already exists; make small branch edits; and combine Avo with a connected data MCP (Amplitude, Mixpanel, PostHog, BigQuery, Snowflake, Databricks, Redshift) to diagnose tracking gaps. Designs can start from the events or from the journey (screens in order, from Figma, screenshots or an Avo journey), and return a journey table that pastes into a sheet or a doc.

- Path: [`skills/data-designer/`](skills/data-designer/) (`SKILL.md` plus `references/` it loads when a request needs them)

### `data-designer-new-plan` — Bootstrap a brand-new Avo tracking plan

Bootstrap a tracking plan from scratch in an empty or near-empty workspace: run a purpose meeting (problems, goals, metrics, key funnels), agree a naming convention, and seed the first categories and `start → milestone → complete` events with event / user / system properties and constraints — then create a branch.

- Path: [`skills/data-designer-new-plan/`](skills/data-designer-new-plan/)

### `tracking-plan-patterns`: Learn your plan's patterns and get a design skill of your own

Read any tracking plan in any format (Avo, Amplitude, Mixpanel, Segment Protocols, a spreadsheet, a Confluence or Notion page, journeys and screen flows, or the track calls in your code), find the rules it already follows with evidence for each, report where it breaks them, and write your team a data design skill that designs new tracking in those patterns. Works with or without Avo.

- Path: [`skills/tracking-plan-patterns/`](skills/tracking-plan-patterns/) (`SKILL.md` plus `reading/` notes per source)

## Use as a Claude Code plugin

This repo is also a Claude Code plugin marketplace. Installing the `avo` plugin bundles all three skills **and** registers the Avo MCP server (`https://mcp.avo.app/mcp`) in one step:

```bash
claude plugin marketplace add avohq/avo-mcp
claude plugin install avo@avo-mcp
```

The plugin's layout:

- `.claude-plugin/marketplace.json` — the marketplace manifest (lists the `avo` plugin)
- `.claude-plugin/plugin.json` — the `avo` plugin manifest
- `.mcp.json` — registers the Avo MCP server
- `skills/` — the three skills, auto-discovered when the plugin is installed

## Install skills only (no plugin)

To use the skills without the plugin / MCP registration, copy a skill directory into your personal or project skills folder:

```bash
cp -R skills/data-designer ~/.claude/skills/data-designer
cp -R skills/data-designer-new-plan ~/.claude/skills/data-designer-new-plan
cp -R skills/tracking-plan-patterns ~/.claude/skills/tracking-plan-patterns
```

## Writing model

All writes happen on a branch, never on `main`; the MCP never merges — merging a branch into `main` is always a human step in the Avo web app.

The tool definitions the server sends on connect are kept short so that every MCP client sees every tool. The fields each item type accepts are fetched on demand: call `describe_tool()` for an overview of every tool and `describe_tool(tool:"save_items", type:"<type>", op:"<op>")` for the fields of an item type before writing it. Each `save_items` item has the shape `{op, type, id?, name?, tempId?, fields?}` with snake_case item types (`event_variant`, `property_bundle`, `group_type`, …); the camelCase spellings still work but are deprecated.

## Learn more

Docs:

- [Avo MCP overview](https://www.avo.app/docs/reference/avo-mcp/overview) and the [Avo MCP tools reference](https://www.avo.app/docs/reference/avo-mcp/tools)
- [Adopting Avo with AI agents](https://www.avo.app/docs/adopting-avo-with-ai-agents)
- [Governing AI-generated analytics with your tracking plan](https://www.avo.app/docs/adopting-avo-with-ai-agents/governing-ai-generated-analytics)
- [Naming conventions](https://www.avo.app/docs/data-design/best-practices/naming-conventions) and the [tracking plan audit rules](https://www.avo.app/docs/audit/rules) that enforce them

Blog posts:

- [Your AI doesn't remember your tracking plan. The Avo MCP does.](https://www.avo.app/blog/your-ai-doesnt-remember-your-tracking-plan-the-avo-mcp-does)
- [Stop your AI coding agents from breaking analytics tracking](https://www.avo.app/blog/stop-ai-breaking-analytics)
- [Govern your data. Your agents depend on it.](https://www.avo.app/blog/govern-your-data-your-agents-depend-on-it)
- [Introducing Guardrails: Codify standards for data design](https://www.avo.app/blog/guardrails-codify-standards-for-data-design)

## Source

This repo is the source of truth for these skills. Avo's internal tooling syncs them from here (there's no build step to run in this repo). For the canonical, always-current Avo MCP tool list, see the [Avo MCP tools reference](https://www.avo.app/docs/reference/avo-mcp/tools).

## License

The contents of this repository — the `data-designer`, `data-designer-new-plan` and `tracking-plan-patterns` Agent Skills and the plugin manifest and configuration — are released under the [MIT License](./LICENSE).

This covers **only the files in this repository**. It grants no rights to the Avo MCP server (`https://mcp.avo.app/mcp`), the Avo web application, Avo SDKs, or any other Avo software or service — these are separate works, governed by Avo's [Terms of Service](https://www.avo.app/l/terms) and your agreement with Avo.
