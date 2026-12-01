# Resource Availability

> Who is free, who is over-booked, whether time was charged as planned, and how much billable work lies ahead — one live view across five delivery practices, straight from Salesforce PSA.

![Status](https://img.shields.io/badge/status-in%20production-2ea44f) ![Platform](https://img.shields.io/badge/platform-Claude%20Dashboard-8a63d2) ![Source](https://img.shields.io/badge/data-Salesforce%20PSA-00a1e0) ![Salesforce](https://img.shields.io/badge/Salesforce-read--only-lightgrey) ![Gmail](https://img.shields.io/badge/Gmail-drafts%20on%20request-ea4335)

<!-- Add an anonymised screenshot here: ![Team availability](assets/screenshots/team-availability.png) -->

## The problem

Resource Planner shows allocations, but not free hours after PTO and holidays across a whole practice and several weeks. Holidays live in three places (timecards, Resource Planner, and the India holiday calendar) and were easily double counted. Staffing meant cross-checking a skills sheet by hand, comparing allocated with charged hours meant filtering the Est vs Actuals report, and every Monday someone chased missing timecards one email at a time. Billable forecast, held requests, revenue and bench were never visible together.

## The solution

A dashboard running **30 live read-only SOQL queries** plus a skills file, with four tabs:

| Tab | Highlights |
| --- | --- |
| **Team availability** | Free hours per person and week (or day) after project, PTO and holiday hours · capacity chart with over-booking line · Resources table with booked % and first free week · assignment drill-down · India holidays counted once |
| **Staff an assignment** | Match a new assignment's skills (rating 1–4) and hours against everyone's real availability |
| **Allocated vs actual** | Planned vs charged hours in four views (all / billable × approved / approved + submitted) · last week's timecard compliance · PSA timecard violations · **Gmail drafts** for follow-ups, never sent automatically |
| **Forecasted Hours** | Future billable and non-billable hours with revenue · held requests and probability-weighted revenue · billable / held / non-billable / bench share of capacity per practice |

## Architecture

```mermaid
flowchart TD
    SF[("Salesforce PSA<br/>Est vs Actuals, assignments, schedules, timecards,<br/>resource requests, missing timecards, contacts")]
    CN["Salesforce MCP connector<br/>soqlQuery · each viewer's own login"]
    DS["Datasets<br/>30 read-only SOQL queries + 1 skills file"]
    LD["Loaders (30)<br/>flatten Salesforce records"]
    CA["Calcs (16)<br/>40-hour week · holidays counted once · held requests"]
    PG["Page<br/>Team availability · Staff an assignment<br/>Allocated vs actual · Forecasted Hours"]
    PR["Saved filters<br/>practices · weeks · roles · codes · people"]
    GM["Gmail (optional)<br/>create_draft only · never sends"]
    SF --> CN --> DS --> LD --> CA --> PG
    PG -- filter change --> PR -- re-runs queries --> DS
    PG -. on click .-> GM
```

## Key design decisions

- **Est vs Actuals as the main source** — exactly what Resource Planner shows, estimates and actuals per week.
- **Holidays counted once** — the largest of holiday timecards, Resource Planner holiday codes and the India holiday list.
- **User-chosen project codes** — teams decide whether internal codes count as project work.
- **Strict query inputs** — dates passed as numeric year + day-of-year with min/max rules; placeholder Ids keep `IN (...)` lists valid.
- **Drafts, never send** — every follow-up email is reviewed by a person before it goes out.
- **Leadership's own numbers** — timecard violations use PSA's Missing Timecard records with the leadership report's filters.

## Documentation

1. [Application User Guide](docs/01-application-user-guide.md)
2. [Technical Design & Developer Guide](docs/02-technical-design-developer-guide.md)
3. [Application Design & Development Document](docs/03-application-design-development-document.md)

## Source

[`src/`](src/) holds a sanitised copy: the page (`index.html`), 31 dataset definitions and default settings. Branding, employee names and Salesforce record Ids are replaced with placeholders. **The skills file is not published** (it holds named self-ratings); `datasets/skills.json` describes its expected shape instead.

## Tech stack

Salesforce PSA (Certinia) · SOQL · Claude Dashboard artifact · Claude MCP connectors (Salesforce, Gmail) · JavaScript · d3.js · HTML/CSS
