---
title: HTTP API
description: Kyoka HTTP route table — check, subjects, events, admin (plans/features/subjects/aliases), JWKS, and plugin webhooks.
---

# HTTP API

All routes live under your mount **base path** (default `/api/kyoka`,
configurable via the `basePath` option). Tables below show paths
relative to that base. The embed handler performs **no authentication**
of its own — in embed mode the contract is same-app trust: don't expose
the mount (and especially the admin routes) to untrusted callers without
your own auth layer in front. JWKS is public by design. Normative
contract: [API_CONTRACT.md](https://github.com/sudoR3D/kyoka/blob/main/API_CONTRACT.md).

## Core routes

| Method & path                         | Body / notes                                                                 | Success                    |
|---------------------------------------|------------------------------------------------------------------------------|----------------------------|
| `POST /v1/check` (also `POST /check`) | `{ subject, feature, used?, lazyCreate? }` — `subject` is any alias value or a `sub_…` id | `200` `CheckResult` (includes signed `token` when keys configured) |
| `POST /v1/subjects` (also `POST /subjects`) | `{ aliases: [{ kind, value }] }`                                       | `200 { subjectId, created }` |
| `POST /v1/events` (also `POST /events`)     | Billing event — see [Billing events](/guides/embed/billing-events/) | `200 { applied, duplicate, subjectId, created }` |
| `GET /v1/jwks` (also `/jwks`, `/.well-known/jwks.json`) | Public JWKS document                                | `200 { keys: […] }`, or `503 jwks_not_configured` |

`POST /v1/check` errors: `404 subject_not_found` (unknown subject
without `lazyCreate`, including unknown `sub_…` ids),
`503 plans_not_configured` (empty plan store), `400` for malformed JSON,
missing `subject`/`feature`, or non-boolean `lazyCreate`. Deny results
are **not** errors — they return `200` with `allowed: false`.

Mounted with defaults, the full check URL is
`POST https://your-app.example/api/kyoka/v1/check`.

## Admin routes

Under `/v1/admin/…` (the `/admin/…` prefix without `v1` also works).
Plan and feature **mutations** require `planStore: "database"`; in
config mode they fail with `400 { "error": "admin_failed", … }` (the
catalog itself stays readable — it is derived from your plans).

| Method & path                                        | Notes                                            | Success |
|------------------------------------------------------|--------------------------------------------------|---------|
| `GET /v1/admin/plans`                                | List plans (database mode)                       | `PlanRecord[]` |
| `GET /v1/admin/plans/:slug`                          | One plan, or `404 not_found`                     | `PlanRecord` |
| `PUT\|POST /v1/admin/plans/:slug`                    | Body `{ features }` — strict catalog checks apply | `PlanRecord` |
| `PUT\|POST /v1/admin/plans`                          | Body `{ slug, features }` (`400 slug_required` without slug) | `PlanRecord` |
| `DELETE /v1/admin/plans/:slug`                       | —                                                | `{ deleted }` |
| `GET /v1/admin/features`                             | Full catalog (rows, or config-derived)           | `FeatureRecord[]` |
| `POST /v1/admin/features/seed`                       | Body: entry array, or `{ entries: […] }` — explicit-partial sync | `FeatureRecord[]` |
| `PUT\|POST /v1/admin/features/:key`                  | Upsert one entry; path `:key` wins over body      | `FeatureRecord` |
| `DELETE /v1/admin/features/:key`                     | Tombstone + connection cleanup                   | `FeatureRecord` |
| `GET /v1/admin/subjects/:subjectOrAlias`             | Subject view, or `404 not_found`                 | `SubjectView` (`subject`, `aliases`, `rules`, `effective`) |
| `PUT\|POST /v1/admin/subjects/:subject/overrides/:feature` | Body `{ enabled?, limit?, expiresAt?, reason? }` — writes a **force** rule | `SubjectRuleRecord` |
| `DELETE /v1/admin/subjects/:subject/overrides/:feature`    | Deletes the force rule only                      | `{ cleared }` |
| `POST /v1/admin/aliases`                             | Body `{ subject, kind, value }` → link alias     | `AliasRecord` |
| `DELETE /v1/admin/aliases`                           | Body `{ kind, value }` → unlink alias            | `{ removed }` |

Route-example bodies:

```bash
# Seed then plan (database mode) — seed-first is mandatory:
curl -s -X POST http://localhost:8787/api/kyoka/v1/admin/features/seed \
  -H 'content-type: application/json' \
  -d '[{"key":"export.csv","kind":"boolean","label":"CSV export"}]'
curl -s -X PUT http://localhost:8787/api/kyoka/v1/admin/plans/free \
  -H 'content-type: application/json' -d '{"features":{"export.csv":true}}'

# Force override + subject view:
curl -s -X PUT http://localhost:8787/api/kyoka/v1/admin/subjects/user_ada/overrides/export.png \
  -H 'content-type: application/json' \
  -d '{"limit":10,"reason":"support comp #1234"}'
curl -s http://localhost:8787/api/kyoka/v1/admin/subjects/user_ada
```

## Plugin routes

Plugins register routes matched *before* the core routes, as
`"<METHOD> <path>"` relative to the base path. The Stripe plugin
registers:

| Method & path              | Notes                                                        | Response |
|----------------------------|--------------------------------------------------------------|----------|
| `POST /webhooks/stripe`    | Raw Stripe body + `Stripe-Signature` header; signature verified by the plugin | `200 { received, type, applied, duplicate, subjectId, created }`, ignored events `{ received: true, ignored: true, type }`; `400 missing_signature` / `400 invalid_signature` |

See the [Stripe guide](/guides/embed/stripe/) for the lifecycle
mapping behind this route.

## Anything else

Unmatched paths return `404 { "error": "not_found", "path": "…" }`.
Error body shapes vary slightly by route family (`{ error }` alone for
some, `{ error, message }` for others) — rely on `error` code + HTTP
status, not on presence of `message`. Full vocabulary:
[Errors and reasons](/reference/errors-and-reasons/).
