---
title: "Observability and performance on an AI service"
description: "Langfuse traceability and caching on an AI service at PerfAI."
kind: Project
---

At PerfAI I worked on an AI service where the gains came from the plumbing around the model as much as the model itself. Adding **Langfuse** traceability made the service's behavior inspectable — I could see what happened on a request and where time was going instead of guessing. On top of that, **caching** gave the local LLM output a noticeable performance boost by avoiding repeated work. Those two changes together turned a service that worked into one I could actually reason about and tune.
