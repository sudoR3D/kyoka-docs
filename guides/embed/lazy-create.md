---
title: Lazy creation
description: Opt-in lazyCreate on check — creates a default-plan subject with an auth alias; sub_… ids are never auto-created.
---

# Lazy creation

By default `check` is read-only: an unknown subject is an error, not a
creation opportunity.

```bash
curl -s http://localhost:8787/api/kyoka/v1/check \
  -H 'content-type: application/json' \
  -d '{"subject":"user_missing","feature":"export.csv"}'
# {"error":"subject_not_found"}   (HTTP 404)
```

Pass `lazyCreate: true` to opt in per call. An unknown **alias value**
then creates a subject on the fly — on your `defaultPlan`, status
`free`, with a single alias `{ kind: "auth", value: <subject string> }` —
and the check proceeds against it:

```bash
curl -s http://localhost:8787/api/kyoka/v1/check \
  -H 'content-type: application/json' \
  -d '{"subject":"user_missing","feature":"export.csv","lazyCreate":true}' | jq
# { "allowed": true, "plan": "free", "status": "free", "reason": "plan:free", … }
```

In-process it is the same flag:

```ts
await entitlements.api.check({
  subject: "user_lazy",
  feature: "export.csv",
  lazyCreate: true,
});
```

## Semantics and edge cases

- **Alias strings only.** A `sub_…` id is never auto-created: Kyoka
  generates ids itself, and callers cannot choose them. Checking
  `sub_nope` with `lazyCreate: true` still returns
  `404 subject_not_found`. (Verified against the example server.)
- **The created alias kind is always `auth`**, regardless of which
  system the string came from. If your user ids live under a different
  kind, prefer explicit `subjects.ensure` with the right kind; lazy
  creation is a convenience for the common "first seen at check time"
  path.
- **Create-once, then read-only.** The first lazy check creates; later
  checks (lazy or not) resolve the same subject by that alias. No
  duplicate subjects are made for repeat calls.
- **Default plan only.** Lazy creation never changes billing state: no
  plan upgrade, no status beyond `free`. A subsequent billing event for
  the same alias upgrades the same subject in place.
- **Non-boolean values reject.** Over HTTP, `"lazyCreate": "yes"` returns
  `400 {"error":"invalid_lazy_create"}` rather than being coerced.
- **`subjects.ensure` is the explicit alternative.** It does the same
  create-or-link without a feature check attached, accepts any alias
  kinds, and reports `created`. Use it at signup/login boundaries;
  reserve `lazyCreate` for "check first, ask questions later" surfaces.

Subjects and aliases background:
[Subjects and aliases](/concepts/subjects/). Error codes:
[Errors and reasons](/reference/errors-and-reasons/).
