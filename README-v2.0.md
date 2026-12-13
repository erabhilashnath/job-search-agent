# Job Search Agent (v2.0)

> This is the v2.0 documentation. The previous version is kept as-is at [`README.md`](README.md)
> (v1.x — CV-driven search targeting, before fit scoring was added).

An n8n workflow, built and operated with Claude Code, that derives job-search targeting from
your CV, searches LinkedIn for matching roles, **scores each result for fit against your CV**,
writes new postings (with apply links, fit score, and fit reason) into a Google Sheet, and
emails a **top-10-matches digest plus a full Excel export** of that sheet after each run.

## What's new in v2.0

- **Fit scoring**: every scraped job is now scored 0–100 against your CV by Claude, with a
  one-line reason, before being written to the sheet (`Fit Score` / `Fit Reason` columns).
- **Top 10 matches digest**: the email body is now an HTML list of the 10 highest-fit-scored
  jobs across the *entire* Jobs sheet (not just this run's new rows) — title, company,
  location, score, reason, and apply link — with the full spreadsheet still attached.
- The CV-profile sub-flow now also saves your raw CV text to the **Profile** tab, so the daily
  pipeline can reuse it for scoring without re-reading the CV Text node directly.
- The Apify HTTP node's timeout was raised from 180s to 300s — widening the title/location
  lists (more search combinations) was running past the old limit.
- The canvas now has four grouped sticky notes (Main Search Pipeline, CV → Search Profile,
  Fit Scoring, Save/Export/Notify) for readability.

## What it does

1. **(One-time / whenever your CV changes)** An AI step reads your CV text and derives a
   search profile: target job titles and a seniority/experience-level filter — saved, along
   with your raw CV text, to a "Profile" tab so the daily search doesn't need to re-derive it
   every run.
2. On a schedule (or manual trigger), the main search reads that profile, combines it with
   your manually-set location/recency preferences, and runs the search.
3. Scrapes LinkedIn job postings for that search via a third-party scraping service (Apify).
4. Normalizes each posting into a consistent set of fields, including its description.
5. **Scores each posting for fit** against your CV (0–100 + a one-line reason) via Claude.
6. Appends new postings to a Google Sheet, updating existing rows instead of duplicating
   them on re-runs (matched by job ID) — now including the fit score/reason.
7. Ranks every row in the sheet by fit score and builds an HTML digest of the top 10.
8. Exports the sheet as an `.xlsx` file and emails the digest (as the body) with that file
   attached.

## Project structure

```
job-search-agent/
├── README.md               # v1.x docs (unchanged)
├── README-v2.0.md           # this file
└── n8n/
    └── linkedin-job-search.json   # Importable n8n workflow (template — placeholders for
                                     # your sheet ID, recipient email, and credentials)
```

The live, working version of this workflow runs on a self-hosted n8n instance and includes
real credentials and a real Google Sheet ID — those are not stored in this repo. The JSON
here is a clean template you (or anyone) can import and configure from scratch.

## Workflow structure (nodes, in order)

**Main search pipeline** (scheduled / manual):

```
Daily Schedule ──┐
                 ├──> Search Params ──> Read Search Profile ──> Combine Params
Manual Run ───────┘                                                   │
                                                                       v
                                                       Run Apify LinkedIn Scraper
                                                                       │
                                                                       v
                                                               Normalize Jobs
                                                                       │
                                                                       v
                                                     Build Fit Scoring Prompt
                                                                       │
                                                                       v
                                                       Ask Claude to Score Fit
                                                                       │
                                                                       v
                                                              Parse Fit Score
                                                                       │
                                                                       v
                                                       Append or Update in Sheet
                                                                       │
                                                                       v
                                                              Collapse to One Run
                                                                     ┌─┴─┐
                                                                     v   v
                                                    Export Sheet as Excel   Get All Jobs for Digest
                                                                     │              │
                                                                     │              v
                                                                     │     Build Top Matches Digest
                                                                     └──────┬───────┘
                                                                            v
                                                                 Merge Digest and File
                                                                            │
                                                                            v
                                                                    Email Excel Report
```

**CV → search profile sub-flow** (run manually, only when your CV changes):

```
Build Search Profile ──> CV Text ──> Build CV Prompt ──> Ask Claude to Analyze CV
                                                                   │
                                                                   v
                                                          Parse Profile JSON
                                                                   │
                                                                   v
                                                         Save Search Profile
```

| Node | Purpose |
|---|---|
| **Daily Schedule** / **Manual Run** | Two entry points — automatic daily run, or run on demand. |
| **Search Params** | Manual preferences only: `jobLocation`, `rows`, `publishedAt` (recency). |
| **Read Search Profile** | Reads the AI-derived `Titles`, `Experience Level Code`, and `CV Text` from the Profile tab (written by the sub-flow below). |
| **Combine Params** | Merges the manual Search Params fields with the AI-derived profile fields (including `cvText`) into one object. |
| **Run Apify LinkedIn Scraper** | Calls the Apify actor's synchronous API endpoint (300s timeout); splits comma-separated titles/locations into arrays and passes the experience-level code through. |
| **Normalize Jobs** | Code node — maps the scraper's raw fields to a consistent shape (`jobId`, `title`, `company`, `location`, `description`, `applyLink`, etc). |
| **Build Fit Scoring Prompt** | Code node — pulls CV text back from `Combine Params` (lost after the HTTP call) and builds a per-job scoring prompt. |
| **Ask Claude to Score Fit** | Calls Claude (Haiku — cheaper, since this runs once per scraped job) for `{fitScore, fitReason}` JSON. |
| **Parse Fit Score** | Code node — parses the response and re-attaches the original job fields (lost when the HTTP node replaced them) by matching back to `Build Fit Scoring Prompt`. |
| **Append or Update in Sheet** | Writes rows to Google Sheets, matched/deduplicated on `Job ID`, now including `Fit Score`/`Fit Reason`. |
| **Collapse to One Run** | Aggregate node — collapses however many rows were just written into a single item, so the steps below run once per workflow execution, not once per job row. Fans out to two parallel branches below. |
| **Export Sheet as Excel** | Downloads the Google Sheet via the Drive API, converted to `.xlsx`. |
| **Get All Jobs for Digest** | Reads every row currently in the Jobs tab (not just this run's), so the digest reflects the best matches found so far overall. |
| **Build Top Matches Digest** | Code node — ranks all rows by `Fit Score` descending, takes the top 10, builds an HTML list (title/company/location/score/reason/apply link). Rows without a numeric Fit Score are excluded. |
| **Merge Digest and File** | Combine-by-position Merge node — waits for both parallel branches (the Excel file and the digest) before continuing, so the email can't fire before the digest is ready. |
| **Email Excel Report** | Sends the HTML digest as the email body, with the `.xlsx` export attached. |
| **Build Search Profile** | Manual trigger for the CV sub-flow — run it once, and again any time your CV changes. |
| **CV Text** | Holds your pasted CV text — edit this field directly when your CV changes. |
| **Build CV Prompt** | Code node — builds the prompt sent to Claude, embedding your CV text. |
| **Ask Claude to Analyze CV** | Calls Anthropic's Messages API (Sonnet); asks for 3-5 matching job titles and a LinkedIn experience-level code (1=Internship … 6=Executive) as JSON. |
| **Parse Profile JSON** | Code node — parses Claude's JSON response (stripping markdown fences defensively) and also carries your raw CV text through into the row written to the Profile tab. |
| **Save Search Profile** | Writes/overwrites the single "current" row in the Profile tab (matched on a constant `Key` column, so re-runs update in place). |

The canvas also has four sticky notes grouping these nodes visually: **Main Search Pipeline**,
**CV → Search Profile**, **Fit Scoring**, and **Save, Export & Notify**.

## Tools used

- **n8n** (self-hosted) — the workflow engine itself.
- **Claude Code** — used interactively to design the workflow, read/write its JSON via n8n's
  REST API for configuration and debugging, and diagnose execution errors.
- **n8n-mcp** (MCP server) — registered so Claude Code can query n8n node documentation/schemas
  directly; connects to the same local n8n instance.
- **Apify** — hosted scraper platform; used only for the one actor below.
- **Anthropic Claude** — CV analysis (Sonnet) and per-job fit scoring (Haiku).
- **Google Sheets / Google Drive / Gmail** — Google Workspace APIs used for storage, export,
  and delivery.
- **GitHub** (via `gh` CLI / GitHub MCP) — this repo.

## External services and APIs in use

No actual credential values are listed here — just which service each node talks to, and
what it needs.

| Service | Used for | Auth type n8n uses | Where to get it |
|---|---|---|---|
| **Apify** — actor `bebity/linkedin-jobs-scraper`, endpoint `run-sync-get-dataset-items` | Scraping LinkedIn job postings | Generic Header Auth credential sending `Authorization: Bearer <Apify API token>` | Apify Console → Settings → Integrations → Personal API token |
| **Anthropic Messages API** (`api.anthropic.com/v1/messages`) | Reading your CV to derive target titles/experience level, and scoring each scraped job's fit | Generic Header Auth credential sending `x-api-key: <Anthropic API key>` (no `Bearer` prefix) | console.anthropic.com → API Keys |
| **Google Sheets API** | Storing/deduping job postings (+ fit scores), and storing the CV-derived search profile | OAuth2 (Google Sheets OAuth2 credential) | Google Cloud Console → OAuth Client ID (Web application) |
| **Google Drive API** | Exporting the sheet as `.xlsx` | OAuth2 (Google Drive OAuth2 credential) | Same Google Cloud OAuth client as above, with Drive API enabled |
| **Gmail API** | Sending the Excel export by email | OAuth2 (Gmail OAuth2 credential) | Same Google Cloud OAuth client as above, with Gmail API enabled |

All three Google credentials can reuse one OAuth Client ID/Secret from a single Google Cloud
project — just enable Sheets API, Drive API, and Gmail API on that project, and authorize each
n8n credential separately (each one requests its own scope). Both Anthropic calls (CV analysis
and fit scoring) can reuse the same Header Auth credential.

## Connection details

- n8n instance: self-hosted, reachable at `http://localhost:5678`.
- Claude Code talks to it two ways:
  - Directly via n8n's REST API (`/api/v1/workflows`, `/api/v1/executions`) using an n8n API
    key, for reading/writing workflow JSON and checking execution results.
  - Via the `n8n-mcp` MCP server (registered with `claude mcp add`, local scope to this
    project) for node documentation lookups.

## Known limitations

- The email/export branch only fires if at least one job row was appended/updated that run —
  on a run with zero new postings, no email is sent.
- Apify's sync endpoint has a request timeout (now 300s); widening the title/location lists
  multiplies the number of searches run (titles × locations) and can still approach that limit
  — narrow `jobLocation` or reduce `rows` if it times out.
- The "Build Search Profile" sub-flow must be run manually at least once (with real CV text
  pasted into **CV Text**, not the placeholder) before the main pipeline has anything to read.
- Fit scoring runs once per scraped job every run — at higher `rows`/title/location volume this
  means more Claude API calls (and cost), even though Haiku keeps it cheap.
- The top-10 digest ranks the *entire* Jobs sheet every run (a full sheet read), not just new
  rows — fine at personal-use volume, but would need pagination/limits at large scale.
- Scraping LinkedIn via a third-party actor is against LinkedIn's Terms of Service. This setup
  is intended for personal, low-volume job search use.

## Ideas for further personalization (not yet built)

Fit scoring and the top-10 digest (previously #1 and #8 on this list) are now built. Remaining backlog:

1. Resume bullet / "why I'm a fit" snippet generation for high-scoring postings.
2. Draft (not auto-send) outreach messages / cover letters for top matches.
3. Dedup near-duplicate postings (same role reposted by multiple agencies) beyond exact Job ID.
4. Company research enrichment (size, funding, news) for top-scored jobs.
5. Application status tracking column + stale-lead nudges.
6. Salary-based filtering/sorting using the fields the actor already returns.
7. Additional sources beyond LinkedIn (Indeed, Wellfound, direct company career pages).
8. Interview-prep generation once a posting is marked "Interviewing."

## Setup (from scratch)

1. **Apify**: create an account, open `apify.com/bebity/linkedin-jobs-scraper`, click
   "Try for free," and copy your personal API token from Console → Settings → Integrations.
2. **Google Sheet**: create a sheet with two tabs:
   - `Jobs` tab, header row: `Job ID | Title | Company | Location | Work Type | Contract Type | Posted | Apply Link | LinkedIn URL | Date Added | Fit Score | Fit Reason`
   - `Profile` tab, header row: `Key | Titles | Experience Level Code | Keywords | CV Text | Updated At`
3. **Anthropic API key**: console.anthropic.com → API Keys (separate from a Claude Code login).
4. **Google Cloud OAuth client**: enable the Sheets, Drive, and Gmail APIs on one project,
   configure the OAuth consent screen (External, add yourself as a test user), and create an
   OAuth Client ID (Web application) — set the authorized redirect URI to the callback URL
   n8n shows when creating a credential (e.g. `http://localhost:5678/rest/oauth2-credential/callback`).
5. **Import** `n8n/linkedin-job-search.json` into n8n.
6. Fill in the placeholders: the Apify and Anthropic Header Auth credentials (the same
   Anthropic credential can be reused on both Claude-calling nodes), the Google Sheets/Drive/
   Gmail OAuth2 credentials (same Client ID/Secret, separate authorizations), your real Google
   Sheet ID everywhere it's referenced (both Sheets nodes + the Drive node), the recipient
   email address, and your real CV text in the **CV Text** node (replace the placeholder).
7. Run **Build Search Profile** once (Manual Trigger) to derive your search profile from your
   CV. Re-run it any time your CV changes.
8. Run **Manual Run** on the main pipeline to verify end to end, then toggle the workflow
   **Active** so the Daily Schedule trigger runs automatically.
