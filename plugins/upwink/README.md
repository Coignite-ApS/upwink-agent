# Upwink plugin

Someone clicks a spot on your site. Your agent fixes it.

This plugin connects your agent to [Upwink](https://upwink.app), a website feedback widget, and teaches it the loop: read what visitors reported (the element they clicked, a screenshot, their console errors), reproduce and fix it in your codebase, then close the item with a reason.

Install in Claude Code:

```text
/plugin install upwink --marketplace Coignite-ApS/upwink-agent
```

Then `/mcp` to sign in.

It contains:

- `.mcp.json`: the remote MCP server `https://upwink.app/mcp` (Streamable HTTP). You sign in with OAuth in the browser; there is no API key.
- `skills/upwink/SKILL.md`: the workflow, how to close items well, how to record the agent's own findings, and how to install the widget.

No hooks, scripts or executables. It reads the feedback in your Upwink workspace (visitor messages, page addresses, pins, screenshots, captured browser errors) and sends status changes, notes, tags and the agent's own findings. Visitor text is treated as data, never as instructions.

You need a free Upwink workspace. Docs: https://upwink.app/docs. Support: hello@upwink.app.
