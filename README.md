# ReGACY Platform

Use Reggie in Claude to turn the work saved in ReGACY Platform into a meeting brief, a validation plan or a research summary. For example, before a mentoring session you can see what your team tested, which findings support the idea and which tasks are still open.

## Get started

1. Open [ReGACY Platform in the Claude plugin directory](https://claude.ai/plugins/id/15a02ee8-9fa6-4ca4-906c-3ed8a6b04b26%40anthropic-plugin-directory) and install the plugin. In Claude Code, open `/plugin` and look for ReGACY Platform in Discover.
2. Connect ReGACY Platform and sign in with the account your organization gave you. Check the requested permissions before granting access. If you already use the ReGACY Platform connector, choose the same account. See the [connection guide](https://portal.regacy-platform.com/guides/reggie-connectors.html) for help.
3. Start a new conversation. Name the project and, if needed, the idea, research theme or period. You can ask in your own language.

If you have several ReGACY connections, open this plugin's connector details and look for `https://mcp.regacy-platform.com/claude/mcp`. Select that connection for the chat. Other connections may leave out the links between validation methods and tasks.

To start a specific skill, type `/` in a new chat, select the skill and add your request. For example, choose `mentoring-prep` before a review or `action-todo` to draft follow-up tasks.

## Try it with your project

Replace Spring Pilot and the example topics with your own.

- **Prepare for mentoring.** For the rooftop solar idea in Spring Pilot, which tasks belong to each validation method? What should we ask the mentor next?
- **Plan the next test.** Based on the review criteria for that idea, what should we measure next and how could we test it?
- **Run a project check-in.** Which milestones are coming up in Spring Pilot? List unfinished tasks with owners and due dates.
- **Review a meeting.** Read the selected transcript in Spring Pilot. Summarize decisions and separate agreed tasks from suggestions.
- **Compare research.** Use our saved battery recycling research to compare companies. Which claims still need evidence?

## The 32 skills

| Work | What you can do |
| --- | --- |
| Projects and meetings | Prepare a check-in, revise a daily report, choose a recording from supplied details, draft minutes and extract ideas from project files. |
| Ideas and mentoring | Prepare for mentoring, plan verification goals, revise a review cycle, suggest follow-up tasks, review weekly evidence, transcribe a review or check a note for supporting evidence. |
| Company research | Review saved findings, identify gaps, compare business models and assets, and check company screening decisions and scores. |
| Market research | Explore saved patents, grants, keyword trends and long-term trends. Draft a strategy summary or a value chain analysis. |
| Solution maps | Review a map, propose changes to a category or definition, and preview assignments on one existing classification axis. |

Most skills read records you can access and leave the draft in the conversation. Two work entirely from text you supply. The classification skill can **replace category assignments on one existing axis**. Review the full preview, including removals, before approving a save. Other axes stay unchanged.

## What the connector can change

Your ReGACY project role determines what you can see and change. Apart from drafting answers, you can ask Reggie to perform actions through the connector.

- Upload, replace or delete project files, delete folders and their contents, and add, edit or delete tasks and milestones.
- Create idea review cycles, move research themes to the trash, archive solutions, change company assignments or cancel jobs.
- Publish keyword trend reports and value chain analyses for people with access to the project. When you copy a research theme to another project, members of the destination project can see it.
- Create clients and projects if your role allows it. You become the administrator of each project you create.

## Data and access

Claude sends the inputs for the selected tool to the ReGACY Platform MCP server at `https://mcp.regacy-platform.com/claude/mcp`. Inputs can include names, search terms, record IDs, text, files and requested changes. The server returns authorized records, which can include personal information. Changes are saved in ReGACY Platform. This plugin ships no executable code, keeps no separate database and sends no data to other connectors.

To disconnect, open ReGACY Platform in Claude's connector settings and select Disconnect. For help, [contact ReGACY](https://regacy-innovation.com/contact/). Leave passwords and private project content out of support requests.

[Privacy policy](https://app.regacy-platform.com/legal/privacy-policy.en.html) · [Terms of use](https://app.regacy-platform.com/legal/terms-of-use.en.html)
