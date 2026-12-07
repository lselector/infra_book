---
type: Service
title: "Azure Key Vault"
description: "Microsoft's combined store for keys, secrets and certificates."
wikipedia: "https://en.wikipedia.org/wiki/Microsoft_Azure"
tags: [ops-and-security, security]
timestamp: "2026-07-27T00:00:00Z"
---

# Azure Key Vault

One service covering three things: cryptographic keys
(like a KMS), secrets (like a secret store), and TLS
certificates with managed renewal.

## Why it is here

Completeness — if your stack is on Azure, this is the
equivalent of [[AWS_KMS]] plus
[[AWS_Secrets_Manager]]. The certificate management is a
genuine convenience the others do not bundle.

## Notes

- Standard and Premium tiers; Premium provides
  HSM-backed keys — see [[Hardware_Security_Module]].
- Access via Azure RBAC or vault access policies; RBAC is
  the current recommendation.
- Soft delete and purge protection guard against
  accidental and malicious deletion — enable both.

## Related

[[Secrets_Management]] · [[AWS_KMS]] ·
[[Google_Cloud_KMS]] · [[Hardware_Security_Module]]

## Sources

- [[azure-key-vault-overview]]
