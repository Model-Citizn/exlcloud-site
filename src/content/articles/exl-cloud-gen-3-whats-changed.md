---
title: "EXL Cloud Gen 3: What's Changed From Gen 1 to Gen 3, and Why It Matters"
author: "Lance Rubin"
date: 2026-12-01
excerpt: "Gen 3 is the latest generation of the EXL Cloud workbook library for Xero. Every workbook now explains itself: a Mechanic Sheet that traces each number, a glossary, validation checks you can switch on and off, a build record of every formula, and the AI skills that suit that workbook listed on its Instructions sheet."
tags: ["EXL Cloud", "Gen 3", "Financial Modelling", "Reporting", "AI"]
heroType: "trending"
kind: "product"
skills: [1, 2, 10, 14, 21]
---
**The short answer:** Gen 3 is the latest generation of the EXL Cloud workbook library for Xero. Every workbook now explains itself: a Mechanic Sheet that traces each number, a glossary, validation checks you can switch on and off, a build record of every formula, and the AI skills that suit that workbook listed on its Instructions sheet.

The first generation of EXL Cloud workbooks did one job each. Pull the P&L. Build a performance report. Run a 12-month cash flow scenario. They worked, but each one had its own layout, and the person who built it was often the only person who could explain it.

Gen 2 fixed the consistency problem. Gen 3 fixes the explanation problem. That matters more now that AI helps build and extend models, because a model you can't explain is a model you can't sign off.

## The explainable generation

Gen 3 is the explainable generation of the EXL Cloud library. It keeps everything Gen 2 introduced, including the standard layout, the zero-hardcoding rules and the validation sheet, and adds a layer that tells the user how the workbook works, what every term means, and whether the numbers can be trusted today.

The library itself is organised around three jobs finance teams do every month: reporting and FP&A, modelling, and financial control.

## Gen 1 to Gen 3 at a glance

Each generation added a layer: Gen 1 the outputs, Gen 2 the standards, Gen 3 the explanation.

| Feature | Gen 1 | Gen 2 | Gen 3 |
|---|---|---|---|
| Layout and navigation | Set by each workbook | One standard layout across the library | Same standard layout |
| Instructions sheet | Basic notes | Sheet directory, cell legend, refresh steps | Adds relevant AI skills and complex formula notes |
| Validation | Varied by workbook | PASS/FAIL checks rolled up to one status | Per-check Enabled toggle, warning states, checks that stop a bad pull |
| Explaining the numbers | Ask the builder | Plain-English formula notes | Mechanic Sheet: logic flow, glossary, engine walkthrough |
| Build record | None | None | Formula Map of every formula cell |
| AI skills | None | Separate skills library | Skills matched to each workbook on its Instructions sheet |

The Gen 2 standards are covered in [Zero Hardcoding: The EXL Cloud Standard for Driver-Based 3-Way Models](/articles/zero-hardcoding-driver-based-3-way-model-standards). The rest of this article covers what Gen 3 adds.

## The Mechanic Sheet: every workbook explains itself

A Mechanic Sheet is the workbook's own manual, written for the person who has to explain a number. It sits second in every Gen 3 workbook, straight after the Instructions sheet, and is read-only.

Each Mechanic Sheet follows the same structure:

1. **Logic flow.** A top-to-bottom diagram of how a number travels: settings and raw data, the calculation engine, engine outputs, reports and dashboards, then validation. Each box only uses the box above it.
2. **Glossary.** Every acronym and abbreviation used in the workbook, with where it appears.
3. **Engine walkthrough.** Each calculation engine in plain English, with the exact cell references that build each number and a health check for that stage.
4. **Cross-cutting mechanics.** Sign conventions, refresh order, the alert line and how to trace any number back to the Xero line it came from.
5. **Validation coverage.** A table of every check and the stage of the workbook it protects.

The test I use is simple. If a director points at a number in a board pack, can the analyst explain it in under a minute without opening the formula bar? With a Mechanic Sheet, they read the answer off the page.

## Validation checks you can switch on and off

Every check returns a flag, the flags roll up to one error count, and the error message appears in red at the top of every sheet. A blank alert line means every enabled check has passed.

Gen 3 adds three refinements:

- **Enabled toggle.** Each check can be switched on or off in the Enabled column, so a check that doesn't apply to your data does not keep the whole workbook in an error state.
- **Warnings that don't block.** Data-quality flags are reported as warnings and are not counted as errors, so a missing optional table does not hide a real problem.
- **Checks that stop a bad pull.** In workbooks such as the Financial Control Master Toolkit and the R&D claim template, the critical settings checks must pass before the Xero pull runs, so you can't overwrite good data with a pull from the wrong period.

[Skill 10](/skills/anomaly-detection) adds new PASS/FAIL checks to any workbook in the same pattern.

## The Gen 3 library

The library is grouped by the three jobs finance teams do every month, each with its own workbooks.

