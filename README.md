# job-radar

job-radar scans a broad internship pool three times a day, filters for relevant Fall 2027 software engineering co-ops, and appends unseen applications to Google Sheets. It reads employer postings to check pay at smaller companies.

The source is [SimplifyJobs/Summer2027-Internships](https://github.com/SimplifyJobs/Summer2027-Internships). Despite its name, the feed also carries off-season terms such as Fall 2027. A feed with no listing updates in 14 days fails the scan, even if its HTTP response succeeds.

The pooled feed contains applications across Greenhouse, Lever, Ashby, SmartRecruiters, Workday, and company career sites. job-radar identifies the application platform from each URL and writes it to the `Platform` column.

## Pipeline

```text
pooled feed -> normalize -> employer pay checks -> filter and rank -> dedupe state -> Google Sheet -> email digest
```

The cron runs at 09:00, 13:00, and 17:00 Pacific during daylight saving time. GitHub Actions uses UTC, so the runs occur one hour earlier locally during standard time.

One failed pool fetch fails the run before touching the sheet or state. Sheet writes happen before `data/state-fall-2027.json` changes, so a failed sheet write gets retried on the next run.

The sheet determines which rows are missing. A job recorded in state but absent from `Fall 2027 Co-ops` gets restored on the next scan if it still passes the filter.

Every successful scan sorts complete `Fall 2027 Co-ops` rows by Posting Date, newest first. Undated jobs appear last. The header stays in row 1, and statuses move with their jobs.

## Local use

Requires `uv` and Task.

```bash
task install
task test
task dry-run
```

`task dry-run` fetches the live pool and runs the full filter without credentials. It does not write the sheet, send email, or change state.

`task run` performs the same path used by the scheduled GitHub Action. It requires the Google environment variables below.

## Google Sheets setup

1. Create a Google Cloud project.
2. Enable the Google Sheets API.
3. Create a service account and download its JSON key.
4. Create a spreadsheet.
5. Share the spreadsheet with the service account's `client_email` as an editor.
6. Copy the spreadsheet ID from the URL segment between `/d/` and `/edit`.

The pipeline owns a worksheet named `Fall 2027 Co-ops`. It creates that tab if needed and leaves other tabs untouched. It writes the header only when the owned tab is empty. A nonempty mismatched header fails loudly instead of overwriting data.

Set these GitHub Actions secrets:

| Secret | Required | Value |
| --- | --- | --- |
| `JOB_RADAR_SHEET_ID` | Yes | Spreadsheet ID only |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Yes | Complete service account JSON |
| `SMTP_USER` | No | Gmail or Google Workspace sender |
| `SMTP_PASSWORD` | No | Gmail app password |
| `NOTIFY_EMAIL` | No | Digest recipient |

Missing email settings skip email but do not block the scan or sheet update.

A scan emails you when it finds new jobs or changed application URLs. After 7 days without an email it sends a short "still running" note. A failed run emails a link to its logs.

## Sheet columns

| Column | Value |
| --- | --- |
| Company | Company name from the pooled listing, with legal suffixes removed |
| Role | Posting title |
| Location | Up to three merged locations |
| Remote? | `Yes` when the listing indicates remote work |
| Posting Date | Published date when present |
| Date Found | First scan date in Pacific time |
| Source | `pool` |
| Application URL | Preferred direct application link |
| Careers URL | Company careers page when supplied |
| Platform | Greenhouse, Lever, Ashby, SmartRecruiters, Workday, or Other |
| Status | Starts as `Not Applied`; later edits are preserved |

The pipeline appends jobs, refreshes stale application URLs, and sorts complete rows by posting date. It never rewrites `Status`.

## Zero2sudo imports

On September 30, 2026, a signed-in browser session supplied Zero2sudo Story links and the [Direct Consideration newsletter](https://directconsideration.com/p/direct-consideration-008). Employer pages were checked before writing through `gws`: 3 additional jobs were appended and 4 existing matches were tagged in `Source`.

These imports are separate from the scheduled pool scan. Instagram's [oEmbed endpoint](https://developers.facebook.com/documentation/instagram-platform/oembed) does not support Stories. A Google OAuth client grants Google access, not access to another Instagram account's Stories. No unattended Story collector is configured. Local `gws` credentials live outside this repository in `~/.config/gws`.

## Selection rules

A listing already comes from the curated internship and student-opportunity pool. Its
title does not need to contain `intern`, `internship`, or `co-op`. It must:

- match software engineering, machine learning, infrastructure, distributed systems, platform, robotics software, or research engineering;
- target undergraduate candidates or leave degree level unstated;
- include a US location, remote eligibility, or an unqualified location;
- state Fall 2027 in the feed's term labels, the title, or the apply URL, and name no other term in the title or URL.

Posting age does not matter: the feed marks closed listings inactive, and the sheet prevents repeats.

The filter also reads the feed's term years and degree requirements. A generic title cannot hide a missing Fall 2027 term or a graduate-only requirement. Unlabeled postings are excluded, since the feed leaves most Summer postings unlabeled.

Product management, analytics, IT support, QA, quantitative research, senior roles, graduate-only roles, and narrow frontend, mobile, or security roles are excluded.

Prominent employers pass the company/pay rule regardless of posted pay. Other employers require a verified USD base-pay minimum of at least $30/hour; missing pay, unreadable postings, and ranges starting below $30 are excluded. The reviewed prominent-employer list lives in `src/radar/triage.py`; it includes Deloitte and excludes Zoox from the pay exemption. This classification reflects the requested preference, not an objective company ranking.

Pay checks use employer pages and public ATS endpoints. Annual salary converts at 2,080 hours, so $30/hour equals $62,400/year. Monthly and weekly amounts use the same full-time assumption. Bonuses, housing stipends, and benefits do not count as base pay. Existing sheet rows remain as application history; this rule controls future scan eligibility.

Among eligible jobs, the ranking is company-neutral. It orders by role category, posting recency, geographic preference, company name, and role name.

## Dedupe and state

The Summer 2027 search ended on December 16, 2026. Its rows stay in the archived Summer spreadsheet's `Job Radar` tab, and its state file was deleted. The Fall tab and state start fresh, so a Fall posting titled like an earlier Summer one is not mistaken for already seen. On December 16, 2026, the Fall tab was seeded with every eligible Fall 2027 posting regardless of age.

The identity key is normalized company plus normalized role. Location and URL do not affect identity, which merges multi-city copies and lets a moved application update its existing row.

`data/state-fall-2027.json` records seen keys, application URLs, and the date of the last email. The scheduled workflow commits that file after a successful sheet update. Missing sheet rows are restored without clearing state. Existing rows keep their status.

## Commands

```bash
task test
task dry-run
task run
```

`task test` is offline. `task dry-run` reads the live pool but writes nothing. `task run` writes Google Sheets, optionally sends email, and saves state.
