---
title: "EXL Cloud Gen 2 to Gen 3: AI-Built, Human-Checked and Measured"
author: "Lance Rubin"
date: 2027-01-01
excerpt: "Gen 2 workbooks are 100% human-built, with AI-written structure and Claude skills around them. In Gen 3, AI builds real model content (formulas, dashboards, charts and tables) to our modelling standard, a person checks all of it, and every workbook shows how much of it AI built as two numbers."
tags: ["EXL Cloud", "Gen 3", "AI", "Transparency", "Financial Modelling"]
heroType: "chart"
kind: "product"
skills: [14, 21, 10, 6, 16, 20]
---

**The short answer:** Gen 2 workbooks are 100% human-built, with AI-written structure and Claude skills around them. In Gen 3, AI builds real model content (formulas, dashboards, charts and tables) to our modelling standard, and a person checks all of it before release. Every Gen 3 workbook then shows how much of it AI built as two numbers: the share of formulas and the share of charts and tables.

Every finance tool now calls itself "AI-powered". Almost none of them tell you how much of the product the AI actually built. Gen 3 answers that question inside the workbook.

For the full history from Gen 1, see [how the workbooks have evolved from Gen 1 to Gen 3](/articles/exl-cloud-gen-3-whats-changed). This article covers the step from Gen 2 to Gen 3: what changes, how we measure the AI share, and what we plan to roll out next.

## Gen 2 is human-built content with AI structure and skills around it

Every formula, chart, table and dashboard in a Gen 2 workbook was built by people. AI wrote the structure around that human-built logic, and none of the logic itself.

| | Gen 2 | Gen 3 |
|---|---|---|
| Who builds the content | People: 100% human-built formulas and outputs | People, plus AI-built formulas, dashboards, charts and tables |
| What AI adds | Structure around the logic: instructions, formula notes, check descriptions and the relevant Claude skills | Model content itself, built to our modelling standard |
| Human check | Built and checked by people | Every AI-built item checked by a person before release |
| How you can tell | Instructions sheet and plain-English checks | Mechanic Sheet, Formula Map and Human vs AI register, with the AI share shown as two numbers |

That order was deliberate. We built the content by hand to a standard we trust, then wrote that standard down as more than 20 [Claude skills](/skills). Once the standard was written down, the next step was to ask whether AI could build to it.

## Why the modelling profession wants human review and disclosure

The modelling profession has drawn one firm line on AI: a high-stakes model needs independent human review. I contributed to *The Human Financial Modeller*, the first report from the Financial Modeling Institute's Global Leaders Council. All 63 modelling professionals on the council, from 26 countries, agreed that none would rely on an AI-generated model for a high-stakes decision without independent human review ([source](https://ceoworld.biz/2026/07/08/the-model-you-cannot-explain-is-a-risk-you-already-own/)).

The other half is disclosure. FMI's Executive Director, Ian Schnoor, says the first thing a CFO should ask is "First, tell me how much AI was used", and then what the people on the team did ([source](https://www.cfodive.com/news/cfos-build-strong-disclosure-ai-processes-fmi/828637/)). Most tools can't answer either question.

This matters because AI rarely makes obvious mistakes. It makes plausible ones, so nothing on the page looks wrong. If you don't know which parts of a model AI built, you don't know where to point your review.

## Gen 3 shows the AI share as two numbers

Every Gen 3 workbook carries two numbers at the top of its Mechanic Sheet:

1. **AI formulas %:** the share of formula cells built with AI
2. **AI objects %:** the share of charts and tables built with AI

We always report them side by side and never blend them into one. A workbook's formulas can be mostly human-built while its dashboards are mostly AI-built, and a single blended figure would hide that.

## "AI-built" means who built it, not who reviewed it

"AI-built" describes construction only: whether AI or a person physically built the formula or the object. A person reviews everything either way, so review is not what we measure.

- **Human review is always on.** It is assumed for every item, so it doesn't change how an item is counted.
- **Review doesn't reclassify.** If a person reviews or edits a formula that AI built, it still counts as AI-built.
- **Design stays human.** People decide what each model needs to do. The AI share measures the build work.

We chose this definition because it can be checked. Authorship can be argued about. Who built a given cell is a fact, and Gen 3 records it.

## What Gen 3 adds to each workbook

The dashboards, Mechanic Sheets and Formula Maps are where AI-built content shows up first, and they let you check that it meets our standard.

