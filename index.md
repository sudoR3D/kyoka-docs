---
title: Kyoka Docs
description: Documentation for the Kyoka entitlements library and Kyoka Cloud.
---

# Kyoka Docs

Kyoka answers one question for your app: **can this subject use this
feature right now?** — with plain JSON and a signed JWT, after money
events from Stripe or your own billing system. Kyoka is never the
merchant of record, and it never stores usage counters: your app owns
money and usage; Kyoka owns the entitlement decision.

## Start here

- [Concepts](/concepts/) — subjects, aliases, plans, the feature catalog,
  rules, and billing status, in one mental model.
- [Embed library guides](/guides/embed/) — install `@kyoka-js/kyoka` in
  your app: quickstart, billing events, Stripe, catalog seeding, admin API.
- [Reference](/reference/) — HTTP routes, in-process API, error codes, and
  check reasons.

## Two ways to run Kyoka

| | Embed (OSS) | Kyoka Cloud (hosted) |
|---|---|---|
| Ship form | npm library in your app + your DB | Shared `baseURL` + console |
| Plans | `config` object or DB tables | DB tables, managed in console/API |
| Value | Permission brain in-process | Control plane, webhook ingress, team UI |
