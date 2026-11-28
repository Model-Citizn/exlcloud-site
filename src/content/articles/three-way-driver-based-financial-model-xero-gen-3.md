---
title: "Inside the 3-Way Driver-Based Financial Model: From Xero Actuals to a 60-Month Forecast"
author: "Lance Rubin"
date: 2026-12-08
excerpt: "The EXL Cloud 3-Way Driver-Based Financial Model pulls 12 months of Xero P&L and balance sheet actuals, maps them to a standard chart of accounts, and forecasts 60 months of integrated P&L, balance sheet and cash flow from drivers, with Base, Best and Worst scenarios, Monte Carlo output, investor dashboards and Power BI exports."
tags: ["Financial Modelling", "3-Way Model", "Xero", "Forecasting", "EXL Cloud"]
heroType: "flow"
kind: "product"
skills: [4, 9, 12, 14, 2, 20, 21]
faq:
  - q: "What is a 3-way driver-based financial model?"
    a: "A 3-way driver-based financial model forecasts the profit and loss, balance sheet and cash flow statement together, so every change flows through all three and the balance sheet balances in every period. Driver-based means the forecast is built from business drivers such as volume, price, headcount, debtor days and capital spend, rather than typed totals, so you can change an assumption and see its full effect."
  - q: "How do I build a 3-way forecast from Xero data?"
    a: "Pull at least 12 months of profit and loss and balance sheet actuals from Xero, map every account to a standard chart of accounts, and set a forecast method for each line. Then add driver schedules for revenue, cost of sales, wages, working capital, assets, debt, equity and tax. The EXL Cloud 3-Way Driver-Based Financial Model does the pull and mapping for you and provides each schedule."
  - q: "How far ahead does the EXL Cloud 3-way model forecast?"
    a: "The model holds 12 months of historical actuals from Xero and 60 monthly forecast periods, which is one year of actuals and five years of forecast. Annual financial statements roll the monthly results up by financial year, and the financial year end is set in Master Control, so the same model suits June, December or any other year end."
  - q: "Can the 3-way model run scenarios and Monte Carlo simulation?"
    a: "Yes. The Scenario Manager holds Base, Best and Worst assumptions for the key drivers, and a scenario dashboard compares the three side by side. The model also includes a Monte Carlo output sheet, which shows the range of likely results rather than a single forecast, and an investor dashboard covering funding and valuation for capital-raising conversations."
  - q: "Can I use the 3-way model with Power BI?"
    a: "Yes. The model includes Power BI export sheets for the income statement, balance sheet and cash flow statement, laid out as flat tables that Power BI can read directly. That lets you keep the forecast logic in Excel, where finance teams can audit it, and publish interactive dashboards in Power BI for executives and boards."
  - q: "What happens when a new account is added in Xero?"
    a: "When you pull again and regenerate the mapping tables, the model restores every mapping you committed previously and leaves any new account blank. Unmapped-account checks then flag the gap on the P&L and balance sheet check sheets, so a new Xero account cannot silently drop out of the forecast. Map it, apply the mapping and commit it for next time."
---

Most forecasts I review fail in the same place. Not the revenue logic, which is usually fine. The balance sheet. Someone built a careful P&L forecast, then plugged cash to make the balance sheet balance, and the plug quietly hid a working capital problem that turned up six months later as an overdraft.

A 3-way model removes the plug. Every forecast dollar of revenue becomes a debtor, then cash. Every hire becomes wages, PAYG, superannuation and a payable. If the balance sheet doesn't balance, the model tells you, in red, on every sheet.

<div class="key-terms">
<h2>Key terms</h2>
<dl>
<dt>3-way model</dt><dd>A forecast in which the P&L, balance sheet and cash flow statement are fully linked and reconcile in every period.</dd>
<dt>Driver-based forecast</dt><dd>A forecast built from operational drivers, such as volume, price, headcount and debtor days, instead of typed totals.</dd>
<dt>COA mapping</dt><dd>Linking each Xero account to the model's standard chart of accounts so actuals and forecasts line up.</dd>
<dt>Forecast logic</dt><dd>The method chosen for each account, for example a growth rate from the Scenario Manager or a volume times price schedule.</dd>
<dt>Monte Carlo simulation</dt><dd>Running a forecast many times with varied assumptions to show a range of outcomes and their likelihood.</dd>
</dl>
</div>

## What does the 3-Way Driver-Based Financial Model include?

**It includes the full chain: Xero data pull, account mapping, driver schedules for every part of the business, integrated monthly and annual statements, dashboards and validation.**

| Stage | Sheets | What happens |
|---|---|---|
| Settings and data | Master Control, Setup - Date, Data - Xero PL and BS | Choose the period and organisations, then pull 12 months of P&L and balance sheet actuals |
| Mapping | PL and BS Mapping, Value Check, PL and BS Check | Map Xero accounts to the model chart of accounts and prove nothing was lost |
| Forecast logic | PL_Logic, BS_Logic, Scenario Manager | Choose a forecast method per account and set Base, Best and Worst assumptions |
| Driver schedules | Revenue, COGS, Other Revenue and Expense, Roles, Staff, Salaries and Wages, Working Capital, Assets, Capital, Tax, Other Balance Sheet, Other Items | Build each forecast line from its drivers |
| Outputs | Output, Annual and Focused statements, Executive Summary, Management Report, Sources and Uses | Monthly and annual 3-way statements |
| Analysis | Scenario, Combo, Monte Carlo and Investor dashboards, Power BI exports | Compare scenarios, see the range of outcomes, brief investors and publish to Power BI |
| Control | Validation Checks, Mechanic Explainer | Prove it ties and explain how every number is built |

