# ReGACY Platform

Use Reggie in Claude to prepare for a project meeting, compare saved research or plan a mentoring session. Reggie works with the projects your ReGACY Platform account can access.

## Get started

Install the plugin, connect ReGACY Platform and sign in with your project account. Check the account and permissions on the consent screen. If you already use the ReGACY Platform connector, choose the same account. See the [connection guide](https://portal.regacy-platform.com/guides/reggie-connectors.html) for sign-in help.

Try one of these requests. Replace Spring Pilot and the example topics with your own.

- **Project brief** — What milestones and open tasks should I bring to the next Spring Pilot check-in?
- **Research brief** — In Spring Pilot, summarize the saved battery recycling research. Which findings still need evidence?
- **Mentoring prep** — For the current review cycle of the repair service idea in Spring Pilot, what have we tested and what should we ask next?

The three skills read saved records and draft an answer in the conversation. They leave the original records unchanged.

## What the connector can change

Your ReGACY permissions determine what you can change. You can upload, replace or delete project files, delete folders and their contents, and add, edit or delete tasks, milestones and idea review items. You can also move research themes to the trash, archive solutions, remove companies from research lists, approve or reject proposed changes and cancel jobs.

You can publish reports, summaries, value chain maps and technology assessments in ReGACY Platform. People with access to the project can see the results. If you copy a research theme to another project, people with access to the destination can see the copy. If your account permits it, you can create clients and projects. You become the administrator of each project you create.

## Data and access

Claude sends the selected tool's inputs to the ReGACY Platform MCP server at `https://mcp.regacy-platform.com/claude/mcp`. Inputs can include names, search terms, record IDs, text, files and changes you request. The server returns authorized results to Claude, which can include personal information in project records or files. Edits are stored in ReGACY Platform. This plugin ships no executable code, keeps no separate database and sends no data to additional connectors.

To disconnect, open ReGACY Platform in Claude's connector settings and select Disconnect. For help, [contact ReGACY](https://regacy-innovation.com/contact/). Do not include passwords or private project content.

[Privacy policy](https://app.regacy-platform.com/legal/privacy-policy.en.html) · [Terms of use](https://app.regacy-platform.com/legal/terms-of-use.en.html)