| Pillar | Workbooks |
|---|---|
| Reporting and FP&A | Performance Pack (Performance Reports for Xero), Positions & Returns, Profit & Loss Insights, Trial Balance Insights, Accounts Receivable Insights, Accounts Payable Insights, Consolidation Template |
| Modelling | 3-Way Driver-Based Financial Model (with a tracking-category version), One-Way Cash Flow Scenario Model, One-Way Profit Performance Scenario Model, Weekly Cash Flow Model, Human Capital Model, Accounts Receivable Model, Weel Expense Model, Advanced Rolling Property Development Model |
| Financial control automation | Financial Control Master Toolkit, data push workbooks (manual journals, bank transactions, invoices and bills, quotes, chart of accounts), Bookkeeping Quoting Tool, Australian R&D claim template |

Underneath sit the data pull workbooks: profit and loss, balance sheet and budgets, trial balance, account transactions, invoices and bills, contacts, chart of accounts and FX rates.

Each area has its own guide: [multi-entity reporting and FP&A](/articles/multi-entity-reporting-fpa-xero-performance-pack), [the 3-way driver-based model](/articles/three-way-driver-based-financial-model-xero-gen-3) and [financial control automation](/articles/financial-control-automation-xero-excel). Running across all three is [AI enablement](/articles/ai-enablement-finance-claude-skills-deterministic-excel): the Claude skills plus the deterministic Excel (Power Query, LAMBDA, VBA) behind them.

## The right skills, listed in every workbook

Every Gen 3 Instructions sheet lists the AI skills that suit that workbook, with a download link. You don't have to work out which of the 20+ skills applies.

| Workbook | Skills listed on its Instructions sheet |
|---|---|
| 3-Way Driver-Based Financial Model | 04 Trial Balance Mapper, 09 Assumption Register Builder, 12 Variance Analysis Reporter, 14 Change Log & Audit Trail |
| Performance Pack | 03 Clean & Validate Data, 05 Period Table Builder, 10 Anomaly Detection |
| Human Capital Model | 17 Human Capital Report Commentary, 10 Anomaly Detection, 14 Change Log & Audit Trail |
| Financial Control Master Toolkit | 03 Clean & Validate Data, 10 Anomaly Detection |

The skills run through the Claude add-in for Excel. They follow the same standards as the workbooks, which is what makes their output checkable. [Skill 21](/skills/model-best-practice-benchmark) benchmarks a whole model against those standards, and [Skill 14](/skills/change-log-audit-trail) adds the change log and Claude log that record what changed and who, or what, changed it.

## Why explainability matters more with AI

Speed without explanation moves the risk; it doesn't remove it. AI can extend a model in minutes. The reviewer still has to understand the result, and the board still holds the finance team accountable for it.

Gen 3 gives the reviewer three things to work from: the Mechanic Sheet to understand the logic, the Validation Checks to prove it ties, and the Formula Map to see exactly what is in the workbook. That is the same discipline an auditor applies to a ledger, applied to a model.

## Frequently asked questions

### What is EXL Cloud Gen 3?

EXL Cloud Gen 3 is the third generation of the EXL Cloud workbook library for Xero and Excel. It keeps the Gen 2 structure and standards, and adds explainability to every workbook: a Mechanic Sheet that shows how each number is built, a glossary, switchable validation checks that can stop a bad data pull, a formula-level build record, and the relevant AI skills listed on each Instructions sheet.

### What is the difference between EXL Cloud Gen 2 and Gen 3?

Gen 2 standardised the library: consistent Instructions sheets, navigation, formatting, formula notes and validation checks rolled up to one status. Gen 3 builds on that by making each workbook explain itself. It adds the Mechanic Sheet, an acronym glossary, per-check Enabled toggles with PASS, FAIL and warning states, checks that stop a data pull when settings are wrong, and a Formula Map of every formula.

### What is a Mechanic Sheet in an EXL Cloud workbook?

A Mechanic Sheet is a read-only sheet that explains how the workbook works in plain English. It shows the logic flow from settings to raw data, calculation engines, reports and validation, defines every acronym used, walks through each engine with the cell references that build each number, and lists which validation check protects each stage. It is the first place to look when a number needs explaining.

### Which workbooks are in the EXL Cloud library?

The library covers three areas. Reporting and FP&A includes the Performance Pack, Positions & Returns, Insights dashboards and the Consolidation Template. Modelling includes the 3-Way Driver-Based Financial Model, cash flow and profit scenario models, the Weekly Cash Flow Model and the Human Capital Model. Financial control automation includes the Financial Control Master Toolkit, data push workbooks and bookkeeping tools.

**Go deeper:** <a href="https://www.modelcitizn.com/knowledge-hub/blogs/error-checks-excel/" target="_blank" rel="noopener">Error Checks for Excel</a> and <a href="https://www.modelcitizn.com/knowledge-hub/blogs/3-way-financial-modelling/" target="_blank" rel="noopener">3-Way Financial Model: Fundamentals</a> on the Model Citizn Knowledge Hub.

---

<p><em>Gen 3 workbooks are rolling out across the EXL Cloud library. See the <a href="/features">workbook library</a>, browse the <a href="/skills">AI skills</a>, or start a free trial from the <a href="/pricing">pricing page</a>.</em></p>
