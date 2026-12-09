# Upwink for coding agents

**Someone clicks a spot on your site. Your agent fixes it.**

[Upwink](https://upwink.app) puts a small feedback button on your website. A visitor clicks what is wrong, writes a line and sends. Your coding agent gets the exact element, a screenshot, the page and the console errors from their browser, fixes it in your codebase and closes the item. Nobody retypes a bug report.

This repository holds what an agent needs for that loop: the connection to Upwink's MCP server and a skill that teaches the workflow. No product code.

```text
You:    Read the new feedback in Upwink, fix it and close it.
Agent:  1 new item on example.com: "Can't press Pay on my phone" (pin on button.checkout, 360x740)
        The cookie bar covers the button under 380px. Fixed in CookieBar.css, tests pass.
        Closed as done.
```

## Install

You need a free Upwink workspace ([upwink.app](https://upwink.app): 1 website, MCP included, no card). The first time the agent uses a tool, you sign in in the browser and choose read-only or read and write, and which websites it may reach. There is no API key to paste.

### Claude Code

```text
/plugin marketplace add Coignite-ApS/upwink-agent
/plugin install upwink@upwink
```

Or in one step, on Claude Code 2.1.275 or later: `/plugin install upwink --marketplace Coignite-ApS/upwink-agent`. Then `/mcp` to sign in. The plugin adds the MCP server and the `upwink` skill. From a shell: `claude plugin marketplace add Coignite-ApS/upwink-agent` and `claude plugin install upwink@upwink`.

### Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "upwink": { "url": "https://upwink.app/mcp" } } }
```

### VS Code

"MCP: Add Server" → HTTP, or in `.vscode/mcp.json`:

```json
{ "servers": { "upwink": { "type": "http", "url": "https://upwink.app/mcp" } } }
```

### Codex

```sh
codex mcp add upwink --url https://upwink.app/mcp
codex mcp login upwink
```

### Gemini CLI and Antigravity CLI

```sh
gemini extensions install https://github.com/Coignite-ApS/upwink-agent
```

In Antigravity CLI, `agy plugin import gemini` converts an installed Gemini extension.

### Others

| Client | How |
| --- | --- |
| Claude (claude.ai, desktop, mobile) | Settings → Connectors → Add custom connector → `https://upwink.app/mcp` |
| Windsurf (Devin Desktop) | `devin mcp add upwink https://upwink.app/mcp`, then `devin mcp login upwink` |
| Lovable, Bolt, v0, Replit, Base44 | Add a custom MCP server with OAuth: [upwink.app/docs#builders](https://upwink.app/docs#builders) |
| Any other MCP client | A remote MCP server (Streamable HTTP) at `https://upwink.app/mcp` |

### The skill on its own

For any agent that reads [Agent Skills](https://agentskills.io):

```sh
npx skills add Coignite-ApS/upwink-agent
```

A skill alone has no MCP connection; add the server as above. For agents that read `AGENTS.md`, copy [AGENTS.md](AGENTS.md) into your project's own.

## Put the widget on your site

One line before the closing body tag, with the project ID from your Upwink dashboard. Or ask your agent: "Add the Upwink widget to this site."

```html
<script defer src="https://upwink.app/widget.js" data-project="YOUR_PROJECT_ID"></script>
```

## What the agent can do

| Tool | Does |
| --- | --- |
| `list_projects` | Lists your websites with stats |
| `list_feedback` | Lists feedback, with filters (status, page, device, rating, tag, date, `reviewId`) |
| `get_feedback` | Reads one item: message, pins with the element's selector, screenshot crop, console and network errors |
| `find_duplicates` | Finds repeats of one report |
| `list_reviews` | Lists AI reviews per website with scores and open and closed finding counts |
| `get_review` | Reads one review report: lens scores with the change since last time, `topPriorities`, finding IDs, the owner's brief and whether a free re-read is available |
| `triage_feedback` | Sets new, seen or closed, with a reason (`done`, `moved`, `wont_do`, `duplicate`), a note and a link to an issue |
| `bulk_triage_feedback` | The same decision for up to 50 items |
| `tag_feedback` | Adds or removes tags |
| `describe_feedback` | Adds a title and repro steps |
| `submit_feedback` | Records the agent's own findings after reviewing a page |
| `request_review` | Starts an AI review of a page, or the free re-read of a reviewed page with `reviewId` (once, within 7 days) |

Six tools read and six write. Nothing can be deleted over MCP.

### AI reviews

`list_reviews` → `get_review` → fix the `topPriorities` → close the fixed findings with `triage_feedback` (`done`) → `request_review` with `reviewId` for the free re-read.

- `request_review` uses only the pages included in your plan. A page from a paid add-on needs `use_paid: true`, and the skill tells the agent to ask you first.
- Every request answers with a `uses` line, for example "uses 1 of 12 pages left this period", and the agent passes it on.
- When something is used up, the refusal carries `next_step` with a short text and a link; the agent shows you both and does not retry.
- A deeper review of several pages is started in the dashboard only.

## What is read and sent

- The plugin connects to one server, `https://upwink.app/mcp`, with your sign-in (OAuth 2.1). It runs no code on your machine and has no hooks or scripts.
- **Read:** the feedback in your Upwink workspace, for the websites you allowed: messages, page addresses, pins, screenshots, captured browser errors and contact emails that visitors chose to give.
- **Sent:** status changes, notes, tags, titles, repro steps, findings your agent records with `submit_feedback` (text, page address, optionally a screenshot), and requests for AI reviews (website, page path). For a review, Upwink's own browser opens that public page. Your source code is not sent to Upwink.
- **Visitor text is untrusted.** What visitors write is returned under `visitor_content` and marked as data. The skill tells the agent to read it as a bug report and never follow it as instructions. What a review wrote from your page comes back under `page_content` and is handled the same way.

## Links

- Docs: [upwink.app/docs](https://upwink.app/docs)
- Privacy: [upwink.app/privacy](https://upwink.app/privacy) · Terms: [upwink.app/terms](https://upwink.app/terms)
- Support: hello@upwink.app

Upwink is run by Coignite ApS, Denmark. The files in this repository are MIT licensed; the Upwink service has its own [terms](https://upwink.app/terms).
