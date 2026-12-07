---
type: Concept
title: "Cost Control"
description: "Keeping the bill boring - budgets, alerts, and knowing which line items actually grow."
tags: [ops-and-security, scaling]
timestamp: "2026-07-27T00:00:00Z"
---

# Cost Control

Small infrastructure should cost a predictable, small
amount. Surprises come from a handful of specific places.

## Set these up on day one

- A **budget with an alert** — AWS Budgets, Google Cloud
  budget alerts. Set it well below the number that would
  hurt.
- **Billing alerts to an address you read.**
- A **spend ceiling** where the provider offers one.

## Where bills actually surprise people

| Line | Why |
|---|---|
| Egress bandwidth | charged per GB out; media-heavy sites are hit hardest |
| NAT gateways | hourly plus per-GB, easy to forget |
| Managed database | often the largest single line on a small stack |
| Logs and metrics retention | ingestion charges accumulate silently |
| Idle load balancers and volumes | billed whether used or not |
| Model API tokens | per token, so it scales with use rather than seats |

## The structural answers

- [[Cloudflare_R2]] instead of S3 for anything served to
  users — no egress fee.
- A [[Content_Delivery_Network]] in front of everything,
  so origin bandwidth stays low.
- [[SQLite]] or self-hosted [[PostgreSQL]] until managed
  is genuinely required.
- Delete unused resources; a monthly sweep pays for
  itself.
- A per-tenant cap on any AI feature, metered before it
  is billed — the one line item that grows with how much
  your users like the product
  ([[Usage_Quotas_and_Metering]]).
- A rented VPS instead of a hyperscaler footprint, where
  the load balancer, NAT gateway and managed database in
  the table above simply have no line item — see
  [[VPS_Instead_of_Hyperscaler]].

## Related

[[Cloud_Service_Models]] · [[Managed_PaaS]] ·
[[Object_Storage]] · [[The_Ladder]] · [[Anti-Patterns]] ·
[[VPS_Instead_of_Hyperscaler]] · [[Self-Hosted_PaaS]] ·
[[Usage_Quotas_and_Metering]] · [[Rate_Limiting]]

## Sources

- [[aws-budgets-managing-costs]] · [[gcp-billing-budgets]]
  · [[cloudflare-pages-limits]] · [[aws-ses-pricing]]
