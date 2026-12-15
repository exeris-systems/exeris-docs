---
title: "[What was measured: the finding, or the subject]"
type: benchmark-report
visibility: public
owning-repo: exeris-<repo>
status: draft
last-verified: YYYY-MM-DD
date: YYYY-MM-DD
summary: "[The headline finding, the conditions it holds under, and the limit a reader must know before quoting it.]"
authors:
  - "[Name]"
track: "[Track or tier]"
claim_scope: "[exploratory | descriptive_only | comparison_eligible]"
reproducibility_status: "[partial | complete]"
comparison_axis: "[What is compared with what]"
claims: []
---

# [Title]

*[One or two sentences: what was run, on what, and what the report gives.]*

**Track:** [track or tier] · **[Scenario or series]:** [name] · **Runs:** [first date] to [last date] ·
**Figures computed at:** `[commit]` · **Date:** [YYYY-MM-DD]

> **What this is.** [The question the report answers.]
>
> **What this is not.** [The neighbouring questions a reader could take it to answer.]
>
> **Claim scope: `[value]`.** [Why this value. Name the runs or campaigns that carry it.]
>
> **Reproducibility: `[value]`.** [Where the records are, and what is missing if it is partial.]
>
> **Interests.** [Anything that ties the author, the tools or the instruments to a subject of the
> report, or "None".]

<!--
Claim scope of a report is the status of the evidence under its comparative claims:
https://github.com/exeris-systems/exeris-benchmarks/blob/main/docs/status-and-claim-eligibility.md
  exploratory          comparisons are made, and no strict gate backs them
  descriptive_only     results are described, and nothing is compared
  comparison_eligible  every comparative claim rests on runs that passed the strict gates
A section on weaker evidence than the stamp says so where it stands.

Reproducibility of a report:
  complete             every headline figure was derived a second time from the records, without
                       reading the report
  partial              anything less; the statement above names what is missing

Claims lists the IDs of the registered claims the report supports, such as [L1, L3], from
https://github.com/exeris-systems/exeris-benchmarks/blob/main/docs/CLAIMS.md
It stays empty when the report supports none.

Add the keys the subject needs, such as benchmark_family, scenario, hardware_profile or series.
Remove every comment and every bracketed instruction before publishing.
-->

## TL;DR

- **[Finding.]** [The figure, its spread, the number of runs and the condition it holds under.]
- **[Finding.]** [...]
- **[The limit that changes how the findings are read.]**

## 1. Setup

### Task and measures

[What each run does. Define every measure before it is used, with its unit and its denominator.]

### Instruments

[Hardware and software versions, or models, scripts and prompts: whatever the figures depend on, each
with its frozen version and calibration. Say who made each instrument.]

### Subjects and runs

[What was compared, how many runs each, how runs were ordered and selected, and what a failed run
counts as.]

### Deviations in the record

[Where the runs differ from the procedure, and which figures that touches. "None" if so.]

## 2. [First result]

[One numbered section per question. Each has a table with the number of runs, then what the table
shows. Keep what was observed apart from what may explain it.]

## 3. [Next result]

[...]

## 4. Limitations

- **[Limitation.]** [What it stops the reader from concluding.]

## 5. Conclusions

**What the data supports**, for [the conditions of these runs]:

1. [A claim no stronger than its section.]

**What the data does not support:**

- **[A claim a reader might make.]** [Why these runs do not carry it.]

## Appendix A: run index

| Run | Configuration | Outcome | Record |
| :-- | :-- | :-- | :-- |
| [id] | [...] | [completed, failed or excluded, with the reason] | [path] |

## Appendix B: reproducing the figures

```bash
[the commands that compute the tables from the records]
```

## Revision history

<!--
One row per change after publication. A withdrawn claim stays listed here with what replaced it.
A change to any section also needs a check of the summary, the TL;DR, the conclusions and the dates:
each restates the sections and can go stale on its own.
-->

| Date | Change |
| :-- | :-- |
| YYYY-MM-DD | First publication |
