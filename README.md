# PMO Dashboards (Excel)

Three Excel workbooks for running a project week by week: status, risks, actions and capacity.

**Deutsch:** Drei Excel-Dateien für Statusbericht, Risikoliste sowie Maßnahmen und Auslastung. Die Dateien sind auf Englisch, alle Beispieldaten sind erfunden.

![Status dashboard](preview/status-dashboard.png)

## The files

| File | Question it answers | Sheets |
|---|---|---|
| [project-status-dashboard.xlsx](project-status-dashboard.xlsx) | Where does the project stand, and what does the sponsor have to decide? | Dashboard, Milestones, KPI History |
| [raid-tracker.xlsx](raid-tracker.xlsx) | Which risks, assumptions, issues and decisions are open? | RAID Log, Summary |
| [resource-action-tracker.xlsx](resource-action-tracker.xlsx) | Who owes what by when, and who is overloaded? | Actions, Resource Capacity |

Each workbook has its own sample data, so the figures do not add up across files.

## What is calculated

- **Milestones:** variance in days between baseline and forecast. One to five days turn amber, more than five turn red.
- **RAID Log:** score = probability × impact. From 15 red, from 10 amber, below that green.
- **Summary:** open and closed items per type, and the number of items at 15 or above.
- **Resource Capacity:** allocated days divided by 20 working days. From 85 % amber, above 100 % red.

The Dashboard sheet is filled in by hand. The rating is a judgement by the project manager and should not come from a formula alone.

![RAID log](preview/raid-log.png)

## How to use them

1. Save a copy and replace the sample rows.
2. Adjust the thresholds to your project. They are sample values.
3. Add new columns on the right, so the formulas keep their references.

The files open in Excel 2016 or later and in LibreOffice Calc.

The capacity view is a rough signal for planning talks. It does not replace time recording and says nothing about performance.

## Related

- [pmo-playbooks](https://github.com/armin-k-pm/pmo-playbooks): the matching templates as text
- [project-operating-rhythm](https://github.com/armin-k-pm/project-operating-rhythm): a fictional project week that uses both

Armin K, PMP® · [MIT licence](LICENSE)
