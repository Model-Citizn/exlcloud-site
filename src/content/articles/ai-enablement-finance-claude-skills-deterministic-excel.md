---
title: "AI Enablement for Finance Teams: Claude Skills Plus Deterministic Excel (Power Query, LAMBDA, VBA)"
author: "Lance Rubin"
date: 2026-12-10
excerpt: "AI enablement in finance is not asking AI for the answer every month. It is using AI to build deterministic tools once (Power Query imports, LAMBDA functions, VBA automation, Excel tables with structured references and validation checks) and keeping AI for the drafting and judgement work, with a person reviewing both."
tags: ["AI Enablement", "Claude", "Power Query", "LAMBDA", "VBA"]
heroType: "grid"
kind: "product"
skills: [3, 4, 5, 10, 11, 14, 21]
---
**The short answer:** AI enablement in finance is not asking AI for the answer every month. It is using AI to build deterministic tools once (Power Query imports, LAMBDA functions, VBA automation, Excel tables with structured references and validation checks) and keeping AI for the drafting and judgement work, with a person reviewing both.

I've watched finance teams ask an AI tool for the same number every month. The receivables ageing. The super calculation. The month-end accruals. Some months the answer was right. Some months it was close. Nobody could prove which months were which.

That isn't AI enablement. It's using a probabilistic tool for a deterministic job. The better pattern is to use AI to **build** the tool once, test it, lock it in Excel, and let the tool run every month. AI then goes back to the work it is good at: drafting, explaining and spotting what looks wrong.

I've seen that split work in a recent AI enablement engagement with a construction business. The Performance Pack and the Financial Control Master Toolkit run the monthly numbers, and Claude drafts the project commentary for the team to review and sign off.

Accounting and advisory firms face the same choice at scale. Across a client base, a tested query or macro is reused hundreds of times, so the case for building it once, properly, is even stronger.

The same pattern runs through [multi-entity reporting and FP&A](/articles/multi-entity-reporting-fpa-xero-performance-pack), [modelling](/articles/three-way-driver-based-financial-model-xero) and [financial control automation](/articles/financial-control-automation-xero-excel).

## AI enablement follows HACK

AI enablement is changing how the finance team works so AI adds value safely, not adding an AI tool to the old process. It follows the HACK sequence: Hygiene, Automation, Capability, Knowledge. In that order, because you cannot automate a mess, and you cannot check outputs you don't have the skills to understand.

| HACK stage | What it means | The tools that deliver it |
|---|---|---|
| Hygiene | Clean, structured, standardised data | Excel tables, structured references, Power Query, [Skill 03](/skills/clean-validate-data) |
| Automation | Automate the repetitive, once the data is clean | LAMBDA and LET, dynamic arrays, VBA pull and push, [Skill 05](/skills/period-table-builder) |
| Capability | The depth to operate the tools and verify the outputs | Validation checks, Mechanic Sheets, Formula Maps, [Skill 10](/skills/anomaly-detection), [Skill 21](/skills/model-best-practice-benchmark) |
| Knowledge | Context, storytelling and judgement | The finance team, using Claude skills to draft and test their thinking |

Claude helps at every stage. It writes the Power Query, the LAMBDA and the VBA. It drafts the commentary. It does not replace the checks, and it does not replace the person who signs off.

## Ask for the tool, not the answer

Use deterministic code for anything you repeat with the same rules; use AI to build that code and to do the language and judgement work. A spreadsheet gives the same answer every time. AI does not, and that is not a bug, it is a design feature you must understand before you trust it with finance work.

| Job | Run it with (deterministic) | Where Claude helps |
|---|---|---|
| Import and reshape data from outside Xero | Power Query | Writes and explains the M steps; Skill 03 cleans the result |
| A calculation used across many periods | LAMBDA, LET, dynamic arrays | Drafts the function and the test cases |
| Formulas that survive every data refresh | Excel tables and structured references | Skill 04 maps accounts; Skill 05 builds the period table |
| Buttons that pull, push or relabel data | VBA | Writes and reviews the module; a person presses the button |
| Proving it all ties | Validation checks | Skill 10 adds checks; Skill 21 benchmarks the model |
| Explaining the numbers | (none: this is judgement) | Skills 06, 07, 12 and 19 draft; a person reviews and signs off |

