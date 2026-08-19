# AI Research Assistant Platform

An n8n-based automation platform that helps researchers, faculty, and students
track a research topic, automatically collect and AI-summarize new arXiv
papers, receive a weekly digest, and search/export a personal reference
repository — with almost no manual effort.

> Built for the **Summer School '26 — n8n Capstone Project**, Assignment 8
> (Research & Knowledge Management domain).

![Architecture Diagram](diagrams/architecture.png)

## What it does

- 📝 **Self-service topic registration** via a web form — no spreadsheet editing required.
- 🔎 **Daily automated arXiv collection** for every active topic, fully deduplicated.
- 🤖 **AI summarization** (Google Gemini) — every new paper gets a plain-language summary and extracted keywords.
- 📬 **Weekly digest email** of everything new, with automatic "already notified" tracking.
- 📚 **Searchable reference repository** with one-click **BibTeX export** to Google Drive.
- 🧾 **Audit logging** of every automated pipeline run.
- ♻️ **Retry logic & graceful degradation** on external API calls (arXiv, Google Drive).

## Architecture

The platform is composed of **5 independent n8n workflows** that coordinate
through a shared Google Sheet (used as the system database), rather than
direct workflow-to-workflow calls. This keeps each workflow independently
triggerable, testable, and schedulable.

| # | Workflow | Trigger | File |
|---|---|---|---|
| 1 | Research Topic Registration | Form (webhook) | [`workflows/1-research-topic-registration.json`](workflows/1-research-topic-registration.json) |
| 2 | Research Paper Search & Collection | Schedule (daily) | [`workflows/2-research-paper-search-collection.json`](workflows/2-research-paper-search-collection.json) |
| 3 | AI Research Paper Summarization | Schedule (daily) | [`workflows/3-ai-research-paper-summarization.json`](workflows/3-ai-research-paper-summarization.json) |
| 4 | Weekly Research Digest & Notifications | Schedule (weekly) | [`workflows/4-weekly-research-digest-notifications.json`](workflows/4-weekly-research-digest-notifications.json) |
| 5 | Reference Management & Repository | Form (webhook) | [`workflows/5-reference-management-repository.json`](workflows/5-reference-management-repository.json) |

Full write-up, node-by-node breakdown, data model, and the assignment's
advanced-features checklist: **[`docs/WORKFLOW_DOCUMENTATION.md`](docs/WORKFLOW_DOCUMENTATION.md)**

Per-workflow event-flow diagrams: **[`diagrams/`](diagrams/)**

## Tech stack / integrations

- **n8n** (workflow orchestration)
- **Google Sheets** — system of record (topics, papers, audit log)
- **arXiv API** — paper search (`export.arxiv.org/api/query`)
- **Google Gemini API** — AI summarization & keyword extraction
- **Gmail** — confirmation emails & weekly digest
- **Google Drive** — BibTeX reference file storage
- **n8n Form Trigger** — self-service registration & search UI (no separate frontend needed)

## Repository structure

```
.
├── README.md
├── workflows/                 # exported n8n workflow JSON (import directly into n8n)
│   ├── 1-research-topic-registration.json
│   ├── 2-research-paper-search-collection.json
│   ├── 3-ai-research-paper-summarization.json
│   ├── 4-weekly-research-digest-notifications.json
│   └── 5-reference-management-repository.json
├── docs/
│   └── WORKFLOW_DOCUMENTATION.md   # problem analysis, architecture, node-level docs, data model
├── diagrams/
│   ├── architecture.png            # overall system architecture
│   ├── wf1_flow.png … wf5_flow.png # per-workflow node/event flow
└── presentation/
    └── AI-Research-Assistant-Platform.pptx
```

## Setup

1. **Create the Google Sheet** `ai-research-assistant-n8n` with three tabs:
   `Research Topic Registration`, `Research Paper Search & Collection`, `Audit Log`
   — using the column headers listed in the [data model](docs/WORKFLOW_DOCUMENTATION.md#5-data-model).
2. **Import each workflow** in `workflows/` into your n8n instance (`Import from File`).
3. **Reconnect credentials** for each node (Google Sheets OAuth2, Gmail OAuth2, Google Drive OAuth2, and an HTTP Query Auth credential holding your Gemini API key) — the exported JSON references credential IDs from the original build environment, which won't exist in a new instance.
4. **Activate** the two Form Trigger workflows (WF‑1, WF‑5) to expose their public URLs, and activate the three Schedule Trigger workflows (WF‑2, WF‑3, WF‑4).
5. Submit the Topic Registration form to create your first subscriber, then trigger WF‑2/WF‑3 manually to verify the pipeline end-to-end before relying on the schedule.

## Demo

See the demo video in the submission package and the suggested demo script in
[`docs/WORKFLOW_DOCUMENTATION.md`](docs/WORKFLOW_DOCUMENTATION.md#6-suggested-demo-script-for-the-510-min-video).

## License

Educational project — Summer School '26 n8n Capstone submission.
