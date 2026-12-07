---
type: Concept
title: "The Ladder"
description: "Fourteen example stacks in increasing complexity, each adding exactly one capability to the one below."
tags: [architectures, orientation]
timestamp: "2026-07-27T00:00:00Z"
---

# The Ladder

The organising idea of this wiki: infrastructure choices
form a ladder, and you should climb it one rung at a time
in response to a real signal — never in anticipation.

The full worked index, with costs and per-rung sources,
is [[Stacks]].

## The rungs

1. Static site — [[Cloudflare_Pages]]
2. + build script — [[File-Based_CMS]]
3. + [[Forms_Without_a_Backend]] — [[Web3Forms]]
4. + [[Landing_Page_Email_Capture]] — [[AWeber]]
5. + a server — [[One-Box_Deployment]], [[Caddy]],
   [[FastAPI]] (on a rented VPS, not AWS —
   [[VPS_Instead_of_Hyperscaler]])
6. + a database — [[SQLite]] or [[PostgreSQL]]
7. + [[Transactional_Email]] — [[Amazon_SES]]
8. + [[Authentication]] — [[Firebase_Authentication]]
9. + payments and hygiene — [[Stripe]],
   [[Secrets_Management]], [[Continuous_Integration_and_Delivery]]
10. + [[SOC_2]], [[Read_Replicas]],
    [[Infrastructure_as_Code]]

Then four specialist rungs, taken singly rather than in
order, when a specific problem names one:

11. + [[Container_Orchestration]] — several services,
    scheduled across machines ([[Docker]],
    [[AWS_Fargate]], [[Kubernetes]])
12. + realtime and [[Sticky_Sessions]] — WebSockets,
    affinity, [[Redis]] for shared state
13. + [[Event-Driven_Architecture]] — distributed
    serverless, queues, [[AWS_Lambda]], dead-letter
    queues
14. + [[Distributed_Data_Processing]] — a Parquet lake
    on [[Object_Storage]], [[Apache_Spark]] or
    [[Databricks]]

## The two observations worth carrying

- **Rungs 1 to 4 have no server at all.** Content,
  catalog, lead capture and email nurture are all
  achievable with nothing to patch and nothing to page you.
- **The expensive jump is 4 to 5**, where you take on a
  machine. Everything above rung 5 is incremental by
  comparison. Check hard whether a rung-3 or rung-4 answer
  really is impossible before climbing.
- **Rungs 11 to 14 are not a sequence.** Most products
  that reach them need exactly one — the one their
  problem names — and almost none need all four.

## Related

[[Stacks]] · [[Cloud_Service_Models]] ·
[[One-Box_Deployment]] · [[Cost_Control]] ·
[[Container_Orchestration]] · [[Sticky_Sessions]] ·
[[Event-Driven_Architecture]] ·
[[Distributed_Data_Processing]] · [[Failure_Modes]] ·
[[Micro-VMs]] · [[Deployment_Strategies]] ·
[[VPS_Instead_of_Hyperscaler]] · [[Self-Hosted_PaaS]]
