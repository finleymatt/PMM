# Reporting windows (browser-side, no flow)

The measure detail pages compute the open reporting window from today's date. No scheduled flow is required.

## Calendar

| Frequency | Period | Open | FY label |
|---|---|---|---|
| Quarterly | Q1 | Jan 1 - 31 | calendar year (Jan 2027 = FY27 Q1) |
| Quarterly | Q2 | Apr 1 - 30 | calendar year |
| Quarterly | Q3 | Jul 1 - 31 | calendar year |
| Quarterly | Q4 | Oct 1 - 31 | calendar year |
| Annually | Full year | Oct 1 - 31 | calendar year (Oct 2026 = FY26) |

## Override

An `ecm_reportingwindows` record switched On or Off on Manage Reporting Windows overrides the calendar for that
one period. What a record means today:

| Record | Meaning |
|---|---|
| Off | Closed, even during its scheduled dates (close early). |

Windows close on the last day of their opening month (Jan 31, Apr 30, Jul 31, Oct 31).
| On, scheduled close not yet passed | Open. Expires on its own at the scheduled close. |
| On, switched On **after** its scheduled close | A deliberate re-open (for example, extending Q4 into November). Open until switched Off or 90 days after it was switched On. |
| On, switched On during or before its scheduled dates and never switched Off | Expired. Ignored, so an old period never shows as current. Switch Off, then On again to re-open it. |

The rule uses the record's `modifiedon` date, so no new Dataverse column is needed. The Manage page shows the
result per record in its Effective Today column.

## What the pages do

| Page | Behaviour |
|---|---|
| `measure-detail-user.html` | Banner shows the open window or the calendar. A row is editable only while its `ecm_status` is open **and** its window is open. Annual: **New** shows only while the Annual window is open and no row exists for that FY; FY is pre-selected and locked. Quarterly: the first visit during an open window creates the row for that quarter with `ecm_status` = true and the measure target copied in. |
| `measure-detail-admin.html` | Same banner and auto-create. New, edit and delete stay unrestricted; FY and quarter are pre-selected but not locked. On load, if any Quarterly (Count) row's YTD is wrong it is repaired and the page reloads once. |
| `reporting-windows.html` | Automated Schedule table with the next occurrence of each window; toggles are the override. |

Auto-create does a live Web API `GET` for the quarter first, so two users opening the same measure do not create
two rows, and marks the browser session so a stale page cache cannot create a second one.

## YTD repair

Rows saved before the YTD fix keep the wrong Actual (YTD). Two repairs exist:

- Admin Export menu on the measures list: **Recalculate Actual YTD (Quarterly Count)** recomputes the running YTD for
  every quarterly-count row on the page and writes only the rows that differ. Run it once per environment after
  deploying.
- Opening a measure on the admin detail page repairs that measure's rows automatically.

## Toggling a window on Manage Reporting Windows

The toggle updates the `ecm_reportingwindows` record through the portal Web API first and falls back to the
Power Automate HTTP flow for the environment if the Web API is not enabled for that table. To drop the flow
dependency entirely, add site settings `Webapi/ecm_reportingwindows/enabled` = `true` and
`Webapi/ecm_reportingwindows/fields` = `ecm_status`, and give the admin web role Write on the table.

## Prerequisites in Power Pages

1. Site setting `Webapi/ecm_measureactual/enabled` = `true` (already in use for New and Edit).
2. Site setting `Webapi/ecm_measureactual/fields` must include `ecm_status` and `ecm_target` in addition to the
   fields already listed, or be `*`.
3. Table permission for the PMM User web role on `ecm_measureactual` must include Create (already required by the
   Annual New button) and Read.
4. `ecm_status` on `ecm_measureactual` is written as boolean `true`. If the column is a text or whole-number
   column, change the one line `ecm_status: true` in `ensureOpenWindowRow()` on both pages to match.

## Limits

- A quarterly row is created when someone first opens the measure during the window, not at 00:00 on the 1st.
  Rows that nobody opens are created by the first visitor, including an admin.
- Dates come from the visitor's browser clock.
- Power Pages caches Liquid output for up to 15 minutes, so a row created on first visit may take that long to show
  in the table. The banner says so when that happens.
