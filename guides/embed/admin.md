---
title: Admin API
description: Force overrides with expiry and reason, clearing them, and reading the subject view (rules + effective).
---

# Admin API

The admin pipe writes **force rules**: per-subject exceptions that win
over direct rules and plans. It never touches plan slugs, billing status,
or direct rules — and billing events never touch force rules. Force
writes require the feature to exist in the catalog as `active` (in
database mode: seed first — see
[Plans and catalog seeding](/guides/embed/plans-and-catalog/)).

In-process this is `entitlements.api.subjects.*` and
`entitlements.api.aliases.*`; over HTTP it is the `/v1/admin/…` routes.
Same behavior either way — see the [HTTP reference](/reference/http-api/).

## Setting a force override

```ts
await entitlements.api.subjects.setOverride({
  subject: "user_ada", // alias value or sub_… id
  feature: "export.png",
  limit: 10, // enabled implied when limit set; or pass enabled explicitly
  reason: "support comp #1234",
  expiresAt: "2026-12-31T00:00:00.000Z", // optional; ISO string or Date
});
```

Input follows the same normalization as every rule: omitted `enabled`
with a `limit` means enabled; `{ enabled: false }` is a force deny
(`reason: "force:disabled"` at check time). Sending neither `enabled`
nor `limit` is invalid (`400 invalid_input`). Unknown/inactive feature
keys reject with `400`; unknown subjects reject with
`404 subject_not_found`. The stored row keeps your `reason` and
`expiresAt` for audit/debug reads.

Expiry is **lazy**: the row stays in storage, but judgment ignores it
once `now >= expiresAt` and falls through to direct → plan. There is no
background sweeper and no event on expiry — re-`check` to observe the
fall-through.

## Clearing a force override

```ts
const cleared = await entitlements.api.subjects.clearOverride({
  subject: "user_ada",
  feature: "export.png",
});
// true if a force rule was deleted; direct/plan then decide again
```

Clearing deletes **only** the force row. A direct deny underneath
resurfaces immediately — clearing is "remove the admin exception", not
"grant access".

End-to-end (verified against the running example):

```bash
# Force-deny a pro subject's branding feature (plan allows it):
curl -s -X PUT http://localhost:8787/api/kyoka/v1/admin/subjects/user_ada/overrides/branding.hide \
  -H 'content-type: application/json' \
  -d '{"enabled":false,"reason":"abuse"}'
# {"source":"force","feature":"branding.hide","enabled":false,"limit":null,"reason":"abuse", …}

curl -s -X POST http://localhost:8787/api/kyoka/v1/check \
  -H 'content-type: application/json' \
  -d '{"subject":"user_ada","feature":"branding.hide"}' | jq .reason
# "force:disabled"

curl -s -X DELETE http://localhost:8787/api/kyoka/v1/admin/subjects/user_ada/overrides/branding.hide
# {"cleared":true}
```

## Subject view: `rules` + `effective`

`subjects.get(subjectOrAlias)` returns `null` for a missing subject
(never creates one), otherwise the full debugging picture:

```ts
const view = await entitlements.api.subjects.get("user_ada");
view.subject;    // { id, planSlug, status, periodEndsAt, graceEndsAt, … }
view.aliases;    // [{ kind: "auth", value: "user_ada" }, …]
view.rules;      // stored rows: [{ feature, source: "direct"|"force", enabled, limit, expiresAt, reason }]
view.effective;  // computed per feature: [{ feature, enabled, limit, source, reason }]
```

`effective` is the judge's opinion over the union of effective-plan
features, stored rules, and non-removed catalog keys: `source` is
`force` | `direct` | `plan` | `none`, and `reason` matches `check`
reasons (`"force"`, `"direct:disabled"`, `"plan:pro"`,
`"unknown_feature"`, …) — computed **without** a `used` count, so caps
report their `limit` but never `limit_reached` here. Use it for support
tooling ("why is Ada denied?") before reaching for overrides.

HTTP form: `GET /v1/admin/subjects/:subjectOrAlias` (404 `not_found`
when the subject doesn't exist — note this differs from the in-process
`null`).

## Aliases via admin

```ts
await entitlements.api.aliases.add({
  subject: "user_ada", kind: "stripe", value: "cus_ada",
}); // 404 if subject missing; 409 alias_conflict if owned elsewhere
await entitlements.api.aliases.remove({ kind: "stripe", value: "cus_ada" });
// → boolean: true if an alias was removed
```

`aliases.add` never creates subjects. Removing the alias a user signed
in with can orphan them from `check`-by-alias — the `sub_…` id still
resolves, but plan for re-linking via `subjects.ensure`
([Subjects and aliases](/concepts/subjects/)).