| In the workbook | What it gives you |
|---|---|
| Mechanic Sheet (Bob's Mechanic Sheet in the workbook) | A plain-English guide to how the workbook works: how the parts fit together, a glossary of every acronym, each calculation step with the cell to check, and how to trace any number back to the Xero data. A smart non-modeller should be able to follow it |
| AI contribution summary | AI formulas % and AI objects %, at the top of the Mechanic Sheet |
| Human vs AI register | Every sheet, formula, chart and table, marked as built by a person or built with AI |
| Formula Map | Every formula in the workbook, listed by sheet and cell, so nothing is hidden |
| Gen 3 dashboards | New dashboards on 10 of the forecasting models |

Gen 3 also brings a new Start Menu. It pairs every workbook with the Claude skill that suits it best and opens either the Gen 2 or the Gen 3 version. Profit and Loss Insights pairs with [Skill 06 — Monthly Commentary Generator](/skills/monthly-commentary-generator), the Weekly Cash Flow Model with [Skill 16 — Weekly Cash Flow Scenario Overlay Builder](/skills/weekly-cash-flow-scenario-overlay-builder), and the 3-Way model with [Skill 20 — Assumption & Output Reasonableness Check](/skills/assumption-output-reasonableness-check).

## Every AI build goes through six gates

AI doesn't get a free hand in a Gen 3 workbook. A person controls the two gates that matter most: the plan before any work starts, and the sign-off at the end.

1. **Read first.** AI reads the workbook back, read-only, before it touches anything.
2. **Written plan.** AI writes a cell-by-cell plan, and a person approves it before a single cell changes.
3. **Staged build.** The work goes in stages, with a check after each one.
4. **Validate and measure.** The workbook's [validation checks](/skills/anomaly-detection) run, then the AI share is measured.
5. **Independent QA.** A separate QA pass checks the build, and any issues are fixed.
6. **Human sign-off.** A person signs the workbook off before release.

The same modelling rules apply whoever builds. Inputs are blue and sit in one place, with no hardcoded numbers inside formulas. New AI-built logic goes on its own sheets, tagged as AI. Changes to human-built sheets are kept to a minimum and listed separately, so they never blur the count.

## The count runs off the Formula Map

We take a snapshot of every formula before and after each change, so we know exactly which formulas are new. Each formula is tagged AI or human when it is first created, starting from the human-built baseline. Charts and tables are counted the same way and reported as one objects figure.

This can't be done from memory. Our SaaS model alone has more than 100,000 formulas in its Formula Map. The record has to live in the workbook, and in Gen 3 it does. [Skill 14](/skills/change-log-audit-trail) keeps the same kind of record for any change you make afterwards, and [Skill 21](/skills/model-best-practice-benchmark) benchmarks the whole model against the standard.

## The Gen 3 plan

Gen 3 rolls out across the whole library, and each new model ships with its AI share published inside it. Gen 2 stays available: the new Start Menu opens either version, so you can compare them side by side.

**Across the existing library:** the Mechanic Sheet, Formula Map, Human vs AI register and AI contribution summary go into the 21 reporting and modelling workbooks, and the new Gen 3 dashboards go into 10 of the forecasting models.

**New industry models, built with AI and checked by people:** our SaaS model is the base for a new family of industry models. Each adds new AI-built logic on its own sheets and goes through the six gates.

| Model family | Models on the build list |
|---|---|
| Early AI builds done | M&A accretion and dilution, fintech transaction revenue, project and resource utilisation, human capital and resourcing |
| Tax debt | Tax authority debt and payment plan, tax assessment and prior-period adjustment, multi-entity tax debt consolidator |
| Lending and property | Lending book and borrowing base, asset-based lending, property investment portfolio |
| Transactions and valuation | Leveraged buyout (LBO), DCF and sum-of-the-parts |
| Equity | Share-based payment (ESOP) vesting, option and warrant valuation, cap table and equity roll-forward |

**What each plan gets:**

- **Data Pull plan:** Gen 3 versions of the six historical dashboards and reports: Profit & Loss, Trial Balance, Accounts Receivable and Accounts Payable Insights, Performance Reports, and Positions & Returns.
- **Advanced Content plan:** everything in Data Pull, plus the Gen 3 models, the consolidation workbook and the bookkeeping automation workbooks.

## Transparency is the standard, not a feature

"AI-powered" shouldn't be the end of the conversation. If AI built part of a model you're about to rely on, you should know which part, and you should be able to see that a person checked it.

So we publish the numbers, whatever they show, and we'll keep publishing them as AI builds more of each model. We'd like every modelling vendor and finance team to do the same: say how much AI built, say how it was reviewed, and keep that record in the file.

## Frequently asked questions

### What is the difference between EXL Cloud Gen 2 and Gen 3?

Gen 2 workbooks are 100% human-built, with AI-written instructions, formula notes, check descriptions and Claude skills around them. In Gen 3, AI also builds model content (formulas, dashboards, charts and tables) to our modelling standard, a person checks every item, and each workbook shows how much of it AI built.

### How is the AI share calculated?

From the Formula Map. Every formula is tagged AI or human when it is first created, starting from the human-built baseline, and charts and tables are counted the same way. The workbook reports two numbers, AI formulas % and AI objects %, and never blends them.

### If a person reviews an AI-built formula, does it count as human-built?

No. "AI-built" measures who physically built the item. Human review is always on for every item, so it doesn't change the count, even when the reviewer edits the formula.

### Will Gen 2 workbooks still be available?

Yes. The new Start Menu opens either the Gen 2 or the Gen 3 version of each workbook, so you can compare them side by side.

**Go deeper:** <a href="https://www.modelcitizn.com/knowledge-hub/blogs/error-checks-excel/" target="_blank" rel="noopener">Error Checks for Excel</a> and <a href="https://www.modelcitizn.com/knowledge-hub/blogs/3-way-financial-modelling/" target="_blank" rel="noopener">3-Way Financial Model: Fundamentals</a> on the Model Citizn Knowledge Hub.

---

<p><em>Gen 2 workbooks are available now and connect to Xero in 8 clicks. See the <a href="/features">workbook library</a>, browse the <a href="/skills">AI skills</a>, or start a free trial from the <a href="/pricing">pricing page</a>.</em></p>
