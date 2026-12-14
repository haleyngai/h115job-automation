# n8n Job Automation

Two [n8n](https://n8n.io) workflows that track internship applications and find new ones. Both share one Google Sheets tracker (`Resume Automation Tracking`).

## Workflows

### 1. Job Application Updates + Google Sheets AI Agent
File: [`workflows/job-application-updates.json`](workflows/job-application-updates.json)

1. **Email → spreadsheet:** reads incoming emails (Gmail, hourly), decides if they're relevant to a job application, and an AI agent updates the spreadsheet if needed (applied, rejected, assessment, interview, etc.).
2. **Spreadsheet → message:** any update in the spreadsheet is sent to the user as a Discord message. When an interview is scheduled, a calendar invite (`.ics`) is emailed so it can be added to Apple Calendar.
3. **Deadline reminders:** every day at 10 am the workflow checks deadlines for jobs that need action (OA / interview / to apply) and alerts the user on Discord up to 3 times before the deadline (7, 4 and 1 days left).

### 2. Job Search & Tailoring
File: [`workflows/job-search-and-tailoring.json`](workflows/job-search-and-tailoring.json)

Daily at 9:00AM New York time:
- scrapes LinkedIn internship postings (via Apify API)
- skips jobs already in the tracker
- filters for Summer 2027 software engineering internships
- ranks by company and location and keeps the top 20
- writes a tailored cover letter for each (Google Doc + PDF in a dated Drive folder)
- logs each job as `TO APPLY` in the tracker
- emails a digest of the top 20

## Setup

1. In n8n, go to **Workflows → Import from File** and pick a JSON file from `workflows/`.
2. Reconnect your own credentials: Gmail, Google Sheets, Google Sheets Trigger, Google Drive, Google Docs, Discord, OpenAI and Apify (HTTP header auth).
3. Point the Google Sheets nodes to your own spreadsheet. It needs these columns: `COMPANY`, `ROLE`, `DATE APPLIED`, `STATUS`, `ACTION DEADLINE`, `APPLY URL`, `MATCH SCORE`, `COVER LETTER DOC`, `COVER LETTER PDF`.
4. Update the email recipient, Discord user, Drive folder and candidate details in the cover-letter prompt.

Credential entries in the JSON are only references to credentials stored in n8n; no API keys or tokens are included.
