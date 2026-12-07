---
type: Concept
title: "Key Rotation"
description: "Replacing key material on a schedule, and why it does not mean re-encrypting everything."
wikipedia: "https://en.wikipedia.org/wiki/Key_management"
tags: [ops-and-security, security]
timestamp: "2026-07-27T00:00:00Z"
---

# Key Rotation

Periodically retiring key material and issuing new, so
that a compromised key has a bounded blast radius.

## How managed KMS rotation actually works

[[AWS_KMS]] and [[Google_Cloud_KMS]] rotate the *backing
key* while the key identifier stays the same. New
encryptions use the new material; old ciphertexts remain
decryptable with the retained old material. Nothing needs
re-encrypting, and your application does not change.

With [[Envelope_Encryption]], rotating the master key is
therefore near-free — only data keys reference it.

## What still requires work

- **Application secrets** — an API key or database
  password must be replaced on both sides, which needs a
  window where both old and new are valid.
- **Signing keys** for [[JSON_Web_Token]] — publish the
  new public key before signing with the new private key.

## Why it matters here

Annual rotation is a common control expectation under
[[SOC_2]], and for managed KMS keys it is one checkbox.
Turn it on; it costs nothing.

## Related

[[Envelope_Encryption]] · [[AWS_KMS]] ·
[[Google_Cloud_KMS]] · [[Secrets_Management]] · [[SOC_2]]

## Sources

- [[aws-kms-rotate-keys]] · [[gcp-kms-key-rotation]] ·
  [[owasp-key-management-cheatsheet]]
