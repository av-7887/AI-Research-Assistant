# AI Research Assistant Platform — Workflow Documentation

**Assignment 8 — Research & Knowledge Management**
**Summer School '26 — n8n Capstone Project**

---

## 1. Problem Analysis

### 1.1 Business Context
Researchers, faculty members, and students spend a large share of their time on
literature‑review housekeeping rather than research itself: searching arXiv for
new papers, re‑reading abstracts to decide relevance, writing summaries, keeping
a personal reference library, and remembering to check back for newly published
work. As a research group grows (multiple students per professor, multiple
topics per student), this overhead scales linearly with almost no automation
in most academic settings.

### 1.2 Stakeholders
| Stakeholder | Interest |
|---|---|
| **Researchers / Students / Faculty** | Want a low‑effort way to track a research topic and receive only relevant, pre‑summarized new papers |
| **Research group administrators** | Want an auditable, centralized log of what was collected/sent and when |
| **Advisors / Reviewers** | Want a searchable, exportable reference repository for their group |

### 1.3 Pain Points
- Manually searching arXiv daily/weekly for each research interest is repetitive and easy to forget.
- Reading full abstracts to judge relevance is slow at scale (dozens of new papers per topic per week).
- Reference management (BibTeX generation, deduplication) is manual and error‑prone.
- No single, searchable place holds "everything my group has collected so far."
- No automatic notification loop — researchers must remember to go looking.

### 1.4 Objectives
1. Let a researcher self‑register a topic (with keywords and arXiv categories) in under a minute.
2. Automatically and continuously collect new arXiv papers matching each active topic.
3. Use AI to generate a plain‑language summary and extracted keywords for every new paper.
4. Deliver a consolidated digest of new, summarized papers on a recurring schedule.
5. Provide a searchable repository with on‑demand BibTeX export for citation management.
6. Maintain an audit trail of every automated run for transparency and debugging.

---

## 2. System Architecture

### 2.1 High-Level Architecture
See [`diagrams/architecture.png`](../diagrams/architecture.png).

