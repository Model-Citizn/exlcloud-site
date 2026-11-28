---
title: "Multi-Entity Reporting and FP&A in Xero: How the EXL Cloud Performance Pack Works"
author: "Lance Rubin"
date: 2026-12-01
excerpt: "Xero reports one organisation at a time. The EXL Cloud Performance Pack pulls actuals and budgets from every Xero entity you select, converts them to one reporting currency, and produces actual v budget, year-to-date and prior-year reporting with dashboards and 16 validation checks, so group FP&A runs from one workbook."
tags: ["FP&A", "Reporting", "Xero", "Multi-Entity", "EXL Cloud"]
heroType: "chart"
kind: "product"
skills: [19, 12, 6, 7, 15, 3, 10]
faq:
  - q: "Can Xero report across multiple organisations?"
    a: "Xero reports on one organisation at a time. Each Xero organisation is a separate ledger with its own chart of accounts, so there is no native group profit and loss across entities. Finance teams usually export each entity and combine them in Excel. The EXL Cloud Performance Pack automates that step by pulling actuals and budgets from every selected organisation into one workbook."
  - q: "What is the difference between multi-entity reporting and consolidation?"
    a: "Multi-entity reporting adds the results of several entities together in one reporting currency so you can analyse group performance. Consolidation goes further: it eliminates intercompany transactions and balances and applies accounting-standard currency translation to produce statutory group accounts. Use the Performance Pack for monthly management reporting and FP&A, and the EXL Cloud Consolidation Template when you need eliminations."
  - q: "How many months of data does the Performance Pack pull from Xero?"
    a: "You choose up to 24 prior monthly periods back from the end date set in Master Control. The calculation engine lays out 36 monthly columns, so the workbook can compare the current financial year to date with the prior year to date. Validation checks stop the report if the period count falls outside 1 to 24 or the chosen month is in the future."
  - q: "Can I report by department, region or division as well as by entity?"
    a: "Yes. The Performance Pack pulls Xero tracking categories, and every report and dashboard has dropdowns for organisation, tracking category 1, tracking category 2 and month. Changing one dropdown re-filters the whole engine, so the same workbook gives you a group view, a single-entity view, or a single region or department within an entity."
  - q: "Does the Performance Pack include budget versus actual reporting?"
    a: "Yes. It pulls Xero budgets alongside actuals, using the budget type you choose in Master Control. The Actual v Budget report shows year-to-date actual, prior year to date, percentage change on prior year, year-to-date budget and percentage variance to budget, plus monthly detail. On cost lines the variance sign is reversed, so a positive number always means a better-than-budget result."
  - q: "How do AI skills help with monthly reporting in the Performance Pack?"
    a: "EXL Cloud AI skills work inside the workbook through the Claude add-in for Excel. Skill 19 writes dashboard commentary from the P&L and chart data, Skill 12 builds variance analysis, Skill 6 drafts monthly management commentary and Skill 7 assembles a board paper. The skills draft; the finance team reviews and signs off every number and sentence before it goes out."
---

Month-end for a group on Xero usually looks the same. Export the P&L from entity one. Then entity two. Paste them into a master workbook, rename the accounts that don't match, convert the overseas entity at whatever rate is handy, and rebuild the variance table because last month's formulas pointed at the wrong rows.

I've run this process for fractional CFO clients with several Xero organisations each, and a board that wants the same pack every month. The Performance Pack is the workbook I built so that process stops being a copy-and-paste exercise. It now sits at the centre of how we deliver monthly reporting.

<div class="key-terms">
<h2>Key terms</h2>
<dl>
<dt>Xero organisation</dt><dd>A single company file in Xero, with its own chart of accounts, bank feeds and reports.</dd>
<dt>Target currency</dt><dd>The one currency every entity's figures are converted into for group reporting, set in Master Control.</dd>
<dt>Tracking category</dt><dd>A Xero reporting tag, such as region or department, that splits results inside an organisation.</dd>
<dt>Multi-entity reporting</dt><dd>Adding the results of several entities together in one currency to analyse group performance, without intercompany eliminations.</dd>
<dt>YTD and PYTD</dt><dd>Year to date and prior year to date: the months of the current financial year up to the chosen month, and the same months a year earlier.</dd>
<dt>FP&A</dt><dd>Financial planning and analysis: budgeting, forecasting and explaining performance against plan.</dd>
</dl>
</div>

## Can Xero report across multiple entities?

**Not natively.** Xero is a single-entity ledger, so each organisation reports on its own and there is no built-in group P&L across entities. That design suits most small businesses. It breaks down for groups, franchise networks, holding structures, offshore subsidiaries and fractional CFOs who look after several companies at once.

The gap is rarely the accounting. It is the monthly mechanics: getting consistent data out of each file, into one place, in one currency, with the same structure every month.

## How does the Performance Pack combine several Xero entities?

**You choose the settings once in Master Control and the pull does the rest.** Every selected entity lands in the same two tables, one for actuals and one for budgets, with each line carrying its organisation, account type, tracking categories, period, and its value in both the entity's own currency and the target currency.

| Setting in Master Control | What it controls |
|---|---|
| Organisations (mark with x) | Which Xero entities are pulled into the pack |
| End date and periods (up to 24) | The last reporting month and how far back the pull goes |
| Target currency | The single currency used for group figures |
| Accounting basis | Accrual or cash |
| Tracking categories | None, category 1, category 2 or both |
| Budget type | Which Xero budget is used for actual v budget |
| Financial year start | The month your financial year begins, which drives YTD and quarters |

