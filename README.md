# SOC 2 Audit Request Tracker: Quillstead, Inc. (mid-audit snapshot)

> **All data is fictional.** Quillstead, Inc., Brightline Assurance LLP, every person, date and finding are invented for a portfolio project. No real company data was used.

![Status dashboard](docs/dashboard.png)

## The job

**Hive, Security Compliance Analyst** · [Job posting](https://jobs.lever.co/hive/9e1ec9b1-a82a-47e9-9574-211efe142642)

## The requirement it proves

The role asks for someone who can **answer auditor requests, manage internal and external audits, and check that submitted materials are accurate.**

Most applicants say they can do this. This tracker shows it: a SOC 2 Type 2 audit on day 9 of fieldwork, with 40 auditor requests, real-looking late, rejected and ready items, and a QA checklist applied to three entries before anything reaches the auditor.

## What I built

| Tab | What it is | What it shows |
|---|---|---|
| **About** | Audit scope, snapshot date, legend, status rules | The snapshot date is one input cell; every "Late" and "Days Overdue" value recalculates from it |
| **Request Tracker** | 40 auditor requests (PBC list) | Each request mapped to a TSC criterion, a Quillstead control ID, an owner, an evidence type, a period or sample, and a due date. Workflow stage is a dropdown; tracker status and days overdue are formulas |
| **Status Dashboard** | Mid-audit view | Counts by status, by owner, and an auto-sorted "needs action" list (late, then rejected, then due soon) |
| **QA Checklist** | 10 pre-submission checks | What to check, how to verify it, and why the auditor cares |
| **QA Applied** | Checklist run on 3 entries | One pass (PBC-27), one caught before sending (PBC-17), one re-run after an auditor rejection (PBC-26). Results feed back into the tracker |

The control IDs come from the control matrix in my SOC 2 Starter Kit (Project 2 in this series), so this audit picks up where that readiness work left off.

### Snapshot at a glance (Dec 9, 2026)

| Accepted | Submitted | Ready to send | Rejected | Late | Due soon / open |
|---|---|---|---|---|---|
| 16 | 7 | 4 | 4 | 5 | 4 |

![QA applied to three entries](docs/qa-applied.png)

## How the tracker works

1. **Owner** collects evidence and moves the stage from *Not Started* to *Collecting* to *In QA*.
2. **Coordinator** (me) runs the 10-point QA checklist. Any fail sends it back to the owner.
3. Passed items move to *Ready to Send* and go up in the next upload batch, then become *Submitted*.
4. The **auditor** accepts or rejects. Rejections get the auditor's reason and a resubmit date, and the clock restarts.
5. The **Tracker Status** column works out *Late*, *Due Soon* or *Open* on its own from the due date and the snapshot date, so nobody has to remember to update it.

## How to run it

1. Download `Quillstead_SOC2_Audit_Tracker.xlsx`.
2. Open it in Excel, or in Google Sheets: **File → Import → Upload → Replace spreadsheet**.
3. Start on **Status Dashboard**. Then open **Request Tracker** and use the filter on **Tracker Status** to see only Late or Rejected items.
4. Try it: change a **Workflow Stage** dropdown, or change the snapshot date on **About** (cell C6), and watch the dashboard update.

`request_tracker.csv` is the same request list as plain text so changes show up as readable diffs on GitHub.

## What I would do differently in production

- **Use the auditor's portal or a GRC platform as the source of truth.** Tools like Vanta, Drata or the audit firm's request portal track uploads and auditor comments automatically. A spreadsheet works for a small audit but relies on people updating it.
- **Agree request IDs, due dates and the upload cadence with the auditor at kickoff,** and send evidence in fixed batches (for example, twice a week) so the auditor is not reviewing one file at a time.
- **Pull populations straight from systems** (HRIS, GitHub API, Google Workspace audit log) with saved queries, so the same query can be rerun and the auditor can trust the completeness.
- **Lock down evidence access.** Store evidence in a restricted folder, redact customer PII before upload, and log who sent what and when.
- **Escalate exceptions on day one.** A real control failure (like the 31-hour offboarding in PBC-17) goes to the control owner and leadership with a draft management response, not just a note in a cell.
- **Track time to accept** per owner, to find where evidence quality breaks down before the next audit.

## What I learned

- When checking the overdue items in the PBC tracker on day 9, I'd chase the late access reviews (PBC-18) first because they might be a real control failure, then the rejected risk assessment (PBC-05) because the auditor is already waiting, then the incident list nobody has started (PBC-37). To each owner I'd say exactly what's missing, give a new date, and offer to help.

## Files

```
Quillstead_SOC2_Audit_Tracker.xlsx   the tracker (5 tabs)
request_tracker.csv                  request list as plain text
docs/dashboard.png                   dashboard screenshot
docs/qa-applied.png                  QA Applied screenshot
```