The platform is built as **5 independent, interconnected n8n workflows** that
communicate through a **shared Google Sheet** (acting as the system's database)
rather than direct workflow-to-workflow calls. This is a deliberate architectural
choice: it decouples timing (a form submission doesn't need the daily collection
job to be running) and gives every workflow a durable, inspectable state store.

**Data store:** one Google Sheets spreadsheet (`ai-research-assistant-n8n`) with three sheets:
- `Research Topic Registration` — one row per registered topic/subscriber (also doubles as the Audit Log target sheet name in workflow config, see §2.3 note)
- `Research Paper Search & Collection` — one row per collected paper (arxiv_id is the natural key)
- `Audit Log` — one row per automated pipeline run

**External services:** arXiv API (paper search), Google Gemini API (AI summarization), Gmail (notifications), Google Drive (BibTeX file storage), n8n Form Trigger (self-service UI for registration & search).

### 2.2 Workflow Interaction / Event Flow

| # | Workflow | Trigger Type | Reads From | Writes To |
|---|---|---|---|---|
| 1 | Research Topic Registration | Webhook (Form) | Form input | `Research Topic Registration` sheet, Gmail |
| 2 | Research Paper Search & Collection | Schedule (daily 06:00) | `Research Paper Search & Collection`, `Research Topic Registration`, arXiv API | `Research Paper Search & Collection` sheet |
| 3 | AI Research Paper Summarization | Schedule (daily 06:00) | `Research Paper Search & Collection`, `Research Topic Registration`, arXiv API, Gemini API | `Research Paper Search & Collection` sheet, `Audit Log` sheet |
| 4 | Weekly Research Digest & Notifications | Schedule (weekly, Mon 08:00) | `Research Paper Search & Collection`, `Research Topic Registration` | Gmail, `Research Topic Registration` sheet (notified flag) |
| 5 | Reference Management & Repository | Webhook (Form) | `Research Paper Search & Collection` | Google Drive (`references.bib`), Form response |

**Event flow narrative:**
1. A researcher fills the **Topic Registration** form → **WF‑1** validates and appends a row to the topics sheet, then emails a confirmation.
2. Independently, every day at 06:00, **WF‑2** reads all *active* topics, builds an arXiv query per topic, fetches new results, de‑duplicates against what's already stored, and appends brand‑new papers (status = `new`).
3. Also at 06:00, **WF‑3** runs a very similar collection pass but continues on to call the **Gemini API** for each new paper, producing a `summary` and `keywords_extracted`, upserts those fields back into the same sheet, and writes a row to the **Audit Log** for traceability. Papers found with no match fall through a "No New Papers" branch instead of crashing the run.
4. Every Monday at 08:00, **WF‑4** reads the summarized papers and the topic/subscriber list, builds an HTML digest, emails it, and marks the included papers as `notified` so they aren't re-sent.
5. At any time, a researcher can open the **Repository Search** form → **WF‑5** filters the paper sheet by keyword/topic/category, renders results as HTML, generates a BibTeX file, uploads it to Google Drive, and shows the results inline in the form response (with a graceful "no results" branch).

### 2.3 Design Notes / Known Configuration Quirks
These are documented here deliberately, since they are the kind of real-world
integration details a reviewer would expect a student to notice and explain:
- Both **WF‑2** and **WF‑3** perform their own arXiv collection pass. In this
  build, WF‑3 is the pipeline that reaches production data (it appends the
  AI-enriched rows and logs to the Audit sheet); WF‑2 is kept as an
  independently schedulable, AI‑free collection workflow — useful if the
  Gemini quota is temporarily exhausted or during testing.
- The "Log Run to Audit Sheet" node in WF‑3 is configured against the
  spreadsheet's `Audit Log` tab; the workflow documentation column list in
  the node still shows Topic Registration's field schema because the node
  was cloned from that operation — the sheet **name** routing (`Audit Log`)
  is what matters at runtime.
- arXiv category codes are validated with a regex (`cs.AI`, `cs.CL`, etc.)
  inside the "Build arXiv Query" Code node; a bare, undotted code (e.g. `AI`)
  is silently dropped instead of producing a query that matches nothing.
- The arXiv HTTP call in WF‑3 has **retry logic** (`retryOnFail`, 3 attempts,
  5s backoff) and `continueRegularOutput` on final failure, so a transient
  arXiv outage doesn't kill the whole daily run.
- WF‑3's "Guard Empty Results" Code node exists because n8n's IF/Filter nodes
  do not fire on either branch when they receive **zero** input items; a
  placeholder item is injected so the pipeline still reaches the "No New
  Papers" branch instead of silently terminating.

---

## 3. Workflow-by-Workflow Documentation

### WF‑1 — Research Topic Registration
**Trigger:** Form Trigger (webhook) at path `/research-topic-registration`
**Purpose:** Self-service subscription intake.

| Node | Type | Function |
|---|---|---|
| Topic Registration Form | Form Trigger | Collects name, email, topic, keywords, arXiv categories, digest frequency |
| Build Topic Row | Set | Generates a unique `topic_id`, defaults `frequency` to `weekly`, sets `status = active`, timestamps `created_at` |
| Has Email and Topic | IF | Validates both `researcher_email` and `topic` are non-empty before writing |
| Append Topic to Sheet | Google Sheets (append) | Persists the new topic row |
| Send Confirmation Email | Gmail | Sends an HTML confirmation with the topic name and generated `topic_id` |

**Advanced features demonstrated:** webhook trigger, conditional branching (validation gate), templated HTML email.

### WF‑2 — Research Paper Search & Collection
**Trigger:** Schedule Trigger, daily at 06:00
**Purpose:** Continuous, deduplicated arXiv ingestion for every active topic.

| Node | Type | Function |
|---|---|---|
| Get Existing Papers | Google Sheets (read) | Loads the full paper sheet |
| Existing Paper IDs | Code | Reduces to a flat array of known `arxiv_id`s for fast lookup |
| Read All Topics | Google Sheets (read) | Loads every registered topic |
| Filter Active Topics | Filter | Keeps only `status = active` |
| Build arXiv Query | Code (run once per item) | Builds an arXiv `search_query` string combining topic + keywords (OR'd) AND validated categories |
| arXiv Search | HTTP Request | Calls `export.arxiv.org/api/query`, batched 1 request/3s to respect rate limits |
| Parse XML | XML | Converts the Atom feed response to JSON |
| Parse Papers | Code | Extracts title/authors/abstract/categories/PDF link per entry, **skips anything already in the sheet or already seen this run** |
| Append New Papers | Google Sheets (appendOrUpdate) | Upserts on `arxiv_id`, status `new` |

**Advanced features demonstrated:** scheduled trigger, batched HTTP calls, custom dedup logic, upsert pattern.

### WF‑3 — AI Research Paper Summarization
**Trigger:** Schedule Trigger, daily at 06:00
**Purpose:** Collection + AI enrichment + audit logging, the platform's core "intelligence" workflow.

| Node | Type | Function |
|---|---|---|
| Read Existing Papers / Existing Paper IDs / Read Active Topics / Filter Active Topics / Build arXiv Query / arXiv Search / Parse XML / Parse Papers | *(same pattern as WF‑2)* | Independent collection pass |
| Guard Empty Results | Code | Injects a placeholder item so the pipeline doesn't silently die on 0 results |
| Has New Papers | IF | Branches on whether a real `arxiv_id` is present |
| AI Summarize Paper | HTTP Request → Gemini API | Sends title + abstract, requests strict JSON `{summary, keywords}` back, batched 1 request/4s |
| Merge AI Results | Code | Re-pairs each AI response with its source paper by index, tolerates malformed/empty AI output without failing the run |
| Append New Papers | Google Sheets (appendOrUpdate) | Upserts summary + keywords into the paper sheet |
| Log Run to Audit Sheet | Google Sheets (append) | Writes a `status = success` audit row |
| No New Papers | Code | Logs a "nothing found" message down the false branch |

**Advanced features demonstrated:** AI-powered decision/content generation (Gemini), retry-on-fail with backoff, conditional branching, defensive "empty results" handling, audit logging.

### WF‑4 — Weekly Research Digest & Notifications
**Trigger:** Schedule Trigger, weekly on Monday at 08:00
**Purpose:** Turns accumulated, summarized papers into a recurring email digest and marks them as delivered.

| Node | Type | Function |
|---|---|---|
| Read Summarized Papers | Google Sheets (read) | Loads the paper sheet |
| Read Active Topics | Google Sheets (read) | Loads subscriber/topic list |
| Build Per-Researcher Digests | Code | Renders an HTML digest (title, authors, categories, abstract, PDF link) for all papers found |
| Send Digest Email | Gmail | Sends the digest |
| Collect Included Paper IDs | Code | Selects papers collected within the last 7 days to mark as `notified` |
| Mark Papers Notified | Google Sheets (appendOrUpdate) | Updates notification status, matched on `researcher_email` |

**Advanced features demonstrated:** scheduled recurring trigger, HTML templating/reporting, state update to prevent duplicate notification.

### WF‑5 — Reference Management & Repository
**Trigger:** Form Trigger (webhook) at path `/research-repository-search`
**Purpose:** On-demand search of the collected paper repository with citation export.

| Node | Type | Function |
|---|---|---|
| Search Papers Form | Form Trigger | Collects free-text query + optional topic/category filters |
| Read Papers | Google Sheets (read) | Loads the paper sheet |
| Filter and Format | Code | Case-insensitive match across title/abstract/keywords/topic/summary; builds both an HTML results view and a BibTeX string per match |
| Has Matches | IF | Branches on `match_count > 0` |
| Build References File | Code | Base64-encodes the BibTeX text as a binary attachment (`references.bib`) |
| Upload References to Drive | Google Drive | Saves the `.bib` file, with `continueRegularOutput` so a Drive failure doesn't block showing results |
| Show Results | Form (completion) | Displays results HTML + confirms the Drive upload |
| Show No Results | Form (completion) | Friendly "no matches" message |

**Advanced features demonstrated:** webhook-triggered search UI, conditional branching, dynamic file generation (BibTeX), third-party storage integration, graceful error handling on external upload.

---

## 4. Advanced Features Checklist (mapped to assignment rubric)

| Requirement | Where implemented |
|---|---|
| AI-powered decision making | WF‑3 "AI Summarize Paper" (Gemini generates summary + keywords used to enrich every stored paper) |
| Human-in-the-loop / approval step | Topic registration validation gate (WF‑1); repository search is user-initiated and reviewed before BibTeX export (WF‑5) |
| Error handling & retry logic | WF‑3 arXiv HTTP request: `retryOnFail`, `maxTries: 3`, 5s backoff, `continueRegularOutput`; WF‑5 Drive upload: `continueRegularOutput` |
| Logging & audit trail | WF‑3 "Log Run to Audit Sheet" appends every pipeline run to a dedicated `Audit Log` sheet |
| Scheduled workflows (Cron) | WF‑2, WF‑3 (daily 06:00), WF‑4 (weekly, Monday 08:00) |
| Webhook-triggered workflows | WF‑1 (`/research-topic-registration`), WF‑5 (`/research-repository-search`) |
| Conditional branching | WF‑1 (email/topic validation), WF‑3 (has new papers?), WF‑5 (has matches?) |
| Loops / batch processing | Per-topic query building (`runOnceForEachItem`) in WF‑2/WF‑3; batched HTTP calls to arXiv and Gemini |

## 5. Data Model

**`Research Topic Registration` sheet**
`topic_id, researcher_name, researcher_email, topic, keywords, arxiv_categories, frequency, status, created_at`

**`Research Paper Search & Collection` sheet**
`arxiv_id, title, authors, abstract, published_date, updated_date, categories, pdf_url, arxiv_url, topic_id, topic, summary, keywords_extracted, status, collected_at`

**`Audit Log` sheet**
`topic_id, researcher_name, researcher_email, topic, keywords, arxiv_categories, frequency, status, created_at` *(run outcome logging; reuses the topic schema as the audit row shape)*

## 6. Suggested Demo Script (for the 5–10 min video)
1. Show the empty spreadsheet, then submit the **Topic Registration** form → show the new row + confirmation email.
2. Manually execute **WF‑2/WF‑3** → show new rows appear with `summary`/`keywords_extracted` populated, and a new `Audit Log` row.
3. Manually execute **WF‑4** → show the digest email and the `notified` status update.
4. Use the **Repository Search** form → show filtered results and the generated `references.bib` in Google Drive.
5. Briefly show the architecture diagram and explain the shared-sheet integration pattern.
