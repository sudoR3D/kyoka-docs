---
title: Plans and the feature catalog
description: Plan templates, rule normalization, the seeded feature catalog with strict writes, and config vs database plan stores.
---

# Plans and the feature catalog

Two kinds of shared definitions decide most `check` answers: **plans**
(bundles of feature rules) and the **feature catalog** (the registry of
feature keys your app is allowed to write rules about).

## Features and rules

A **feature** is just a string key your app checks: `"export.csv"`,
`"export.png"`, `"branding.hide"`, `"seat.add"`, …

Every rule about a feature — in a plan, a direct rule, or a force rule —
normalizes at write time to one explicit shape:

```ts
{ enabled: boolean, limit: number | null }
// limit: null  = unlimited
```

On the wire you may write shorter shorthands, which are normalized on
write:

| You write            | Stored as                        | Meaning              |
|----------------------|----------------------------------|----------------------|
| `true`               | `{ enabled: true, limit: null }` | allow, unlimited     |
| `5`                  | `{ enabled: true, limit: 5 }`    | allow, capped at 5   |
| `false`              | `{ enabled: false, limit: null }`| explicit deny        |
| `{ enabled: true }`  | `{ enabled: true, limit: null }` | allow, unlimited     |
| `{ limit: 5 }`       | `{ enabled: true, limit: 5 }`    | allow, capped at 5   |
| `{ limit: null }`    | `{ enabled: true, limit: null }` | allow, unlimited     |
| `{ enabled: false }` | `{ enabled: false, limit: null }`| explicit deny        |

Notes that matter:

- **Absent key ≠ `false`.** If a plan simply doesn't mention a feature,
  that layer has *no rule* for it, and judgment falls through to deny.
  `false` is a stored, deliberate deny that blocks lower layers.
- `{}` (empty object) is invalid and rejected at write time. Limits must
  be non-negative integers or `null`; a bare `null` is **not** a valid
  rule value — use `true` or `{ limit: null }` for unlimited.
- Highest present rule wins *entirely* — there is no merging of `enabled`
  from one layer with `limit` from another. See
  [Rules, status, and caps](/concepts/rules-and-status/).

## Plans

A **plan** is a named template: a slug plus a feature map. Subjects point
at a plan by slug; the template itself is shared and read at `check` time,
so editing a plan changes every subject on it immediately.

```ts
plans: {
  free: {
    features: {
      "export.csv": true,     // unlimited
      "export.png": 5,        // capped at 5
      "branding.hide": false, // explicit deny on this plan
    },
  },
  pro: {
    features: {
      "export.csv": true,
      "export.png": { limit: null }, // unlimited
      "branding.hide": true,
    },
  },
}
```

## Where plans live: `planStore`

Exactly one of two modes — there is no hybrid:

| Mode       | Plans come from                          | Admin writes |
|------------|------------------------------------------|--------------|
| `config`   | The `plans` object passed to `kyoka()` — live, in code | Plan/feature mutations reject; catalog is derived (below) |
| `database` | Rows in your database, written via the admin API | `plans.upsert`, `features.seed`, … |

In `database` mode an empty plan table is a hard error
(`503 plans_not_configured` on `check`) — Kyoka never auto-seeds plans
from code, and never silently substitutes a built-in plan. Hosted Kyoka
Cloud always runs in `database` mode.

## The seeded feature catalog

In `database` mode, every feature key must exist in the catalog table
(`kyoka_feature`, identity `(tenant_id, key)`) before anything can write a
rule about it. Each catalog entry carries optional metadata:

- `group` — organizational grouping (display only; no judging effect)
- `kind` — `"boolean"` or `"limit"` (descriptive metadata)
- `label` — human-readable name (defaults to the key)
- `lifecycle` — `"active"`, `"deprecated"`, or `"removed"`

**Strict writes:** referencing an unknown, deprecated, or removed key is
rejected with `400 invalid_input` — in plan upserts, billing-event
`features`/`unsetFeatures`, and force overrides alike. So the order of
operations in `database` mode is always: **seed features first, then write
plans and rules that mention them.**

`check` is the exception: checking an unknown feature never errors. It
returns `allowed: false` with reason `unknown_feature`, so a typo'd or
retired feature key fails closed instead of crashing your request path.

### Seed sync is explicit-partial

`features.seed(entries)` upserts **only the entries you send**, by key:

- Only fields you actually send modify an existing entry; the key itself
  never changes, and duplicates are impossible (the key is the identity).
- Entries you *don't* send are untouched — seeding a subset never deletes
  the rest of the catalog.
- Removal is explicit only: an entry with `delete: true` (or
  `lifecycle: "removed"`) tombstones the feature, deletes its subject-rule
  connections, and strips it from database plan templates. There is no
  "sync to exactly this list" mode.

### Config mode derives the catalog

With `planStore: "config"` there is no catalog table to seed. The catalog
is derived from the feature keys appearing in your `plans` object
(`kind` inferred: a numeric limit anywhere makes it a `"limit"` feature),
optionally overlaid with metadata from the `features` option:

```ts
kyoka({
  // …
  planStore: "config",
  plans: { free: { features: { "export.png": 5 } } },
  features: {
    "export.png": { group: "export", label: "PNG export" },
    "beta.import": { lifecycle: "deprecated" }, // metadata-only key
  },
})
```

Derived catalogs are read-only: `features.seed`/`upsert`/`remove` reject
in config mode. To "add" a feature in config mode, mention it in a plan
(or in `features` metadata); to retire one to non-writable, mark it
`deprecated`/`removed` there. Strict-write checks run against the derived
catalog exactly as in database mode.

Normative detail: [SCHEMA.md](https://github.com/sudoR3D/kyoka/blob/main/SCHEMA.md)
(`kyoka_feature`) and [DECISIONS.md](https://github.com/sudoR3D/kyoka/blob/main/DECISIONS.md)
("Core reset (2026-12)") in the OSS repo.

## Try it

Database mode, seed-first (full guide:
[Plans and catalog seeding](/guides/embed/plans-and-catalog/)):

```ts
await entitlements.api.features.seed([
  { key: "export.csv", kind: "boolean", label: "CSV export" },
  { key: "export.png", kind: "limit", group: "export" },
]);
await entitlements.api.plans.upsert({
  slug: "free",
  features: { "export.csv": true, "export.png": 5 },
});
```