## How do you get Xero actuals into a 3-way forecast?

**Pull, map, check, then forecast.** The model is designed so the historical year is never typed in.

1. **Set the period.** In Master Control, choose the end month and year. The model holds 12 historical months and 60 forecast months.
2. **Set the chart of accounts.** Adjust the model's P&L and balance sheet chart of accounts on the COA sheet and refresh it.
3. **Pull from Xero.** List your connected organisations, mark the ones to include, and pull. P&L and balance sheet data land in their own data sheets.
4. **Map the accounts.** Generate the mapping tables, allocate each Xero account to a model account, apply the mapping, and commit it so next month's pull restores it automatically.
5. **Prove the mapping.** The Value Check compares totals before and after processing, and the P&L and balance sheet checks list any account that is still unmapped.

[Skill 04](/skills/trial-balance-mapper) speeds up step 4 when you are mapping a new or messy chart of accounts.

## How does the model forecast each part of the business?

**Each account gets a forecast method, and the detailed schedules handle the lines that need real drivers.**

- **Revenue:** volume times price across five channels, mapped to the model's revenue accounts.
- **Cost of sales:** per product, either a unit cost or a margin.
- **Other revenue and expenses:** specific amounts by account.
- **Salaries and wages:** roles with annual salary, FTE factor, rate increases and PAYG rate; staff with start and termination dates; superannuation rate.
- **Working capital:** revenue and expenses split across payment profiles for debtors, creditors and inventory, plus employment provisions such as PAYG, super payable and annual leave.
- **Assets:** capital expenditure with five fixed asset and five intangible asset depreciation profiles.
- **Capital:** up to three debt facilities, each credit foncier or custom, with maturity dates, limits, manual drawdowns or repayments and line fees; equity raisings, buybacks and dividends; and a terminal valuation for the DCF.
- **Tax:** GST rate, payment frequency and affected accounts; payroll tax rate and threshold by year; corporate tax rate, assessment frequency, and deferred tax assets and liabilities.
- **Other items:** bad debt provisions, prepayments, deferred revenue recognised over a chosen number of months, and accrued expenses.

Every input is a blue cell, every calculation is a black formula, and no business number is typed into a calculation. Those standards are set out in [Zero Hardcoding: The EXL Cloud Standard for Driver-Based 3-Way Models](/articles/zero-hardcoding-driver-based-3-way-model-standards).

## How do scenarios, Monte Carlo and the investor dashboard work?

**The Scenario Manager holds Base, Best and Worst assumptions, and the dashboards show what each one does to profit, the balance sheet and cash.** Growth-rate forecasts read their rates from the Scenario Manager, so switching scenario changes every dependent line at once.

The Monte Carlo output shows the spread of likely results rather than one number, which is a better answer to "how confident are you?" than a single forecast line. The investor dashboard, new in Gen 3, brings funding and valuation together for capital-raising conversations, and the Sources and Uses summary shows where funding comes from and where it goes.

Before you rely on any scenario, [Skill 20](/skills/assumption-output-reasonableness-check) tests whether the assumptions and outputs are sensible, for example whether Worst really is worse than Base, and flags anything outside a reasonable range.

## How do you know the 3-way model is right?

**The validation sheet runs 41 checks to prove it ties, and the Mechanic Explainer shows how it was built.** Each check can be enabled or disabled, and only enabled checks count toward the error total shown in red on every sheet.

| What is checked | Examples |
|---|---|
| Data and mapping | P&L and balance sheet totals match before and after processing; no unmapped revenue, expense or balance sheet values; mapping tables up to date after a date change |
| Inputs | Staff termination dates after start dates; unique role names; debtor, creditor and inventory profiles add to 100% |
| Statements | Annual, monthly and focused statements balance; Sources and Uses balances; monthly cash ties to the balance sheet |
| Integrity | No formula errors in the outputs; retained earnings roll forward; annual sales equal the sum of the months; one clean boundary between actuals and forecast |
| Warnings | Monthly cash goes negative in one or more periods |

That last one is a flag, not an error. A negative cash month is not a model fault. It is the most important thing the model can tell you.

For a deeper review, [Skill 09](/skills/assumption-register-builder) lists every input in a register, [Skill 21](/skills/model-best-practice-benchmark) benchmarks the model against best practice, and [Skill 14](/skills/change-log-audit-trail) records every change. The full method is in [How to Benchmark a Financial Model Against Best Practice](/articles/how-to-benchmark-a-financial-model-against-best-practice).

## When should you use the tracking-category version?

**Use it when you forecast by division, region or department, not just for the company as a whole.** The tracking-category version of the 3-way model carries Xero tracking categories 1 and 2 through the forecast, so each division gets its own driver-based view and the group still reconciles.

If you only need to report performance by entity or region, without a forecast balance sheet, start with the [Performance Pack](/articles/multi-entity-reporting-fpa-xero-performance-pack) instead.

---

<p><em>Want to see a 3-way model respond to its drivers? Try the <a href="/future">interactive 3-way model demo</a>, or download the model from the <a href="/features">workbook library</a>. For the theory, read <a href="https://www.modelcitizn.com/knowledge-hub/blogs/3-way-financial-modelling/" target="_blank" rel="noopener">3-Way Financial Model: Fundamentals</a> and <a href="https://www.modelcitizn.com/knowledge-hub/blogs/driver-based-planning/" target="_blank" rel="noopener">Driver Based Planning and Forecasting</a> on the Model Citizn Knowledge Hub.</em></p>
