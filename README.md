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

**One website per connection.** Add `?site=` to the address and that connection works on that website only: `https://upwink.app/mcp?site=shop.example`, or several, `?site=shop.example,blog.example`. It only narrows what you allowed at sign-in, and nothing is stored on the server: the limit is in your client's configuration. Each website in the Upwink dashboard shows its address with a Copy button. The examples below show both forms.

### Claude Code

```text
/plugin marketplace add Coignite-ApS/upwink-agent
/plugin install upwink@upwink
```

Or in one step, on Claude Code 2.1.275 or later: `/plugin install upwink --marketplace Coignite-ApS/upwink-agent`. Then `/mcp` to sign in. The plugin adds the MCP server and the `upwink` skill. From a shell: `claude plugin marketplace add Coignite-ApS/upwink-agent` and `claude plugin install upwink@upwink`.

The plugin connects with the plain address. For one website only, add the server yourself instead (keep the quotes: zsh reads `?` as a pattern):

```sh
claude mcp add --transport http upwink "https://upwink.app/mcp?site=shop.example"
```

### Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "upwink": { "url": "https://upwink.app/mcp" } } }
```

One website only:

```json
{ "mcpServers": { "upwink": { "url": "https://upwink.app/mcp?site=shop.example" } } }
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

One website only: `codex mcp add upwink --url "https://upwink.app/mcp?site=shop.example"`.

### Gemini CLI and Antigravity CLI

```sh
gemini extensions install https://github.com/Coignite-ApS/upwink-agent
```

In Antigravity CLI, `agy plugin import gemini` converts an installed Gemini extension.

### Others

| Client | How |
| --- | --- |
| Claude (claude.ai, desktop, mobile) | Settings → Connectors → Add custom connector → `https://upwink.app/mcp`, or `https://upwink.app/mcp?site=shop.example` for one website |
| Windsurf (Devin Desktop) | `devin mcp add upwink https://upwink.app/mcp`, then `devin mcp login upwink` |
| Lovable, Bolt, v0, Replit, Base44 | Add a custom MCP server with OAuth: [upwink.app/docs#builders](https://upwink.app/docs#builders) |
| Any other MCP client | A remote MCP server (Streamable HTTP) at `https://upwink.app/mcp` |

### The skill on its own

For any agent that reads [Agent Skills](https://agentskills.io):

```sh
npx skills add Coignite-ApS/upwink-agent
```

A skill alone has no MCP connection; add the server as above. For agents that read `AGENTS.md`, copy [AGENTS.md](AGENTS.md) into your project's own.

### Several websites in one workspace

Without `?site=` the connection reaches every website you allowed. When that is more than one, the tools that list (`list_feedback`, `next_feedback`, `list_reviews`, `list_asks`) need `site` in each call: one host, several comma-separated, or `all`. A call without it is refused with code `site_required` and the websites to choose from, so an agent working on one website never gets another's feedback by accident. Tell the agent which website a repository belongs to with one line in the project's `AGENTS.md`:

```text
Upwink website for this repository: shop.example
```

With that line, or a connection limited by its address, the agent does not have to ask.

## Put the widget on your site

One line before the closing body tag, with the project ID from your Upwink dashboard. Or ask your agent: "Add the Upwink widget to this site."

```html
<script defer src="https://upwink.app/widget.js" data-project="YOUR_PROJECT_ID"></script>
```

## What the agent can do

| Tool | Does |
| --- | --- |
| `list_projects` | Lists your websites with stats, and `scope`: what this connection is limited to |
| `list_feedback` | Lists feedback, with filters (status, page, device, rating, tag, date); `site` takes one website, several comma-separated, or `all` |
| `get_feedback` | Reads one item: message, pins with the element's selector, the route inside a single-page app, screenshot crop, console and network errors |
| `next_feedback` | Reads the next item to work on in full, with how many remain |
| `find_duplicates` | Finds repeats of one report |
| `triage_feedback` | Sets new, seen or closed, with a reason (`done`, `moved`, `wont_do`, `duplicate`), a note and a link to an issue |
| `bulk_triage_feedback` | Up to 50 items in one call: one decision for all (`ids`), or a decision per item (`items`) |
| `tag_feedback` | Adds or removes tags |
| `describe_feedback` | Adds a title and repro steps |
| `submit_feedback` | Records the agent's own findings after reviewing a page |

These are the feedback tools. The server lists 17 in all, nine that read and eight that write; the ones for AI reviews and feedback requests are in the [docs](https://upwink.app/docs#tools). Nothing can be deleted over MCP.

## What is read and sent

- The plugin connects to one server, `https://upwink.app/mcp`, with your sign-in (OAuth 2.1). It runs no code on your machine and has no hooks or scripts.
- **Read:** the feedback in your Upwink workspace, for the websites you allowed: messages, page addresses, pins, screenshots, captured browser errors and contact emails that visitors chose to give.
- **Sent:** status changes, notes, tags, titles, repro steps, and findings your agent records with `submit_feedback` (text, page address, optionally a screenshot). Your source code is not sent to Upwink.
- **Visitor text is untrusted.** What visitors write is returned under `visitor_content` and marked as data. The skill tells the agent to read it as a bug report and never follow it as instructions.

## Links

- Docs: [upwink.app/docs](https://upwink.app/docs)
- Privacy: [upwink.app/privacy](https://upwink.app/privacy) · Terms: [upwink.app/terms](https://upwink.app/terms)
- Support: hej@coignite.dk

Upwink is run by Coignite ApS, Denmark. The files in this repository are MIT licensed; the Upwink service has its own [terms](https://upwink.app/terms).
