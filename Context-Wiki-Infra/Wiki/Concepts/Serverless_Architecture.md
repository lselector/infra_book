---
type: Concept
title: "Serverless Architecture"
description: "Functions that run on demand and cost nothing at rest - with real constraints attached."
wikipedia: "https://en.wikipedia.org/wiki/Serverless_computing"
tags: [deployments, architecture]
timestamp: "2026-07-27T00:00:00Z"
---

# Serverless Architecture

Code runs in response to events. There is no process to
keep alive, and you pay per invocation rather than per
hour.

## Why it matters here

- Genuinely $0 at zero traffic, which suits side projects,
  internal tools and spiky workloads.
- No patching, no capacity planning.
- Pairs naturally with a static frontend: files on
  [[Cloudflare_Pages]], dynamic bits in
  [[Cloudflare_Pages_Functions]] or [[AWS_Lambda]] behind
  [[Amazon_API_Gateway]].

## The constraints that bite

- **Cold starts** add latency to the first request after
  idle.
- **Execution time limits** rule out long jobs.
- **Database connections** do not pool well from
  thousands of short-lived invocations — this is what
  [[PgBouncer]] and serverless-aware drivers exist for.
- **Local development** is less pleasant than running one
  process.

## Cost reality

Cheap when traffic is low or spiky; often *more*
expensive than a $6 VPS under steady load. Model it before
committing.

## Related

[[Cloud_Service_Models]] · [[Managed_PaaS]] ·
[[Connection_Pooling]] · [[Cost_Control]] ·
[[Micro-VMs]] · [[Cold_Starts]] · [[Firecracker]] ·
[[Cloudflare_Workers]] · [[Google_Cloud_Run]] ·
[[Event-Driven_Architecture]] ·
[[Streaming_Responses]]

## Sources

- [[aws-what-is-serverless]] · [[aws-lambda-welcome]] ·
  [[aws-apigateway-welcome]] ·
  [[cloudflare-pages-functions]]
