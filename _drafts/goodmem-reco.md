---
title: "Reco: keeping docs and SDKs in step with the API"
description: "A dependency graph and committed pins tell us when generated artifacts drift — and let us repair them."
kind: Project
featured: true
project_url: "https://goodmem.ai/blog/keeping-docs-and-sdks-in-step-with-the-api/"
---

GoodMem has many parts that have to agree: APIs, CLI, console, SDKs, examples, and docs. Some are generated from others and committed alongside the source. I worked with Zaid Abdulrehman on **Reco**, a tool that can say which of those files are out of date and rebuild the ones it can. [We wrote it up on the GoodMem blog](https://goodmem.ai/blog/keeping-docs-and-sdks-in-step-with-the-api/).

## The bug that motivated it

On September 9 we changed the CLI's global `--server` help text from "server address" to "server URL" while fixing an HTTPS/443 connection issue. The code merged without a rebuild of the CLI reference. We found the mismatch on September 25 — sixteen days later — while adding that reference to Reco. Rebuilding changed **136 pages**, and on **117** of them the only edit was that one line of help text.

The general case is worse: an engineer adds a field to the API, the server tests pass, and the reference and SDKs still describe a request without that field. Nothing in the server test suite notices.

## The design

We modeled the problem as a dependency graph of sources of truth (API definition, CLI commands, model registry) and downstream components. Each component declares its sources, the files it owns, and how to rebuild them. Reco keeps a **pin** with each artifact recording the contents of its sources and outputs when it was last accepted; pins are committed alongside the files.

That split gives us two separate operations:

- `reco check` — identify drift **without rebuilding** anything
- `reco repair` — rebuild affected components, then **re-check** the result rather than trusting the repair

Some components need a person (`repair: none`); others could use an LLM to draft an update (`generator: llm`). Either way the work stays visible until it is actually reviewed and stamped. The same graph runs locally and in CI, so a pull request gets one comment naming what is still out of date.

## Why not more workflows, or Gradle/Bazel?

We already had GitHub workflows for several generated artifacts, and replacing them with more workflows would scatter the relationships across YAML files. Gradle and Bazel can coordinate dependent work, but our first need was a *fast answer* about committed files — without running the generators and rewriting the files we were checking. The check/repair/review loop would have been most of Reco anyway.

## The result

- **22 components** declared
- Local check of all 22: about **7 seconds**; median `reco check` step in CI: **4 seconds**
- Between Oct 15 and Nov 10: stale artifacts on **13 pull requests across 24 gate runs**, with one automated repair PR
- Replaced `clients-regeneration.yml`, a **995-line** workflow

## What I took away

Check and repair have to be different operations. A pin makes "does this artifact match its source?" a cheap question, and treating unrepaired work as *visible* rather than *done* is what makes the graph trustworthy.

> [FILL IN] Which parts of Reco I personally wrote (graph model, pins, CLI, CI integration) versus Zaid's.
