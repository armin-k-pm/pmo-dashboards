# PMO Dashboards (Excel)

Three Excel workbooks for project status, RAID tracking and resource/action management. Formulas + conditional formatting are wired up so you can drop them in and start filling them on day one.

Not fancy. Excel is what sponsors actually open — these are built around that fact, not against it.

> ⚠️ If you'd asked me 3 years ago I would have built these in Power BI. Honest lesson learned: 90% of sponsors won't open a PBIX. They will open an .xlsx attachment.

---

## Files

### 📊 `project-status-dashboard.xlsx`

Three sheets — a one-page status view + the underlying registers.

| Sheet | What's in it |
|---|---|
| **Dashboard** | Overall RAG, week-over-week KPI table (Schedule, Cost, Scope, Risk, Quality), top milestones, current exceptions. |
| **Milestones** | Register with baseline date, forecast date, variance (days), owner, status. Auto-coloured. |
| **KPI History** | 8-week trend (SPI / CPI / Risk score) with embedded line chart. |

**Uses:** week-on-week sponsor pack · Steering Committee pre-read · monthly review evidence.

### 🟢🟡🔴 `raid-tracker.xlsx`

One register for Risks, Assumptions, Issues and Decisions — the four logs that usually live as four scattered docs.

| Sheet | What's in it |
|---|---|
| **RAID Log** | 10 sample rows, type column, owner, due date, probability × impact = score (formula), status, mitigation. Conditional formatting on score (RED ≥15, AMBER 10–14, GREEN <10) and on status. |
| **Summary** | COUNTIFS-driven count of Open / Closed / Total per type. Updates as you edit the log. |

**Uses:** weekly RAID review · audit evidence · onboarding new PM to a running project.

### 👥 `resource-action-tracker.xlsx`

Combined action tracker + a lightweight resource capacity view. The two are deliberately in the same file — actions that overrun usually expose resource problems, and looking at them together saves opening two files.

- **Actions sheet** — 10 sample actions with priority + status + due-date conditional formatting
- **Resource Capacity** — 4-week forward view per person, utilisation % (total ÷ 20 days × 8h). RED if >100%, AMBER 85–100%, GREEN <85%

> Honest caveat: the utilisation calc is intentionally crude. It's a *signal*, not a forecast. Don't show this to HR.

**Uses:** weekly action review · resource sanity-check before SteerCo · early signal of overload before it becomes a complaint.

---

## How to use

Open in **Excel 2016+** or **LibreOffice Calc** — both render the conditional formatting and chart correctly.

1. Save a copy named after your project: `project-status-dashboard-projectX.xlsx`
2. Replace the sample rows — the formulas and formatting follow automatically
3. Don't add columns to the middle — the COUNTIFS / SUMIFS references will shift. Add at the end if needed.

---

## Why Excel, not Power BI?

Most sponsors and SteerCo members open the file once and look at it for 90 seconds. Excel is universally readable, easy to email, easy to print as evidence. Power BI is excellent for monthly programme-level reporting — but for a single project's weekly cadence, Excel is the right tool.

If you do need Power BI: the **KPI History** sheet exports cleanly as a CSV source for a PBIX file.

---

## Companion repos

- 📋 **[pmo-playbooks](https://github.com/armin-k-pm/pmo-playbooks)** — Markdown templates these dashboards reference (RAID, status report, decision brief, etc.)
- 🔁 **[project-operating-rhythm](https://github.com/armin-k-pm/project-operating-rhythm)** — Worked example showing how these dashboards plug into a weekly PMO rhythm

---

## License

[MIT](LICENSE) — fork, adapt, use commercially. Attribution appreciated but not required.

---

<sub>Part of [github.com/armin-k-pm](https://github.com/armin-k-pm) · Maintained by Armin K · PMP® · MSc Project Management</sub>
