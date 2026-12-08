---
type: Concept
title: "Security Testing"
description: "Finding your own vulnerabilities first - the scan, the audit and the manual pass before launch."
wikipedia: "https://en.wikipedia.org/wiki/Security_testing"
tags: [ops-and-security, security]
timestamp: "2026-07-27T00:00:00Z"
---

# Security Testing

Deliberately looking for weaknesses in your own system,
on a schedule, with tools.

## A pre-launch pass, in order

1. **TLS and headers.** Check the certificate chain and
   the [[Security_Headers]] set. Minutes.
2. **[[Dependency_Auditing]].** `npm audit`, `pip-audit`,
   or [[Dependabot]] in CI.
3. **Dynamic scan.** An [[OWASP_ZAP]] baseline scan
   against a staging URL — it crawls and reports passively
   in a few minutes and runs happily in
   [[Continuous_Integration_and_Delivery]].
4. **Server audit.** [[Lynis]] on the box, to catch what
   [[Linux_Server_Hardening]] missed.
5. **Container and IaC scan.** [[Trivy]], if you use them.
6. **Manual access-control review.** Log in as user A and
   try to reach user B's records. No tool finds this.
7. **AI features, if you have any.** Walk the
   [[OWASP_Top_10_for_LLM_Applications]], and try the
   obvious [[Prompt_Injection]] cases against your own
   assistant.
8. **Fix, then re-test.** The re-test is the step people
   skip.

## The authorisation point

Only test systems you own or are contracted to test.
Cloud providers publish policies on this — see the AWS
penetration testing policy — and scanning infrastructure
you do not own is both a contract breach and, in many
jurisdictions, an offence.

## Related

[[OWASP_Top_10]] · [[Dependency_Auditing]] ·
[[Penetration_Testing]] · [[OWASP_ZAP]] ·
[[Security_Headers]] · [[Fuzz_Testing]] ·
[[Red_Team_and_Blue_Team]] · [[Automated_Testing]] ·
[[MITRE_ATT_and_CK]] ·
[[Continuous_Integration_and_Delivery]] ·
[[OWASP_Top_10_for_LLM_Applications]] · [[Prompt_Injection]]

## Sources

- [[owasp-wstg]] · [[owasp-wstg-stable]] ·
  [[zap-getting-started]] · [[zap-docker-baseline-scan]] ·
  [[lynis-readme]] · [[aws-penetration-testing-policy]]
