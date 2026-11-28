---
title: "EXL Cloud Gen 1 to Gen 3: How the Workbooks Have Evolved, and What Gen 3 Adds"
author: "Lance Rubin"
date: 2026-12-01
excerpt: "Gen 1 workbooks were built and checked entirely by people. Gen 2 added AI-written content around that human logic to explain each workbook's purpose, structure and checks, with no AI-built logic. Gen 3, due in Q1 2027, adds AI-built automations, dashboards and logic, plus a Mechanic Sheet and a Human vs AI register that show exactly what was built by whom."
tags: ["EXL Cloud", "Gen 3", "Financial Modelling", "AI", "Transparency"]
heroType: "trending"
kind: "product"
skills: [1, 2, 10, 14, 21]
---

**The short answer:** Gen 1 workbooks were built and checked entirely by people. Gen 2 added AI-written content around that human logic to explain each workbook's purpose, structure and checks, with no AI-built logic. Gen 3, due in Q1 2027, adds AI-built automations, dashboards and logic, plus a Mechanic Sheet and a Human vs AI register that show exactly what was built by whom. Every generation is tested before release, with free ongoing support for any bug or error fix.

Firms and finance teams across Australia, New Zealand, the UK and South Africa ask me two questions about AI and our workbooks. Did AI build this? And if it did, how would I know?

The honest answer depends on the generation, so here it is, generation by generation. Gen 3 answers the second question inside every workbook.

## Three generations at a glance

Each generation kept the logic before it and added a layer on top.

| | Gen 1 | Gen 2 | Gen 3 (Q1 2027) |
|---|---|---|---|
| Who built the logic | Trained professional modellers and actuaries; 100% human | The same human-built logic and structure | Human-built logic plus AI-built additions |
| What AI contributed | Nothing: pre-AI | Content around the logic to explain purpose, structure and validations | Automations, dashboards, logic bolt-ons and scenario dashboards |
| AI-built formulas or outputs | None | None, other than content that aids visibility | Yes, each one recorded in the Human vs AI register |
| How you can tell | Built and checked by people | Instructions, formula notes and check descriptions | Mechanic Sheet, Formula Map and Human vs AI register in every workbook |
| Tested before release | Yes | Yes | Yes |

## Gen 1: built and checked by people

Every Gen 1 workbook was constructed by trained professional modellers and actuaries, and checked by them before release. No AI was involved in the build. The reports, models and data pulls in the library today all start from that human-built core: the Performance Pack, Positions & Returns, the scenario models, the Insights dashboards and the Xero data pulls.

## Gen 2: AI for transparency, not logic

Gen 2 used AI to write the content that sits around the logic, so anyone opening a workbook can understand what it is for, how it is laid out and what its checks prove. The logic itself did not change. AI did not build formulas, calculations or outputs in Gen 2.

What Gen 2 added to each workbook:

- **An Instructions sheet** with a sheet directory, a cell legend and step-by-step refresh instructions.
- **Complex formula notes** that explain the hardest formulas in plain English, with their exact location.
- **Plain-English validation checks** that say what each check protects, all rolled up to one status on every sheet.
- **Relevant skills** listed on the Instructions sheet, with a download link for each.

## Gen 3: AI-built, and it tells you so

Gen 3 is the first generation where AI builds content inside the workbook: automations, dashboards, logic bolt-ons and scenario dashboards. Examples in development include an Investor Dashboard for funding and valuation in the 3-Way model, and additional integrity checks such as the retained earnings roll-forward.

Because AI now builds some of the content, Gen 3 shows you exactly where. Every Gen 3 workbook includes three things for transparency:

1. **A Mechanic Sheet.** The workbook's own manual: a logic-flow diagram from settings to raw data, calculations, reports and checks; a glossary of every acronym; an engine-by-engine walkthrough with the cell references that build each number; and a table showing which validation check protects each stage.
2. **A Human vs AI register.** Every sheet, formula, chart and table, marked as built by a person or built with AI, with a summary of the AI share on the Mechanic Sheet.
3. **A Formula Map.** Every formula cell in the workbook, by sheet and cell, with who built it.

These go to customers on purpose. If you are signing off a forecast or a board pack, you should be able to see which parts were built by a person and which with AI. Gen 3 puts that on a sheet, not in a promise.

## The Mechanic Sheet: tracing any number