From there, a single calculation engine adds up actual and budget amounts by organisation, account type, tracking category and month across 36 monthly columns. A star means "all", so the same engine gives you the whole group or any slice of it.

Every report and dashboard carries four dropdowns: organisation, tracking category 1, tracking category 2 and month. Change one and every report re-filters. The board pack, the CEO's regional view and the entity manager's own P&L all come from the same numbers.

## What reports does the Performance Pack produce for FP&A?

**It produces a P&L pivot, an actual v budget report, a blank report template and five dashboards, all fed by the same engine.**

| Report | The question it answers |
|---|---|
| Profit and Loss Pivot | What did each entity and account do, month by month? |
| Actual v Budget Report | Where are we year to date against budget and against last year? |
| Spare Report | A free layout for your own KPI summary, charts or commentary |
| Actuals Dashboard | How do revenue, expenses and EBITDA compare with the prior year? |
| Combo Dashboard | How is YTD actual tracking against plan, across 11 charts? |
| Revenue, Expense and EBITDA Dashboards | What is driving each section of the P&L? |

Behind the dashboards the engine also produces a three-month v YTD v prior-year block with variances, and a quarterly view by financial-year quarter. Those are the numbers most boards ask for first.

## Is combining entities the same as consolidation?

**No. The Performance Pack aggregates entities; it does not eliminate intercompany transactions.** Aggregation adds every selected entity together in the target currency. That is right for management reporting, trend analysis and FP&A. Statutory group accounts also need intercompany eliminations and currency translation under the accounting standards, which is what the EXL Cloud Consolidation Template is for.

If your entities trade with each other, management charges or intercompany loans will sit in the aggregated view. Most CFOs handle that one of two ways: map intercompany accounts to their own lines so they can be read separately, or run the Consolidation Template alongside the pack for the group statements. Our guide to [consolidating multi-entity and multi-currency reporting in Xero](/articles/how-to-consolidate-multi-entity-multi-currency-reporting-xero) covers the elimination side.

For the balance sheet view, the Positions & Returns workbook does for the balance sheet what the Performance Pack does for the P&L.

## How do you check the numbers before the board sees them?

**Sixteen validation checks run every time the workbook calculates, and any failure appears in red at the top of every sheet.** A blank alert line means every enabled check has passed.

The checks protect each stage of the report:

- **Settings:** the chosen month is not in the future, and the period count is between 1 and 24.
- **Raw data:** the actuals and budget tables are not empty, and budget data exists for every period.
- **Engine:** no formula errors, YTD revenue and expenses equal the sum of their months, and EBITDA equals revenue less expenses.
- **Reports:** dashboard revenue and expenses tie to the engine, the actual v budget figures tie, and the combo dashboard agrees with the revenue table.

The Gen 3 version adds a Mechanic Sheet that explains, engine by engine, how each number is built and which check protects it. When a director asks "where does that number come from?", you can trace it from the dashboard back to the Xero line in a few clicks. More on that in [EXL Cloud Gen 3: what's changed](/articles/exl-cloud-gen-3-whats-changed).

## How does a fractional CFO run month-end across several entities?

**Refresh, validate, analyse, then write.** The order matters, because commentary written on unvalidated numbers is the most expensive mistake in reporting.

1. **Refresh the pull.** Update the end date in Master Control, pull actuals and budgets, and refresh the pivot.
2. **Clear the checks.** Validation Checks must show zero errors before anything else happens. [Skill 03](/skills/clean-validate-data) and [Skill 10](/skills/anomaly-detection) help when the raw data needs cleaning or a new check.
3. **Find the variances.** [Skill 12](/skills/variance-analysis-reporter) builds a structured actual v budget and prior-year variance sheet, so the review starts from the material movements, not the noise.
4. **Draft the commentary.** [Skill 19](/skills/performance-report-dashboard-commentary) writes commentary for each dashboard from the P&L and chart data. [Skill 06](/skills/monthly-commentary-generator) drafts the monthly management narrative.
5. **Assemble the pack.** [Skill 07](/skills/board-paper-drafter) builds the board paper, and [Skill 15](/skills/meeting-prep-pack) prepares the key numbers and talking points for the meeting.

On client work I've added two controls on top of this. A staleness check confirms that every commentary block refers to the current month, because the most common error in a board pack is last month's sentence describing this month's number. A version comparison checks the new pack against last month's, so any movement in a closed month is explained before it is questioned.

Writing commentary and board papers used to take one to two days a month. With the skills it now takes two to three hours. Not instant, but it does take time, and every number and sentence is still reviewed before it goes out.

## When should you move from the Performance Pack to a 3-way model?

**When the question changes from "how did we perform?" to "what happens to cash?".** The Performance Pack is a P&L performance and FP&A tool. Once the board wants a forecast balance sheet, a cash runway or funding scenarios, you need the [3-Way Driver-Based Financial Model](/articles/three-way-driver-based-financial-model-xero-gen-3), which pulls the same Xero actuals and forecasts the P&L, balance sheet and cash flow together.

Many groups run both: the Performance Pack for the monthly pack, and the 3-way model for the quarterly reforecast and the funding conversation.

---

<p><em>The Performance Pack is part of the EXL Cloud workbook library and connects to Xero in 8 clicks. See the <a href="/features">full workbook library</a>, or start a free trial from the <a href="/pricing">pricing page</a>. To learn the FP&A and AI workflow end to end, the AI-Powered Accountant program on <a href="https://maven.com/modelcitizn" target="_blank" rel="noopener">Maven</a> covers it in depth.</em></p>
