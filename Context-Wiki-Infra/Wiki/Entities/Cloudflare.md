---
type: Vendor
title: "Cloudflare"
description: "Registrar, DNS, CDN and static hosting in one account - the cheap front door for almost any small site."
wikipedia: "https://en.wikipedia.org/wiki/Cloudflare"
tags: [deployments, vendor]
timestamp: "2026-07-27T00:00:00Z"
---

# Cloudflare

A single account that can register the domain, host the
DNS, serve the site from a global edge network, and issue
the TLS certificate — at no cost for a small project.

## What you get for free

- [[Cloudflare_Registrar]] — domains at wholesale, no
  markup.
- [[Cloudflare_DNS]] — authoritative DNS with a fast API.
- [[Cloudflare_Pages]] — static hosting with CI and
  preview deployments.
- CDN, TLS, HTTP/3 and DDoS absorption by default.
- [[Cloudflare_R2]] for object storage with no egress fee.
- [[Cloudflare_Turnstile]] — an invisible CAPTCHA
  replacement that works on any site, Cloudflare-hosted
  or not.
- [[Cloudflare_AI_Gateway]] — logging, caching and rate
  limiting in front of the model providers.

## Why it is the default here

The alternative is four vendors, four bills and four
support relationships. Consolidating them removes most of
the setup for rungs 1-4 of [[The_Ladder]] and makes the
whole thing free.

## Watch out for

- Concentration risk: one account outage or lockout
  affects your domain, DNS and hosting at once. Enable
  [[Multi-Factor_Authentication]] and keep the registrar
  recovery email elsewhere.
- Proxied ("orange cloud") records hide your origin IP,
  which is usually what you want — but breaks non-HTTP
  protocols on that hostname.

## Related

[[Cloudflare_Pages]] · [[Cloudflare_DNS]] ·
[[Cloudflare_Registrar]] · [[Cloudflare_R2]] ·
[[Content_Delivery_Network]] · [[Cloudflare_Workers]] ·
[[Cloudflare_Pages_Functions]] ·
[[Cloudflare_Turnstile]] · [[Cloudflare_AI_Gateway]]

## Sources

- [[cloudflare-pages-overview]] ·
  [[cloudflare-registrar-overview]] ·
  [[cloudflare-trust-hub-compliance]]
