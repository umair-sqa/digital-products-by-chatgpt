# Quick-Start Guide

## Purpose

This kit provides a repeatable way to agree project scope, manage revisions, assess changes, and hand over completed work. You can use the Markdown files directly, copy them into a document editor, or convert them to PDF.

## Before accepting a project

1. Understand the client's desired outcome.
2. List tangible deliverables and formats.
3. Define measurable acceptance criteria.
4. Write explicit exclusions and assumptions.
5. Identify client inputs, access, and third-party dependencies.
6. Agree milestones, review windows, revision allowance, and the communication channel.
7. Record fees and payment triggers in the governing agreement.
8. Make sure both sides approve the same SOW version.

## During delivery

1. Submit a named deliverable with a clear review request.
2. Ask for one consolidated set of feedback from the named decision-maker.
3. Compare requested corrections with the acceptance criteria.
4. Correct genuine non-conformance within the agreed scope.
5. Use a change request for new requirements or preference changes outside the agreed scope.
6. Do not start additional work until its cost and schedule impact are approved in writing.

## At handoff

1. Check each deliverable against the SOW.
2. Prepare the agreed files and documentation.
3. Record known limitations and open items.
4. Transfer access securely; never include credentials in the handoff pack.
5. Request acceptance and complete the agreed closeout steps.
6. Archive the final SOW, approvals, change requests, and delivery record.

## Recommended folder structure

```text
Client-Project/
├── 01-Agreement/
│   ├── SOW-v1.md
│   └── Change-Requests/
├── 02-Inputs/
├── 03-Working-Files/
├── 04-Reviews/
├── 05-Final-Delivery/
└── 06-Closeout/
    ├── Handoff-Checklist.md
    └── Acceptance-Record.md
```

## Practical operating rules

- Keep one authoritative SOW version.
- Give every deliverable a stable ID such as D-01.
- Give every change request an ID such as CR-001.
- Keep approvals in a traceable written record.
- Do not rely on chat memory for scope or approvals.
- Do not treat silence as acceptance unless a valid, explicit agreement supports that process.
- Separate bug fixes / failure to meet acceptance criteria from preference-based changes.
- Keep client secrets out of ordinary documents and spreadsheets.

## Using the CSV tracker

Open `07-project-scope-tracker.csv` in Excel, Google Sheets, LibreOffice Calc, or another CSV-compatible tool. Replace the sample rows, add one row per deliverable, and update status and approval references as work progresses.

Suggested statuses: Not started, In progress, In review, Changes requested, Accepted, Blocked, Excluded.

The CSV is intentionally software-neutral. It does not automate reminders, calculate invoices, or synchronize with a project-management platform.
