# n8n Marketing Automations

Production n8n workflows for marketing operations: AI content pipelines, automated video generation and multi-platform publishing. Each workflow is importable JSON with credentials removed, an architecture diagram, setup steps and the reasoning behind the design.

Built by [Rahul Sharma](https://github.com/RjRahulSharma01), founder of [Instant Production](https://instantproduction.in) and co-founder & CMO of [Hireonix AI](https://hireonixai.com).

## Workflows

| Workflow | What it automates | Stack |
|----------|-------------------|-------|
| [Hiring-signal outreach engine](workflows/hiring-signal-outreach-engine/) | Turns live job ads into personalised B2B first emails: multi-source vacancy sourcing, contact discovery, LLM drafting with fallback, caps, suppression and a daily Excel report | Jooble, JSearch, ATS boards, Apollo, Gemini + Groq, Outlook, JavaScript |
| [LinkedIn daily autopilot](workflows/linkedin-daily-autopilot/) | Publishes one scheduled LinkedIn post a day, single images and carousels via the REST API, with dedupe, retry caps and an audit log | LinkedIn REST API, Google Drive, n8n Data Tables, JavaScript |
| [AI video autoposter](workflows/ai-video-autoposter/) | Daily AI video concept → Veo3 prompt → rendered video → published to 9 social platforms | GPT-4.1 agents, Veo3 via fal.ai, Blotato, Google Sheets |

More workflows are on the way: blog auto-publishing and weekly reporting.

## How to use a workflow

1. Open the workflow's folder and download `workflow.json`.
2. In n8n, go to **Workflows → Import from file**.
3. Follow the setup steps in that folder's README to add your own credentials.

Every workflow is shared **inactive**, with no credentials, keys or account IDs included.

## Principles

- **Human-readable canvases.** Sticky notes on the canvas explain each stage.
- **Structured AI output.** Agents return strict JSON, so downstream steps never guess.
- **Logged by default.** Every run writes to a sheet or table, so there is always an audit trail.
- **Credit where it's due.** Workflows that start from a community template say so, and list what was changed.

## Licence

My changes and documentation are released under the [MIT licence](LICENSE). Workflows adapted from n8n community templates remain subject to their original authors' terms. n8n itself is licensed under the [Sustainable Use License](https://docs.n8n.io/sustainable-use-license/).
