---
title: Reference
description: API summary, error codes, and changelog pointers for Kyoka and Kyoka Cloud.
---

# Reference

Compact API surface for the Kyoka OSS core. Normative detail lives in
the contracts in [`sudoR3D/kyoka`](https://github.com/sudoR3D/kyoka):
[API_CONTRACT.md](https://github.com/sudoR3D/kyoka/blob/main/API_CONTRACT.md)
(HTTP + in-process), [DOMAIN.md](https://github.com/sudoR3D/kyoka/blob/main/DOMAIN.md),
[STATE_MACHINE.md](https://github.com/sudoR3D/kyoka/blob/main/STATE_MACHINE.md),
[SCHEMA.md](https://github.com/sudoR3D/kyoka/blob/main/SCHEMA.md). If a
page here and a contract disagree, the contract wins.

## Pages

- [HTTP API](/reference/http-api) — route table for `check`, `subjects`,
  `events`, `admin`, `features`, JWKS, and plugin webhooks under your
  mount base path.
- [In-process API](/reference/in-process-api) — `kyoka()` options, the
  `api.*` surface, token helpers, and the `@kyoka-js/client`
  HTTP client.
- [Errors and reasons](/reference/errors-and-reasons) — error codes
  (`subject_not_found`, `invalid_input`, `alias_conflict`,
  `plans_not_configured`, …) and every `check` `reason` value.

## Published packages

| Package             | Version | Purpose                                             |
|---------------------|---------|-----------------------------------------------------|
| `@kyoka-js/kyoka`   | 0.3.1   | Core entitlements library (`can()` → JSON + signed ES256 JWT) |
| `@kyoka-js/stripe`  | 0.3.1   | Stripe webhook plugin (`POST /webhooks/stripe`)    |
| `@kyoka-js/client`  | 0.2.0   | Typed HTTP client + token verification              |

All three require Node 22+ (Bun works too) and are MIT-licensed. The
core also publishes subpath adapters: `@kyoka-js/kyoka/adapters/pg` and
`@kyoka-js/kyoka/adapters/memory`.

## Changelog pointer — 0.3.1 fixes

Version **0.3.1** (core + Stripe plugin) fixes five mismatches:

- `check`'s `plan` field (and JWT claim) reports the **effective** plan
  used for judgment, not the raw stored slug.
- Duplicate billing-event replays still report the subject: an explicit
  `subjectId` is echoed, otherwise it is resolved from the aliases.
- Config-mode admin mutations return a typed `400 plan_store_config`
  instead of generic `admin_failed`.
- `checkout.session.completed` is linking-only (sends no `status`), so an
  out-of-order delivery can never downgrade an active subscriber.
- Unknown Stripe subscription states fail closed to `free` instead of
  `active`.

## Changelog pointer — 0.3.0 "core reset"

Version **0.3.0** (core + Stripe plugin; client at 0.2.0) is the core
reset described in the OSS repo's
[DECISIONS.md](https://github.com/sudoR3D/kyoka/blob/main/DECISIONS.md)
("Core reset (2026-12)"):

- All rules normalize at write time to `{ enabled, limit }`; judgment is
  computed (`force → direct → effective plan → deny`), highest present
  rule wins entirely.
- Billing status selects the effective plan — no hard status gate.
- Billing events are partial and atomic with their idempotency record;
  `features` writes direct rules, `unsetFeatures` deletes them.
- Seeded feature catalog (`kyoka_feature`) with strict writes;
  `check` on unknown features still denies gracefully.
- `kyoka_subject_rule` (source-tagged `direct`/`force`) replaces the
  former override table; migration `002_subject_rules` backfills the
  catalog and normalizes stored rules.

See [Errors and reasons](/reference/errors-and-reasons) for the 0.3.0 error
and reason vocabularies.
