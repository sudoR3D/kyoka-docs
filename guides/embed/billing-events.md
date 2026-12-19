---
title: Billing events
description: Apply partial billing events — features/unsetFeatures direct rules, idempotency, and strict rejection of unknown plans and features.
---

# Billing events

Billing state changes arrive as **events**: generic JSON you POST (or
apply in-process), or normalized events from a plugin such as Stripe. Core
never talks to a payment provider directly — it only sees this shape
([API_CONTRACT.md](https://github.com/sudoR3D/kyoka/blob/main/API_CONTRACT.md),
"POST /v1/events").

## The event shape

```json
{
  "idempotencyKey": "evt_custom_1",
  "aliases": [
    { "kind": "auth", "value": "user_ada" },
    { "kind": "stripe", "value": "cus_ada" }
  ],
  "plan": "pro",
  "status": "active",
  "periodEndsAt": "2026-12-14T00:00:00.000Z",
  "features": { "image.download": 20 },
  "unsetFeatures": ["old.addon"]
}
```

| Field            | Required | Meaning                                                        |
|------------------|----------|----------------------------------------------------------------|
| `idempotencyKey` | yes      | Unique per logical event; replays no-op (below)                |
| `source`         | no       | Provenance tag, default `"generic"`; part of the idempotency scope |
| `subjectId`      | no       | Target an existing `sub_…` (never creates); mutually exclusive need with aliases — see targeting below |
| `aliases`        | if no `subjectId` | At least one required without `subjectId`; a missing subject is created |
| `plan`           | no       | Plan slug to store on the subject (must exist)                 |
| `status`         | no       | One of `free` `trial` `active` `canceling` `past_due` `grace` `suspended` |
| `periodEndsAt` / `graceEndsAt` / `trialEndsAt` | no | Date to set, `null` to clear, omit to keep |
| `features`       | no       | Partial **direct rules** to upsert (below)                     |
| `unsetFeatures`  | no       | Feature keys whose **direct rules** are deleted (below)        |

Response: `{ applied, duplicate, subjectId, created }` — `created: true`
only when this event created the subject.

## Partial updates: only mentioned fields change

All billing fields are optional-partial. An event mentioning only
`features` does not touch plan, status, or dates:

```ts
await entitlements.api.applyBillingEvent({
  idempotencyKey: "evt_addon_1",
  aliases: [{ kind: "auth", value: "user_ada" }],
  features: { "image.download": 20 },
});
// subject stays on its current plan/status; one direct rule is upserted
```

Date fields follow the same rule, with one explicit twist: sending
`null` **clears** the stored date, omitting the key **keeps** it. Sending
`{ status: "grace", graceEndsAt: null }` therefore means "in grace, with
no grace end date" — which judgment treats as still entitled (see
[Rules, status, and caps](/concepts/rules-and-status/)).

Targeting a subject:

- **`subjectId` present** — targets that existing subject (unknown id →
  `404 subject_not_found`; never creates). Aliases become optional; any
  aliases sent are linked to that subject before state applies, and an
  alias owned by another subject fails the whole event (`409 alias_conflict`).
- **No `subjectId`** — at least one alias is required. Matching aliases
  resolve to their existing subject (extra aliases get linked); no match
  creates a new subject (on the event's `plan`/`status`, or
  `defaultPlan`/`free` when omitted).

## `features` and `unsetFeatures`: direct-rule semantics

`features` upserts **direct rules** (billing pipe) for the mentioned keys
only. Values use the usual rule shorthand
(`true` unlimited, `number` capped, `false` explicit deny,
`{ enabled?, limit? }`):

```json
{ "features": { "image.download": 20, "branding.hide": false } }
```

- Allow/cap (`true`, `20`): the subject gets a direct rule that wins over
  the plan — entirely — until unset or overwritten.
- Deny (`false`): a stored direct deny. `check` returns
  `allowed: false, reason: "direct:disabled"` even on a plan that allows
  the feature. Absent ≠ deny; `false` is an explicit statement.
- Unmentioned keys: untouched (their direct rules, if any, persist).

`unsetFeatures` deletes the direct rule for each listed key, so judgment
falls back to the effective plan for that feature. It does **not** write
an allow, and it never touches force rules:

```ts
await entitlements.api.applyBillingEvent({
  idempotencyKey: "evt_addon_end_1",
  aliases: [{ kind: "auth", value: "user_ada" }],
  unsetFeatures: ["image.download"], // falls back to plan
});
```

Listing the same key in both `features` and `unsetFeatures` is a
`400 invalid_input` conflict. Verified end-to-end (direct deny → unset →
plan allow resumes) in the core test suite.

## Idempotency: atomic, replay-safe

The idempotency record and the state change commit in **one
transaction**. A replay of the same `(source, idempotencyKey)` — even
with a different payload — is a no-op:

```json
{ "applied": false, "duplicate": true, "subjectId": null, "created": false }
```

Observed with the Hono example: sending `evt_demo_1` twice (second time
downgrading to free) returned `duplicate: true` and the subject stayed on
pro/active. Note the replay response's `subjectId` echoes the event's
`subjectId` when one was sent, and is `null` for alias-targeted replays —
don't rely on it to learn which subject the original event touched; use
the result of the first delivery.

## Strict rejection: unknown plans and features fail the whole event

Events are validated *before* anything applies:

- A `plan` slug that doesn't exist → `400 invalid_input`
  (`Kyoka: unknown plan "nope"`).
- Any key in `features` (or a plan template key the event's plan carries)
  that isn't an active catalog feature → `400 invalid_input`. In config
  mode the catalog derives from your plan keys, so the check still
  applies. Seeding order matters in database mode — see
  [Plans and catalog seeding](/guides/embed/plans-and-catalog/).
- `unsetFeatures` keys must exist in the catalog (any lifecycle) →
  otherwise `400 invalid_input`.
- An alias already owned by another subject → `409 alias_conflict`,
  before billing state changes.

A rejected event records no idempotency entry, so fixing the payload and
retrying with the same key is safe.

## In-process and HTTP

Both transports run the identical core path:

```ts
await entitlements.api.applyBillingEvent({ idempotencyKey: "…", /* … */ });
```

```bash
curl -s http://localhost:8787/api/kyoka/v1/events \
  -H 'content-type: application/json' \
  -d '{"idempotencyKey":"evt_demo_1","aliases":[{"kind":"auth","value":"user_ada"}],"plan":"pro","status":"active"}'
# {"applied":true,"duplicate":false,"subjectId":"sub_…","created":false}
```

Error codes for every failure above are tabulated in
[Errors and reasons](/reference/errors-and-reasons/). For
provider-shaped ingress (Stripe), use the [Stripe plugin](/guides/embed/stripe/)
instead of hand-mapping events.