The rule of thumb is to ask Claude for the **tool**, not the **answer**. "Write me a LAMBDA that buckets invoices by days overdue" produces something you can test once and trust every month. "What's my ageing this month?" produces a number you have to check again every month.

## Power Query, LAMBDA, VBA and structured references

Each one handles a different layer: Power Query brings data in, LAMBDA and structured references calculate it, and VBA moves it between Excel and Xero. The EXL Cloud workbooks show the pattern.

**Structured references.** EXL Cloud workbooks land Xero data in named Excel tables (tPL for the P&L, tBS for the balance sheet, tInvoices for invoices) and reads them by column name. The Performance Pack's actuals engine is one formula pattern like this, copied across every month and account type:

```text
=SUMIFS(tPL[Group Values], tPL[Organisation Name], $B18, tPL[Type], $C18,
        tPL[Tracking Category 1], $E18, tPL[Tracking Category 2], $F18, tPL[Period], H$13)
```

When next month's pull adds rows, the table grows and the formula still reads the whole column. Nothing to extend, nothing to break.

**LAMBDA and LET.** The Gen 3 Human Capital Model uses LET to make a salary rule readable, and LAMBDA to total each month of a spilled staff forecast:

```text
=LET(s, [@[Base Annual Salary]] + [@[Salary Adjustment]] + $C$11, s * (s > 0))

=BYCOL(H19#, LAMBDA(x, SUM(x)))
```

The first names the adjusted salary once, then floors it at zero. The second sums every column of the staff array in one formula, however many people or months the forecast holds. The same model picks the statutory superannuation rate for each period from a rate table, so a change in the legislated rate is one row in a table, not a hunt through formulas. The same pattern works for any rate that changes by period, from UK pension auto-enrolment and KiwiSaver to US 401(k) and South African retirement-fund contributions.

**VBA.** The Xero connection runs through macro buttons: Get Organisations, Pull Data, and, in the Financial Control Master Toolkit, Push Journals. In the 3-Way model, macros also refresh the chart of accounts and apply the account mapping. Every formula still works without them. The macros move data; the formulas calculate it.

**Power Query.** EXL Cloud workbooks pull from Xero directly, so they don't need it. Power Query earns its place for everything else: bank exports, payroll CSVs, CRM pipelines and the other systems your Xero file doesn't hold. The 3-Way model accepts data from another source as long as it lands in the same table structure, and Power Query is the repeatable way to get it into that shape. A simple bank-export query looks like this:

```powerquery
let
    Source   = Csv.Document(File.Contents("C:\Exports\bank.csv"), [Delimiter = ",", Encoding = 65001]),
    Promoted = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    Typed    = Table.TransformColumnTypes(Promoted, {{"Date", type date}, {"Amount", type number}}),
    Cleaned  = Table.SelectRows(Typed, each [Amount] <> null)
in
    Cleaned
```

Each step is recorded, named and replayed on refresh. That is Hygiene you only have to build once.

## Six steps from prompt to production

Ask for the tool, test it against known numbers, add a check, document it, then run it without AI.

1. **Describe the job.** Plain English, plus a small sample of the real data and the answer you expect for that sample.
2. **Ask for the artefact.** The Power Query, LAMBDA, LET formula, VBA module or table design, with a short explanation of each step.
3. **Test it.** Compare the result to a control total you already trust: the Xero trial balance, last month's report, a hand calculation.
4. **Add a check.** A validation check that fails if the result stops tying. [Skill 10](/skills/anomaly-detection) adds PASS/FAIL checks in the EXL Cloud pattern.
5. **Document it.** A formula note, a Mechanic Sheet entry or [Skill 11](/skills/model-documentation-generator), plus a change log entry with [Skill 14](/skills/change-log-audit-trail).
6. **Run it every month without AI.** Go back to Claude only when the job changes.

Macros that touch Xero deserve one more guard: refuse to run when the checks are failing. A simplified version of the pattern looks like this:

```vb
Sub PullData()
    If Range("pErrPullStop").Value > 0 Then
        MsgBox "Fix the validation errors before pulling.", vbExclamation
        Exit Sub
    End If
    ' ...call the Xero pull here, then record when it ran
    Range("pTimeStamp").Value = Now
End Sub
```

