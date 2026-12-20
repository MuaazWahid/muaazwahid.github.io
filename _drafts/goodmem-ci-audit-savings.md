---
title: "From $100/day to $6/month: scoping an AI code audit"
description: "Replacing unbounded Claude Code sessions with a scoped GLM 5.3 audit cut GoodMem's CI costs without losing defect detection."
kind: Project
featured: true
project_url: "https://goodmem.ai/blog/open-source-ci-audit-savings/"
---

Our CI audits at GoodMem sometimes cost as much as **$100 a day**. Claude Code ran whenever changes touched selected paths, often in several five-to-ten-minute sessions. [Zaid Abdulrehman and I wrote up](https://goodmem.ai/blog/open-source-ci-audit-savings/) what happened when we changed both the model and the schedule.

## The change

We moved the client audit from Opus 5 to **GLM 5.3 via OpenRouter** and from path-triggered runs to a **monthly schedule with manual runs when needed**. A dedicated OpenRouter key recorded **$6.26 in model charges over 30 days**.

We had already used GLM 5.3 for a red-team exercise, which cost $37.33 over roughly 56 hours and gave us enough confidence to try it here.

## What the audit does

It checks the Python, Java, TypeScript, .NET, Go, and MCP clients against the server's REST/OpenAPI contract and against published versions. A client can have the right method signature and still call the wrong route. For each REST namespace, the workflow gathers the contract, client code, and published baselines; GLM returns findings as JSON; a reporting job combines them into one GitHub issue.

## Limiting what the model can do

This is the part I care about most. OpenCode runs in a temporary directory containing **one namespace** of files. Only `read`, `glob`, and `grep` are allowed — every other tool is denied, so the model cannot run shell commands or edit the code it reviews. The JSON report must state whether each client was checked against both the contract and its published version, and each finding needs an ID, severity, affected clients, evidence, impact, and a proposed fix. A validator rejects malformed reports; failures mark the audit incomplete rather than silent.

## Did it actually catch anything?

We planted a defect in the generated Go system client:

```diff
- GET /v1/system/info
+ GET /v1/system/inf0
```

The method signature still compiled. GLM flagged it in both comparisons:

| Check | Finding |
|---|---|
| REST parity | Critical: Go `Info` used `/v1/system/inf0` instead of `/v1/system/info` |
| Backward compatibility | Critical: differed from published Go baseline `v0.1.2` |

Across one namespace: six clients, two operations, twelve comparisons, one planted defect found. The jobs totaled 8m25s, mostly setup and contract generation; the audit itself was 1m43s.

## What I took away

For a task with a clear boundary, start with an open-weight model and give it exactly the code and references it needs. Narrow context and restricted tools beat raw reasoning on cost *and* consistency. The generator should propose; a validator and a human decide.

> [FILL IN] Which parts of the workflow I wrote versus Zaid's, and whether the monthly cadence changed detection of real regressions.
