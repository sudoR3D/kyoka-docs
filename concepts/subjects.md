---
title: Subjects and aliases
description: Who a Kyoka subject is — the canonical sub_… id, external aliases, and how check resolves any of them.
---

# Subjects and aliases

A **subject** is Kyoka's canonical entitlement holder: the person, account,
or workspace whose plan and rules you check. It is *not* a Kyoka login user
— Kyoka has no passwords of its own. Your app keeps owning authentication;
Kyoka only needs a stable id to attach entitlements to.

## The `sub_…` id

Every subject gets a server-generated id starting with `sub_` (for example
`sub_01HZX…`). That id is stable forever: Kyoka never renames it, and you
cannot choose it when creating a subject. Store it if it helps you, but
most callers never need to — aliases (below) are the normal way to refer
to a subject.

## Aliases

An **alias** is an external identifier that points at one subject:
`{ kind, value }`. Kinds are free-form strings; the conventional set is:

| Kind     | Example          | Points at                    |
|----------|------------------|------------------------------|
| `auth`   | `auth:user_ada`  | Your app's user id           |
| `app`    | `app:a1b2-…`     | Another app/system id        |
| `stripe` | `stripe:cus_ada` | A Stripe customer id         |
| `polar`  | `polar:…`        | A Polar customer id          |
| `custom:…` | `custom:legacy-7` | Anything else you invent   |

Uniform rules:

- `(kind, value)` is unique per tenant. One alias can belong to only one
  subject.
- `check` accepts a `sub_…` id **or any alias value** (a bare string, kind
  unspecified). All forms resolve to the same subject:

```ts
await entitlements.api.check({ subject: "user_ada", feature: "export.csv" });
await entitlements.api.check({ subject: "cus_ada", feature: "export.csv" });
await entitlements.api.check({ subject: "sub_01HZX…", feature: "export.csv" });
// all three return the same subjectId
```

- Creating/linking is **idempotent via `subjects.ensure`**: pass the
  aliases you know; if any of them already belongs to a subject, the rest
  are linked to that same subject and `created: false` is returned. If
  none match, a new subject is created on your `defaultPlan` with status
  `free`, and `created: true` is returned. `ensure` never changes billing
  state.
- If the aliases you pass already span **two different subjects**, the
  write fails with `409 alias_conflict` before anything changes. The same
  error fires when you try to link an alias that already belongs to
  another subject (for example via a billing event carrying a `subjectId`
  plus someone else's alias). See [Errors and reasons](/reference/errors-and-reasons/).
- Bare-string lookup matches by *value* across kinds, so keep alias values
  unique in practice even though uniqueness is per `(kind, value)`.

## The happy-path linking flow

1. Your app signs a user in and calls
   `subjects.ensure({ aliases: [{ kind: "auth", value: saasUserId }] })`
   (or lets a `check` create the subject — see
   [lazy creation](/guides/embed/lazy-create/)). The subject starts
   on the default plan.
2. At checkout, you put the **same** `saasUserId` in the payment
   provider's metadata — or, if you already have it, the existing `sub_…`
   id as `kyokaSubjectId`.
3. The provider webhook carries both the metadata and its own customer
   id. The billing event links `{ auth, saasUserId }` and
   `{ stripe, cus_… }` onto the one subject and applies the plan change.

After step 3, `cus_ada` and `user_ada` are interchangeable in `check`.

## What a subject stores

A subject row holds: the `sub_…` id, its current **plan slug**, billing
**status**, and the period/grace/trial timestamps that status depends on.
Per-feature exceptions are *not* stored on the subject row — they are
direct and force rules, covered in
[Rules, status, and caps](/concepts/rules-and-status/). Your app's profile data
(name, email, roles) stays in your app's database; Kyoka never needs it.

Normative detail: [DOMAIN.md](https://github.com/sudoR3D/kyoka/blob/main/DOMAIN.md)
and [SCHEMA.md](https://github.com/sudoR3D/kyoka/blob/main/SCHEMA.md) in
the OSS repo.

## Try it

```ts
const first = await entitlements.api.subjects.ensure({
  aliases: [{ kind: "auth", value: "user_ada" }],
});
// { subjectId: "sub_…", created: true }

const again = await entitlements.api.subjects.ensure({
  aliases: [
    { kind: "auth", value: "user_ada" },
    { kind: "stripe", value: "cus_ada" }, // linked to the same subject
  ],
});
// { subjectId: "sub_…", created: false }
```

Next: [Plans and the feature catalog](/concepts/plans-and-features/).
