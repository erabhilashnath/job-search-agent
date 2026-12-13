# Job Search Agent

An n8n workflow, built and operated with Claude Code, that searches LinkedIn for a given
role, writes new postings (with apply links) into a Google Sheet, and emails a full Excel
export of that sheet after each run.

## What it does

1. On a schedule (or manual trigger), runs a search for one or more job titles across one
   or more locations.
2. Scrapes LinkedIn job postings for that search via a third-party scraping service (Apify).
3. Normalizes each posting into a consistent set of fields.
4. Appends new postings to a Google Sheet, updating existing rows instead of duplicating
   them on re-runs (matched by job ID).
5. Exports the sheet as an `.xlsx` file and emails it as an attachment.

## Project structure

```
job-search-agent/
├── README.md
└── n8n/
    └── linkedin-job-search.json   # Importable n8n workflow (template — placeholders for
                                     # your sheet ID, recipient email, and credentials)
```

The live, working version of this workflow runs on a self-hosted n8n instance and includes
real credentials and a real Google Sheet ID — those are not stored in this repo. The JSON
here is a clean template you (or anyone) can import and configure from scratch.

## Workflow structure (nodes, in order)

```
Daily Schedule ──┐
                 ├──> Search Params ──> Run Apify LinkedIn Scraper ──> Normalize Jobs
Manual Run ───────┘                                                          │
                                                                              v
                                                                  Append or Update in Sheet
                                                                              │
                                                                              v
                                                                     Collapse to One Run
                                                                              │
                                                                              v
                                                                    Export Sheet as Excel
                                                                              │
                                                                              v
                                                                      Email Excel Report
```

| Node | Purpose |
|---|---|
| **Daily Schedule** / **Manual Run** | Two entry points — automatic daily run, or run on demand. |
| **Search Params** | Single place to set `jobTitle`, `jobLocation`, `rows`, `publishedAt` (recency), `experience` (years). |
| **Run Apify LinkedIn Scraper** | Calls the Apify actor's synchronous API endpoint; builds the request body from Search Params, splitting comma-separated titles/locations into arrays and mapping years of experience to a LinkedIn experience-level filter. |
| **Normalize Jobs** | Code node — maps the scraper's raw fields to a consistent shape (`jobId`, `title`, `company`, `location`, `applyLink`, etc). |
| **Append or Update in Sheet** | Writes rows to Google Sheets, matched/deduplicated on `Job ID` so re-runs update rather than duplicate. |
| **Collapse to One Run** | Aggregate node — collapses however many rows were just written into a single item, so the steps below run once per workflow execution, not once per job row. |
| **Export Sheet as Excel** | Downloads the Google Sheet via the Drive API, converted to `.xlsx`. |
| **Email Excel Report** | Sends that `.xlsx` as an email attachment. |

## Tools used

- **n8n** (self-hosted) — the workflow engine itself.
- **Claude Code** — used interactively to design the workflow, read/write its JSON via n8n's
  REST API for configuration and debugging, and diagnose execution errors.
- **n8n-mcp** (MCP server) — registered so Claude Code can query n8n node documentation/schemas
  directly; connects to the same local n8n instance.
- **Apify** — hosted scraper platform; used only for the one actor below.
- **Google Sheets / Google Drive / Gmail** — Google Workspace APIs used for storage, export,
  and delivery.
- **GitHub** (via `gh` CLI / GitHub MCP) — this repo.

## External services and APIs in use

No actual credential values are listed here — just which service each node talks to, and
what it needs.

| Service | Used for | Auth type n8n uses | Where to get it |
|---|---|---|---|
| **Apify** — actor `bebity/linkedin-jobs-scraper`, endpoint `run-sync-get-dataset-items` | Scraping LinkedIn job postings | Generic Header Auth credential sending `Authorization: Bearer <Apify API token>` | Apify Console → Settings → Integrations → Personal API token |
| **Google Sheets API** | Storing/deduping job postings | OAuth2 (Google Sheets OAuth2 credential) | Google Cloud Console → OAuth Client ID (Web application) |
| **Google Drive API** | Exporting the sheet as `.xlsx` | OAuth2 (Google Drive OAuth2 credential) | Same Google Cloud OAuth client as above, with Drive API enabled |
| **Gmail API** | Sending the Excel export by email | OAuth2 (Gmail OAuth2 credential) | Same Google Cloud OAuth client as above, with Gmail API enabled |

All three Google credentials can reuse one OAuth Client ID/Secret from a single Google Cloud
project — just enable Sheets API, Drive API, and Gmail API on that project, and authorize each
n8n credential separately (each one requests its own scope).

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
- Apify's sync endpoint has a request timeout (180s configured here); widening the title/
  location lists multiplies the number of searches run and can approach that timeout.
- No AI filtering, ranking, or summarization of postings yet — this is pure fetch-and-list.
  A natural next step is inserting a Claude-powered node between "Normalize Jobs" and the
  Sheet write to score postings against a resume/preferences before they're recorded.
- Scraping LinkedIn via a third-party actor is against LinkedIn's Terms of Service. This setup
  is intended for personal, low-volume job search use.

## Setup (from scratch)

1. **Apify**: create an account, open `apify.com/bebity/linkedin-jobs-scraper`, click
   "Try for free," and copy your personal API token from Console → Settings → Integrations.
2. **Google Sheet**: create a sheet with a header row:
   `Job ID | Title | Company | Location | Work Type | Contract Type | Posted | Apply Link | LinkedIn URL | Date Added`
3. **Google Cloud OAuth client**: enable the Sheets, Drive, and Gmail APIs on one project,
   configure the OAuth consent screen (External, add yourself as a test user), and create an
   OAuth Client ID (Web application) — set the authorized redirect URI to the callback URL
   n8n shows when creating a credential (e.g. `http://localhost:5678/rest/oauth2-credential/callback`).
4. **Import** `n8n/linkedin-job-search.json` into n8n.
5. Fill in the four placeholders: the Apify Header Auth credential, the Google Sheets/Drive/
   Gmail OAuth2 credentials (same Client ID/Secret, separate authorizations), your real
   Google Sheet ID in both the Sheets and Drive nodes, and the recipient email address.
6. Run **Manual Run** once to verify end to end, then toggle the workflow **Active** so the
   Daily Schedule trigger runs automatically.
