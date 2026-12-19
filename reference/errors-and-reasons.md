---
title: Errors and reasons
description: Error codes (subject_not_found, invalid_input, alias_conflict, plans_not_configured) and every check reason value, with the 0.3.0 changelog pointer.
---

# Errors and reasons

Two vocabularies: **errors** (the operation failed — thrown in-process,
HTTP status + `{ "error": "<code>", … }` over HTTP) and **`reason`**
values (a `check` completed and judged — deny is a result, not an error).

## Error codes

Core errors are `KyokaError` subclasses carrying `.code` and `.status`
in-process (`SubjectNotFoundError`, `AliasConflictError`,
`InvalidInputError`, `PlansNotConfiguredError`, exported from
`@kyoka-js/kyoka`).

| Code                 | HTTP | When                                                                 |
|----------------------|------|----------------------------------------------------------------------|
| `subject_not_found`  | 404  | `check` on an unknown subject (without `lazyCreate`), events with unknown `subjectId`, admin subject writes (`setOverride`, `clearOverride`, `aliases.add`) against a missing subject. Exceptions: in-process `subjects.get` returns `null`, and `GET /v1/admin/subjects/:id` returns `404 not_found` (below). |
| `invalid_input`      | 400  | Malformed aliases/events; invalid rule shapes (empty `{}`, bad limits); unknown `plan` slug; references to unknown/deprecated/removed feature keys in writes (plans, events, overrides); `features`+`unsetFeatures` conflicts |
| `alias_conflict`     | 409  | An alias, or a set of aliases spanning subjects, already belongs to another subject (`ensure`, events, `aliases.add`) |
| `plans_not_configured` | 503 | `check` reaches an empty plan store (no plans at all in `database` mode, or empty `plans` in config mode) |
| `plan_store_config`   | 400  | Admin plan/feature mutation attempted in `config` planStore mode (read-only) |
| `jwks_not_configured` | 503 | `GET …/jwks` when no issuer/private key is configured                    |

Route-level handler codes, all `400` unless noted: `invalid_json`
(unparseable body), `subject_and_feature_required`, `invalid_lazy_create`,
`aliases_required`, `entries_required`, `slug_required`,
`subject_kind_value_required`, `kind_value_required`, `not_found`
(404: unknown path or missing admin plan/subject), plus family fallbacks
`check_failed`/`ensure_failed` (500), `event_failed` and `admin_failed`
(400). Config-mode plan/feature mutations reject as `400 plan_store_config`
(typed; the message still names `planStore "database"`). The Stripe
plugin adds `missing_signature` and `invalid_signature` (400).

Typical bodies (presence of `message` varies by route — key off
`error` + status):

```json
{ "error": "subject_not_found" }                                        // 404, POST /v1/check
{ "error": "alias_conflict", "message": "Kyoka: alias belongs to another subject" }  // 409
{ "error": "invalid_input", "message": "Kyoka: unknown plan \"nope\"" }              // 400
{ "error": "plans_not_configured", "message": "Kyoka: …" }              // 503
```

Note the asymmetry the strict catalog creates: **writes** referencing an
unknown feature are `400 invalid_input`, while **`check` on an unknown
feature is a successful deny** (`reason: "unknown_feature"`, below).
Similarly, an event naming an unknown plan is `400`, but a subject
already pointing at a vanished plan slug only denies at judgment time
(`unknown_plan:<slug>`) — and only if judgment reaches the plan step.

## `check` reason values

`CheckResult.reason` (also in the signed token and `subjects.get`
`effective` views, where judgment sources are `force` | `direct` |
`plan` | `none`):

| Reason                  | Allowed | Meaning                                                                 |
|-------------------------|---------|-------------------------------------------------------------------------|
| `force`                 | yes     | Winning force rule enabled (limit may still cap — see `limit_reached`)  |
| `force:disabled`        | no      | Winning force rule is an explicit deny                                  |
| `direct`                | yes     | Winning direct rule enabled                                             |
| `direct:disabled`       | no      | Winning direct rule is an explicit deny                                 |
| `plan:<slug>`           | yes     | Effective plan's rule enabled — `<slug>` is the *effective* plan (subject's own when entitled, else `defaultPlan`) |
| `plan:<slug>:disabled`  | no      | Effective plan stores an explicit `false` for the feature               |
| `limit_reached`         | no      | Winning rule enabled but capped, and `used >= limit` (any layer)        |
| `unknown_feature`       | no      | Judgment reached the plan step and the plan has no rule for the feature |
| `unknown_plan:<slug>`   | no      | Judgment reached the plan step but the effective slug has no plan at all |

Judgment order reminder: `force → direct → effective plan → deny`.
A force/direct rule decides entirely, so `unknown_plan:<slug>` never
appears when an explicit rule above the plan step exists — see
[Rules, status, and caps](/concepts/rules-and-status).

## Changelog pointer

Current published line: `@kyoka-js/kyoka` **0.3.1**,
`@kyoka-js/stripe` **0.3.1**, `@kyoka-js/client` **0.2.0**. The 0.3.x
line (0.3.0 "core reset": seeded catalog + strict writes, direct/force
rules, status-selects-plan, partial atomic billing events; 0.3.1: the
five mismatch fixes, incl. `plan_store_config`) is recorded in
[DECISIONS.md](https://github.com/sudoR3D/kyoka/blob/main/DECISIONS.md)
in the OSS repo, with schema changes in
[SCHEMA.md](https://github.com/sudoR3D/kyoka/blob/main/SCHEMA.md).
