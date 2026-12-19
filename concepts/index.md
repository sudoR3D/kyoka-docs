---
title: Concepts
description: The core model — subjects, aliases, plans, the feature catalog, direct/force rules, and billing status.
---

# Concepts

Kyoka answers one question: **can this subject use this feature right now?**

You call `check({ subject, feature })`. Kyoka resolves who the subject is,
finds the single rule that decides the answer, applies any usage cap you
report, and returns JSON — plus, when you have configured signing keys, a
signed JWT you can verify anywhere against a public JWKS document.

This section explains the mental model behind that answer. The hands-on
version lives in the [embed guide](/guides/embed/); exact shapes
live in the [reference](/reference/) and the normative contracts
in the [`sudoR3D/kyoka`](https://github.com/sudoR3D/kyoka) repo
([API_CONTRACT.md](https://github.com/sudoR3D/kyoka/blob/main/API_CONTRACT.md),
[DOMAIN.md](https://github.com/sudoR3D/kyoka/blob/main/DOMAIN.md),
[STATE_MACHINE.md](https://github.com/sudoR3D/kyoka/blob/main/STATE_MACHINE.md)).

## The mental model

```text
Subject (sub_… + aliases) ──► plan slug + billing status
        │
        ├── direct rules   (written by your billing pipe)
        └── force rules    (written by your admin pipe, wins over all)

check(subject, feature):
  1. active force rule? ──────────────────────► use it, entirely
  2. else direct rule? ───────────────────────► use it, entirely
  3. else rule in the *effective* plan ───────► use it, entirely
        effective plan = subject's plan when entitled,
                         otherwise your defaultPlan
  4. else ────────────────────────────────────► deny
```

Three ideas do most of the work:

- **A plan is a shared template, not a copy.** A subject only stores a
  plan *slug* (a pointer). Editing a plan changes the answer for every
  subject on it, immediately, because the plan is read at `check` time.
- **The highest present rule wins entirely.** Rules are never merged
  across layers: if a direct rule caps a feature at 2, a plan that allows
  it unlimited does not soften that cap. See
  [Rules, status, and caps](/concepts/rules-and-status/).
- **Billing status selects a plan; it is not a hard gate.** An entitled
  subject is judged against its own plan; everyone else against your
  `defaultPlan`. An explicit direct or force rule can still allow a
  feature beyond the default plan — including on `free` or `past_due`
  subjects.

## Page map

- [Subjects and aliases](/concepts/subjects/) — who a subject is, how your app's
  user ids bridge to Kyoka's `sub_…` ids, and how alias conflicts fail.
- [Plans and the feature catalog](/concepts/plans-and-features/) — the plan
  templates, the seeded catalog, strict writes, and `config` vs
  `database` plan stores.
- [Rules, status, and caps](/concepts/rules-and-status/) — direct vs force
  rules, judgment precedence, status → effective plan, usage caps, and
  idempotency.
- [Tokens: JWT and JWKS](/concepts/tokens/) — what `check` signs, how to verify
  it without any Kyoka secret, and the token-less mode.

## Packages

- `@kyoka-js/kyoka` **0.3.0** — the core library described here.
- `@kyoka-js/stripe` **0.3.0** — the Stripe webhook plugin.
- `@kyoka-js/client` **0.2.0** — a typed HTTP client for calling a Kyoka
  HTTP surface (your own mount or hosted Kyoka) from a separate process.

## Try it

The smallest useful embed is in the
[quickstart](/guides/embed/): install, configure plans, ensure a
subject, run a `check`, and verify the returned token.

```ts
const result = await entitlements.api.check({
  subject: "user_ada", // any alias value, or the sub_… id
  feature: "export.csv",
});
// { allowed: true, reason: "plan:free", limit: null, token: "eyJ…", … }
```
