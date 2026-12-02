# Salesforce PSA Solutions Portfolio

**Kiran Sunkara** · Salesforce PSA · Resource management analytics · AI-assisted solution delivery

[LinkedIn](https://www.linkedin.com/in/kiran-kumar-sunkara) · [View as website](https://kiransunkara74.github.io/salesforce-psa-solutions-portfolio/)

This portfolio collects internal tools I designed and built to solve real resource-management problems on Salesforce PSA (Certinia / FinancialForce PSA). Each solution is documented end to end: the business problem, requirements, design, development, testing, and guides for both users and developers.

All tools are built as live, read-only dashboards on **Claude** (Anthropic) that query Salesforce directly through a connector — no exports, no servers, no copied data.

---

## Solutions

| Solution | Problem it solves | Stack | Docs |
| --- | --- | --- | --- |
| [PTO & WFH Tracker](solutions/pto-wfh-tracker/) | One live view of leave, work-from-home, approvals, WFH quota and late requests across five delivery practices | Salesforce PSA · SOQL · Claude Dashboard artifact · d3.js | [User Guide](solutions/pto-wfh-tracker/docs/01-application-user-guide.md) · [Technical Design](solutions/pto-wfh-tracker/docs/02-technical-design-developer-guide.md) · [Design & Development](solutions/pto-wfh-tracker/docs/03-application-design-development-document.md) |
| [Resource Availability](solutions/resource-availability/) | Free hours per person and week net of leave and holidays, skills-based staffing, allocated vs actual, timecard compliance with Gmail draft follow-ups, and billable forecast with bench by practice | Salesforce PSA · SOQL · Claude Dashboard artifact · Gmail MCP · d3.js | [User Guide](solutions/resource-availability/docs/01-application-user-guide.md) · [Technical Design](solutions/resource-availability/docs/02-technical-design-developer-guide.md) · [Design & Development](solutions/resource-availability/docs/03-application-design-development-document.md) |

---

## What each solution includes

| Document | Audience | Contents |
| --- | --- | --- |
| **Application User Guide** | End users | Getting started, every screen and filter, common tasks, FAQs |
| **Technical Design & Developer Guide** | Developers and maintainers | Architecture, Salesforce objects and fields, SOQL datasets, business rules, how to change it |
| **Application Design & Development Document** | Stakeholders, reviewers | Business problem, requirements, use cases, solution options, development, testing, rollout |
| **Source** | Developers | Sanitised page code and query definitions |

---

## Skills demonstrated

- **Salesforce PSA data model** — timecards and splits, Est vs Actuals, assignments, schedules and schedule exceptions, resource requests, missing timecards, practices, regions, resources, approval history (`ProcessInstance`), custom objects
- **SOQL** — relationship queries, semi-joins, aggregates, parameterised filters with input validation
- **Solution design** — option analysis, read-only and least-privilege architecture, per-user data access
- **Data visualisation** — summary tables, KPI tiles, trend charts, capacity charts, donuts, traffic-light grids, treemap heat maps (d3.js)
- **Capacity and forecasting** — availability net of leave and holidays, allocated vs actual, billable forecast, held requests and probability-weighted revenue
- **Safe automation** — user-triggered Gmail drafts through MCP, never sent without review
- **Business analysis** — requirements, use cases, test design, user documentation
- **AI-assisted development** — building and iterating production tools with Claude

---

## Repository layout

```
.
├── README.md                      ← you are here
├── solutions/
│   ├── pto-wfh-tracker/
│   │   ├── README.md              ← solution overview
│   │   ├── docs/                  ← the three documents
│   │   ├── assets/screenshots/    ← anonymised screenshots
│   │   └── src/                   ← sanitised source (page + SOQL datasets)
│   └── resource-availability/     ← same layout
└── templates/
    └── solution-template/         ← starting point for the next solution
```

---

## A note on confidentiality

These tools run inside a private Claude workspace against a private Salesforce org. Company branding, employee names, record Ids and all Salesforce data have been removed from this repository. Screenshots are real views of the tools with people, managers and client names replaced by placeholders, and bill rates and revenue blurred.
