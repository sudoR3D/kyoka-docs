---
title: Plans and catalog seeding
description: Config vs database plan stores, deriving vs seeding the feature catalog, and seed-first ordering under strict writes.
---

# Plans and catalog seeding

Kyoka plans live in exactly one of two stores — `config` XOR `database`,
never hybrid. This page covers both, and the feature-catalog rules that
differ between them. Concepts first:
[Plans and the feature catalog](/concepts/plans-and-features/).

## Config mode: plans in code

Pass `plans` to `kyoka()` and `planStore: "config"`. The object is read
live — editing the plan definitions changes answers for all subjects
immediately (no restart semantics to learn, just redeploy as usual).
The [quickstart](/guides/embed/) uses this mode.

```ts
const entitlements = kyoka({
  database,
  planStore: "config",
  defaultPlan: "free",
  plans: {
    free: { features: { "export.csv": true, "export.png": 5 } },
    pro: { features: { "export.csv": true, "export.png": { limit: null }, "branding.hide": true } },
  },
});
```

In config mode the feature catalog is **derived, read-only**:

- Every feature key mentioned in any plan becomes a catalog entry.
  `kind` is inferred (`"limit"` if any rule for the key carries a numeric
  limit, else `"boolean"`); `label` defaults to the key; lifecycle is
  `active`.
- The optional top-level `features` option overlays metadata
  (`group`, `kind`, `label`, `lifecycle`) and can register metadata-only
  keys that no plan mentions.
- `api.features.list()` returns the derived catalog. Mutations
  (`seed`, `upsert`, `remove`) and all plan mutations reject with a clear
  `planStore "database"` error — change the code instead.

```ts
await entitlements.api.features.list();
// [ { key: "branding.hide", kind: "boolean", lifecycle: "active", … },
//   { key: "export.csv",    kind: "boolean", lifecycle: "active", … },
//   { key: "export.png",    kind: "limit",   lifecycle: "active", … } ]
```

## Database mode: seed features, then plans

With `planStore: "database"`, plans are rows written through the admin
API, and the catalog is a real table (`kyoka_feature`). Because writes
are **strict** — unknown/deprecated/removed feature keys reject with
`400 invalid_input` — the order is mandatory:

1. **Seed the catalog** (`features.seed`) with every key you will use.
2. **Upsert plans** that mention only active seeded keys.
3. Only then do billing events, overrides, and checks have anything
   coherent to reference.

There is no auto-seed from code into the database, and an empty plan
table is an error (`503 plans_not_configured`), not a silent fallback.

```ts
const entitlements = kyoka({
  database, // pgAdapter(…) with migrate() called, in a real app
  planStore: "database",
  defaultPlan: "free",
});

await entitlements.api.features.seed([
  { key: "export.csv", kind: "boolean", label: "CSV export" },
  { key: "export.png", kind: "limit", group: "export", label: "PNG export" },
  { key: "branding.hide", kind: "boolean", label: "Hide branding" },
]);

await entitlements.api.plans.upsert({
  slug: "free",
  features: { "export.csv": true, "export.png": 5 },
});
await entitlements.api.plans.upsert({
  slug: "pro",
  features: { "export.csv": true, "export.png": true, "branding.hide": true },
});
```

Writing the plan before seeding fails — verified behavior:

```ts
await entitlements.api.plans.upsert({
  slug: "free",
  features: { "export.csv": true },
});
// InvalidInputError (400 invalid_input):
// 'Kyoka: unknown or inactive feature "export.csv" — seed it via the features API first'
```

### Seed sync is explicit-partial

`features.seed(entries)` upserts only what you send, by key:

- **Mentioned entries** upsert by key. Only fields you send modify an
  existing entry (sending `{ key: "export.csv", label: "CSV v2" }` keeps
  its previous `kind`/`group`); the key never changes and duplicates are
  impossible.
- **Absent entries are untouched.** Seeding a subset never deletes the
  rest of the catalog — there is no exact-sync mode.
- **Removal is explicit:** `{ key: "branding.hide", delete: true }` (or
  `lifecycle: "removed"`) tombstones the feature (lifecycle becomes
  `removed`), deletes its subject-rule connections, and strips it from
  database plan templates. `features.remove(key)` does the same for one
  key, and `features.upsert(entry)` is the single-entry form of `seed`.

Deprecated keys stay readable in `list()` but reject new writes; removed
keys reject writes and are excluded from the computed subject view.
`check` on any of them still denies gracefully (`unknown_feature`) rather
than erroring.

### Which mode should you pick?

- **`config`** — plans change with deploys; single-tenant embed; simplest
  start. The catalog derives from your plan keys.
- **`database`** — plans/catalog change at runtime (console, admin
  tooling, multi-tenant hosting). You own the seed-first bootstrap:
  seed features, then upsert plans, before enabling billing writes.

Either way, rule values normalize identically (shorthand `true`/`5`/
`false`/`{limit}` → `{ enabled, limit }`); see
[Plans and the feature catalog](/concepts/plans-and-features/).

HTTP equivalents (`GET|PUT|POST|DELETE /v1/admin/features…`,
`…/admin/plans…`, `POST /v1/admin/features/seed`) are in the
[HTTP reference](/reference/http-api/). Normative catalog rules:
[API_CONTRACT.md](https://github.com/sudoR3D/kyoka/blob/main/API_CONTRACT.md)
("Features (catalog)") and
[SCHEMA.md](https://github.com/sudoR3D/kyoka/blob/main/SCHEMA.md).
