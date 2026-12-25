# Knowledge: Cloudflare

Agent-oriented reference notes for overlapping Cloudflare architectural options and the announcements behind them, backed by daily announcement inboxes filtered from [garysassano/news-archive](https://github.com/garysassano/news-archive).

Maintenance rules for agents are in [AGENTS.md](AGENTS.md).

## Topics

| Topic                        | Curated Reference                                 | Announcement Inbox                       | Scope                                                                                                                                                                                                          |
| ---------------------------- | ------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model Context Protocol (MCP) | [topics/mcp/](topics/mcp/README.md)               | [news/mcp.md](news/mcp.md)               | Cloudflare-hosted MCP servers (`mcp.cloudflare.com`), custom MCP on Workers (`agents`, `workers-oauth-provider`, Code Mode), and Access MCP Server Portals                                                     |
| Agents SDK & Agent Runtimes  | [topics/agents-sdk/](topics/agents-sdk/README.md) | [news/agents-sdk.md](news/agents-sdk.md) | Core Agents SDK on Durable Objects (`agents`), durable agent harnesses (`Think`, `Pi`, `OpenCode`, `Codex`, `Nanocode`), and sandboxes (`@cloudflare/computer`, `@cloudflare/sandbox`, `@cloudflare/codemode`) |

## How curated notes and announcement inboxes work together

- **`topics/<topic>/`** holds hand-curated, source-verified decision matrices, Cloudflare name mappings, and per-model timelines (`| Date | Item | Cloudflare Changelog | Cloudflare Blog | Cloudflare Docs | Notes |`). Automation never modifies these files.
- **`news/<topic>.md`** holds every Cloudflare Developer Changelog post matching `news/filters.yaml`, updated daily from `garysassano/news-archive`. Posts already cited in `topics/<topic>/` are automatically recognized as ✅; newly discovered posts land as 🆕 and post a comment on the rolling `Cloudflare announcements triage` issue (labelled `tracking`).

See [news/README.md](news/README.md) for the triage workflow and status legend.
