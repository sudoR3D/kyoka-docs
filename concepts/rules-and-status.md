---
title: Rules, status, and caps
description: Direct vs force rules, judgment precedence, status selecting the effective plan, usage caps, and idempotent billing events.
---

# Rules, status, and caps

Per-subject exceptions to a plan come in two flavors, written by two
different pipes. Billing never touches admin rules, and admin never
touches billing state.

|                 | Direct rule (billing pipe)              | Force rule (admin pipe)                     |
|-----------------|------------------------------------------|---------------------------------------------|
| Written by      | Billing events (`features` field)        | Admin API (`subjects.setOverride`)          |
| Typical writer  | Stripe plugin / your billing backend     | Support, ops, console                       |
| Wins over       | Plan                                     | Direct and plan                             |
| Loses to        | Force                                    | — (top of the stack)                        |
| Extras          | `false` = stored explicit deny           | optional `expiresAt`, optional `reason`     |

A force rule does **not** change the subject's plan slug or billing
status. A VIP user can be granted `export.png` ×10 by a force rule while
remaining on the `free` plan — useful for comps, incident mitigation, and
abuse response (`enabled: false`).

## Judgment: highest present rule wins entirely

At `check` time Kyoka evaluates one feature for one subject:

```text
1. Active force rule for the feature?   → use it (entirely)
2. Else direct rule for the feature?    → use it (entirely)
3. Else rule in the effective plan?     → use it (entirely)
4. Else                                 → deny (unknown_feature)
```

"Entirely" is literal: the winning rule's `enabled` *and* `limit` are the
answer. A direct cap of 2 stays a cap of 2 even if the plan allows
unlimited; a force deny blocks even unlimited plan access. There is no
field-by-field merging across layers.

Each layer reports a machine-readable `reason` in the result (full table
in [Errors and reasons](/reference/errors-and-reasons)):

- allow via force/direct: `"force"` / `"direct"`
- deny via force/direct: `"force:disabled"` / `"direct:disabled"`
- via plan: `"plan:<slug>"`, or `"plan:<slug>:disabled"` for a stored
  `false` in the plan
- no rule anywhere: `"unknown_feature"`
- capped and exhausted: `"limit_reached"` (see below)

A force rule whose `expiresAt` has passed is simply absent at judgment
time — expiry is lazy (compared at `check`, no background job), and
judgment falls through to direct, then plan.

## Status selects the effective plan (no hard gate)

A subject's billing **status** never directly allows or denies anything.
It only picks *which plan template* step 3 consults:

- **Entitled** → the subject's own `planSlug`:
  - `trial` and `active`: always entitled
  - `canceling`: entitled until `periodEndsAt` (a `null` end = still entitled)
  - `grace`: entitled until `graceEndsAt` (a `null` end = still entitled)
- **Not entitled** → your configured `defaultPlan`:
  `free`, `suspended`, `past_due`, and `canceling`/`grace` past their end
  dates.

Consequences worth internalizing:

- A `past_due` pro subject is judged against the free plan — free
  features still work, pro-only features deny as `unknown_feature` —
  unless a direct or force rule says otherwise. Explicit rules *can*
  enable features beyond the default plan on non-entitled subjects;
  there is no hard status deny.
- `check`'s result field `plan` (and the JWT `plan` claim) is the
  **effective** plan actually consulted, selected by status: a
  `past_due` pro subject reports `plan: "free"` with
  `reason: "plan:free"`. The `reason` names the deciding layer
  (`force`, `direct`, `plan:<slug>`, …). The subject's raw stored slug
  stays visible in the admin subject view (`view.subject.planSlug`).
- If judgment reaches the plan step and the effective slug doesn't exist
  as a plan, the answer is deny with reason `unknown_plan:<slug>` — but
  only at that step. A force or direct rule above it still decides. That
  is also why billing events reject unknown plan slugs up front
  (`400 invalid_input`): subjects shouldn't end up pointing at plans
  that don't exist.

Normative detail: [STATE_MACHINE.md](https://github.com/sudoR3D/kyoka/blob/main/STATE_MACHINE.md)
in the OSS repo.

## Caps: Kyoka stores limits, you store usage

Kyoka owns the cap (`limit`); your database owns the count. Pass your
current count into `check` as `used`:

```ts
const result = await entitlements.api.check({
  subject: "user_ada",
  feature: "export.png",
  used: countFromYourDatabase, // Kyoka never increments or stores this
});
// limit 5, used 5 → { allowed: false, reason: "limit_reached", limit: 5 }
```

`used >= limit` denies with `limit_reached` — checked *within* whichever
rule won, including force/direct caps, not just plan caps. Omitting
`used` skips the cap test entirely (you get `allowed` based on
`enabled` alone), which suits boolean features. Kyoka never writes usage
counters; increments, resets, and metering are entirely your app's job.

## Billing events are partial and idempotent

Billing state arrives as **events** (generic JSON, or mapped by a plugin
such as Stripe). Every billing field is optional-partial: only fields you
mention change.

- Mention `plan`/`status`, omit the rest → plan/status change, period and
  grace dates keep their previous values. Send a date as `null` to
  *clear* it; omit it to *keep* it.
- `features` **upserts direct rules for the mentioned keys only** —
  including `false` as a stored explicit deny (`direct:disabled`).
  Unmentioned keys on the subject are untouched.
- `unsetFeatures` **deletes** direct rules for the listed keys, so
  judgment falls back to the plan for those features. It never touches
  force rules, and it never re-enables anything by itself.
- Listing a feature in both `features` and `unsetFeatures` is a
  `400 invalid_input` conflict.
- Unknown/`deprecated`/`removed` feature keys, and unknown plan slugs,
  reject the whole event with `400 invalid_input` (nothing is applied).

Every event carries an `idempotencyKey` (Stripe's `event.id`, or a key
your billing backend chooses). The state change and the idempotency
record are applied **atomically in one transaction**: replaying an event
is a safe no-op returning `{ applied: false, duplicate: true,
created: false }`, even if the replay carries a different payload. The
key is scoped by `(tenant, source, idempotencyKey)` — see the
[billing events guide](/guides/embed/billing-events).

## Try it

Force beats direct beats plan:

```ts
// Billing pipe: direct cap of 2 on export.png
await entitlements.api.applyBillingEvent({
  idempotencyKey: "evt_42",
  aliases: [{ kind: "auth", value: "user_ada" }],
  features: { "export.png": 2 },
});
await entitlements.api.check({ subject: "user_ada", feature: "export.png", used: 1 });
// { allowed: true, limit: 2, reason: "direct" }

// Admin pipe: force a comp of 10, with a reason on record
await entitlements.api.subjects.setOverride({
  subject: "user_ada",
  feature: "export.png",
  limit: 10,
  reason: "support comp #1234",
});
await entitlements.api.check({ subject: "user_ada", feature: "export.png", used: 5 });
// { allowed: true, limit: 10, reason: "force" }
```

Behavioral rules above are enforced in `oss/packages/kyoka/src/check.ts`
(the judge), `rules.ts` (normalization and entitlement), and `events.ts`
(billing events) — see [API_CONTRACT.md](https://github.com/sudoR3D/kyoka/blob/main/API_CONTRACT.md)
for the normative summary.

The same judgment powers the admin subject view: `subjects.get` returns
the stored `rules` plus a computed `effective` list (one entry per plan
feature, rule, and non-removed catalog key) showing each feature's
winning `source` (`force` | `direct` | `plan` | `none`) and `reason`.
See the [admin guide](/guides/embed/admin).