The test I use is simple. If a director points at a number in a board pack, can the analyst explain it in under a minute without opening the formula bar? With a Mechanic Sheet, they read the answer off the page.

The Mechanic Sheet works top to bottom: each box in the logic flow only uses the box above it. If a dashboard number looks wrong, you work back up, from the dashboard to the calculation engine to the data sheet to the Master Control settings, with the exact cell at every step.

## Tested before release, supported after

Every workbook in every generation is tested and checked before release. If you find a bug or an error after release, fixes are covered by free ongoing support. That applies equally to logic built by a person and logic built with AI.

## The workbook library

The library covers three areas of finance work, with AI enablement running across all of them.

| Area | Workbooks |
|---|---|
| Reporting and FP&A | Performance Pack (Performance Reports for Xero), Positions & Returns, Profit & Loss Insights, Trial Balance Insights, Accounts Receivable Insights, Accounts Payable Insights, Consolidation Template |
| Modelling | 3-Way Driver-Based Financial Model, One-Way Cash Flow Scenario Model, One-Way Profit Performance Scenario Model, Weekly Cash Flow Model, Human Capital Model, Accounts Receivable Model, Weel Expense Model, Advanced Rolling Property Development Model |
| Financial control automation | Financial Control Master Toolkit, data push workbooks (manual journals, bank transactions, invoices and bills, quotes, chart of accounts), Bookkeeping Quoting Tool, Australian R&D claim template |

Underneath sit the data pull workbooks: profit and loss, balance sheet and budgets, trial balance, account transactions, invoices and bills, contacts, chart of accounts and FX rates.

Each area has its own guide: [multi-entity reporting and FP&A](/articles/multi-entity-reporting-fpa-xero-performance-pack), [the 3-way driver-based model](/articles/three-way-driver-based-financial-model-xero) and [financial control automation](/articles/financial-control-automation-xero-excel). Running across all three is [AI enablement](/articles/ai-enablement-finance-claude-skills-deterministic-excel): the Claude skills, plus the deterministic Excel (Power Query, LAMBDA, VBA) behind them.

## Why the register matters more with AI

AI can extend a model in minutes. The reviewer still has to understand the result, and the board still holds the finance team accountable for it. Speed without transparency moves the risk; it doesn't remove it.

Gen 3 gives the reviewer three things to work from: the Mechanic Sheet to understand the logic, the Validation Checks to prove it ties, and the Human vs AI register to see exactly what AI contributed. [Skill 14](/skills/change-log-audit-trail) keeps the same record for any change you make afterwards, and [Skill 21](/skills/model-best-practice-benchmark) benchmarks the whole model against the standard.

## Frequently asked questions

### When will EXL Cloud Gen 3 be released?

Gen 3 is in development and expected in Q1 2027. Gen 2 workbooks remain the current release until then. Gen 3 workbooks will roll out across the library, each tested and checked before release.

### Was AI used to build EXL Cloud workbooks?

Not in Gen 1, which was built and checked entirely by trained modellers and actuaries. In Gen 2, AI wrote the explanatory content around the human-built logic, such as instructions, formula notes and check descriptions, but built no formulas or outputs. In Gen 3, AI builds automations, dashboards and logic additions, and the Human vs AI register shows exactly which ones.

### What is the Human vs AI register?

It is a sheet in every Gen 3 workbook that lists each sheet, formula, chart and table and records whether a person built it or it was built with AI. The Formula Map lists every formula cell the same way. Both ship to customers so you can see what AI contributed before you rely on the numbers.

### What support is included if I find an error?

Every workbook is tested and checked before release. If you find a bug or an error afterwards, the fix is covered by free ongoing support, whichever generation the workbook belongs to and whether the logic was built by a person or with AI.

**Go deeper:** <a href="https://www.modelcitizn.com/knowledge-hub/blogs/error-checks-excel/" target="_blank" rel="noopener">Error Checks for Excel</a> and <a href="https://www.modelcitizn.com/knowledge-hub/blogs/3-way-financial-modelling/" target="_blank" rel="noopener">3-Way Financial Model: Fundamentals</a> on the Model Citizn Knowledge Hub.

---

<p><em>Gen 2 workbooks are available now and connect to Xero in 8 clicks; Gen 3 is due in Q1 2027. See the <a href="/features">workbook library</a>, browse the <a href="/skills">AI skills</a>, or start a free trial from the <a href="/pricing">pricing page</a>.</em></p>