That is the same idea as the "errors preventing pull" checks in the Gen 3 workbooks: a wrong setting stops the macro before it can overwrite good data.

## Where AI stops: the money

No AI on money-moving steps: posting journals, payments, payroll, raising invoices, and changing bank or tax submissions. AI is not a calculator. Human-in-the-loop is not optional; it is the control framework.

In practice that means Claude can help prepare an accrual schedule, explain a variance or draft the journal narration. The journal itself is posted by a tested macro or in Xero, after a person has reviewed it and the validation checks pass. The Financial Control Master Toolkit writes the Xero journal ID back next to each posted journal, so the evidence sits beside the calculation.

Systems thinking asks the same three questions of every AI step. Where does AI sit in the process? What breaks upstream or downstream when it is wrong? Who reviews, and who is accountable? If you can't answer all three, the step isn't ready.

## The standards that make it trustworthy

AI-built workbooks need the same standards as any model, applied without exception. They matter more with AI, because a reviewer has to understand code they didn't write.

- **Zero hardcoding.** Blue inputs, black formulas; no business number typed into a calculation. See [Zero Hardcoding: The EXL Cloud Standard](/articles/zero-hardcoding-driver-based-3-way-model-standards).
- **Tables, not ranges.** Data lives in named Excel tables, read by structured references.
- **Named settings.** One Master Control sheet; settings named with a consistent prefix (p for a parameter, t for a table, a for a list) so every sheet reads the same value.
- **Readable logic.** LET to name intermediate steps; LAMBDA for logic used in many places.
- **Macros optional.** Formulas should calculate without macros; VBA moves data and presses buttons, it doesn't hide the maths.
- **Checks and documentation.** A validation sheet, a Mechanic Sheet that explains each engine, and a change log that records what changed and who, or what, changed it.

[Skill 02](/skills/best-practice-financial-modelling) applies these standards to an existing workbook, and [Skill 21](/skills/model-best-practice-benchmark) scores a whole model against them.

## Frequently asked questions

### What is AI enablement in finance?

AI enablement in finance means changing how a finance team works so AI adds value safely: clean data first, then automation, then the skills to check outputs, then human judgement. In practice it combines AI assistants such as Claude for drafting and analysis with deterministic Excel tools, like Power Query, LAMBDA functions, VBA and validation checks, that produce the same answer every time.

### What is the difference between probabilistic and deterministic in finance?

Deterministic tools such as spreadsheets, formulas and code give the same output for the same input, every time, so they are auditable and traceable. Probabilistic tools such as AI language models can give different answers to the same prompt, because phrasing, context and model version all shift the output. Finance needs both, with validation checks and human review controlling the probabilistic part.

### Should I use AI or a formula for a monthly finance calculation?

Use a formula, query or macro for any calculation you repeat with the same rules each month, and use AI to help you build it. Once tested, deterministic logic gives the same answer every run and leaves an audit trail. Keep AI for work that needs language or judgement, such as drafting commentary or explaining variances, and have a person review it.

### Can Claude write Power Query, LAMBDA and VBA code for Excel?

Yes. Claude can draft Power Query M code, LAMBDA and LET formulas, and VBA modules from a plain-English description and a sample of your data, and can explain existing code line by line. Treat the output as a first draft: test it against known totals, add a validation check, and document it before it becomes part of a monthly process.

**Go deeper:** <a href="https://www.modelcitizn.com/knowledge-hub/blogs/error-checks-excel/" target="_blank" rel="noopener">Error Checks for Excel</a> and <a href="https://www.modelcitizn.com/knowledge-hub/blogs/driver-based-planning/" target="_blank" rel="noopener">Driver Based Planning and Forecasting</a> on the Model Citizn Knowledge Hub.

---

<p><em>EXL Cloud's 20+ AI skills and the Gen 3 workbooks due in Q1 2027 are built on this split: Claude for the drafting and the building, deterministic Excel for the running. Browse the <a href="/skills">skills library</a> or the <a href="/features">workbook library</a>, or start a free trial from the <a href="/pricing">pricing page</a>. For whole-team AI enablement, the AI-Powered Accountant program on <a href="https://maven.com/modelcitizn" target="_blank" rel="noopener">Maven</a> teaches the HACK sequence end to end.</em></p>
