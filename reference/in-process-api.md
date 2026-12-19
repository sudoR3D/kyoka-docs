---
title: In-process API
description: kyoka() options, the api.* surface (check, billing events, plans, features, subjects, aliases), token helpers, and @kyoka-js/client.
---

# In-process API

Embedding means calling `kyoka(options)` once and using the returned
instance directly — no HTTP round-trip to your own process.

```ts
import { kyoka } from "@kyoka-js/kyoka";

const entitlements = kyoka({
  database,              // required: pgAdapter(…) or a custom adapter
  planStore: "config",   // "config" XOR "database"
  plans: { /* required in config mode */ },
  defaultPlan: "free",   // required
  // tenantId: "",       // embed: omit or ""; hosted: required tenant id
  // issuer, privateKey, publicKey, kid, tokenTtlSeconds, // JWT minting
  // basePath: "/api/kyoka", // handler mount base (default)
  // features: { /* config-mode catalog metadata overlay */ },
  // plugins: [stripe({ /* … */ })],
});
```

`kyoka()` throws immediately when `database` or `defaultPlan` is
missing, when `planStore` isn't `"config"`/`"database"`, or when
config mode has no `plans`. The instance exposes three things:
`api` (below), `handler(req)` (the HTTP/Web-standard handler), and
`options`.

## `api` surface

| Call | Signature | Notes |
|------|-----------|-------|
| `api.check` | `({ subject, feature, used?, lazyCreate? }) → CheckResult` | Subject is any alias value or `sub_…`; see [lazy creation](/guides/embed/lazy-create/) |
| `api.applyBillingEvent` | `(BillingEventInput) → { applied, duplicate, subjectId, created }` | Partial + idempotent; see [billing events](/guides/embed/billing-events/) |
| `api.plans.list` | `() → PlanRecord[]` | Database mode only; rejects in config mode |
| `api.plans.get` | `(slug) → PlanRecord \| null` | Database mode only |
| `api.plans.upsert` | `({ slug, features }) → PlanRecord` | Database mode only; strict catalog; features normalized on write |
| `api.plans.delete` | `(slug) → boolean` | Database mode only |
| `api.features.list` | `() → FeatureRecord[]` | Rows (database) or derived catalog (config) |
| `api.features.upsert` | `(FeatureSeedEntry) → FeatureRecord` | Database mode only; single-entry `seed` |
| `api.features.seed` | `(FeatureSeedEntry[]) → FeatureRecord[]` | Database mode only; explicit-partial; `delete: true`/`lifecycle: "removed"` tombstones |
| `api.features.remove` | `(key) → FeatureRecord` | Database mode only |
| `api.subjects.ensure` | `({ aliases }) → { subjectId, created }` | Idempotent create/link on `defaultPlan`; never changes billing state |
| `api.subjects.get` | `(subjectOrAlias) → SubjectView \| null` | `null` when missing; `{ subject, aliases, rules, effective }` otherwise |
| `api.subjects.setOverride` | `({ subject, feature, enabled?, limit?, expiresAt?, reason? }) → SubjectRuleRecord` | Writes a **force** rule; `404` unknown subject, `400` unknown/inactive feature |
| `api.subjects.clearOverride` | `({ subject, feature }) → boolean` | Deletes the force rule only |
| `api.aliases.add` | `({ subject, kind, value }) → AliasRecord` | Never creates subjects; `409` if owned elsewhere |
| `api.aliases.remove` | `({ kind, value }) → boolean` | — |

Key result shapes: `CheckResult` is
`{ allowed, feature, subject, subjectId, plan, status, limit, used?, reason, token?, expiresAt? }`
where `plan` is the subject's *stored* slug and `reason` names the
effective plan actually consulted (see
[Rules, status, and caps](/concepts/rules-and-status/)).
`BillingEventInput` fields are all optional except `idempotencyKey`
plus (`subjectId` XOR at-least-one-alias).

## Token helpers

Exported from `@kyoka-js/kyoka`:

| Helper | Purpose |
|--------|---------|
| `generateEs256KeyPair()` | Mint a PKCS8/SPKI ES256 pair (bootstrap/tests; persist real keys yourself) |
| `verify(token, { jwks \| jwksUrl \| publicKey, issuer? })` | Verify a minted JWT; returns typed claims, throws on bad signature/issuer/expiry |
| `buildJwks(ctx)` / `loadTokenContext(options)` | JWKS document construction from options (used by the handler) |
| `mintToken(ctx, result)` | Sign one check result (used by `check` itself) |
| `setEntitlementCookie(target, token, opts?)` | `HttpOnly` `kyoka_entitlement` cookie on a `Response`/`Headers` (`Secure`, `SameSite=Lax`, `Path=/` by default) |

Claims: `{ sub, feature, allowed, plan, reason, limit?, iss, iat, exp }`
with `alg: ES256` and `kid` header (default `kyoka-1`). If `issuer` or
`privateKey` is unset, `check` omits `token`/`expiresAt` entirely and
`verify` is simply unused — see
[Tokens](/concepts/tokens/).

## Mounting the handler

`instance.handler` takes a standard `Request` and returns `Promise<Response>`.
Helpers cover the common shapes:

- `mountKyoka(app, instance)` — Hono: registers `<basePath>/*` forwarding
  `c.req.raw` to the handler.
- `toNextHandler(instance)` — Next.js route handlers: returns
  `(req) => instance.handler(req)`.
- Anything else fetch-shaped: call `instance.handler(req)` yourself.

## Adapters

`database` is a `KyokaDatabase` interface; the shipped implementations
are `pgAdapter(connectionString | pool | { connectionString?, pool? })`,
exported from `@kyoka-js/kyoka` (also via the
`@kyoka-js/kyoka/adapters/pg` subpath), and `memoryAdapter()` from
`@kyoka-js/kyoka/adapters/memory` for tests/demos (not for production
data). `pgAdapter(...).migrate()` runs the `kyoka_*` schema migrations
(`runPgMigrations(pool)` is also exported from the main entry).

## `@kyoka-js/client` (typed HTTP client)

For callers in a *separate* process from the Kyoka mount:

```ts
import { createClient } from "@kyoka-js/client";

const client = createClient({ baseUrl: "https://your-app.example/api/kyoka" });
await client.check({ subject: "user_ada", feature: "export.csv" });
await client.subjects.ensure({ aliases: [{ kind: "auth", value: "user_ada" }] });
await client.events.push({ idempotencyKey: "evt_1", /* … */ });
await client.verify(token, "https://your-app.example/api/kyoka");
await client.admin.plans.list();
await client.admin.features.seed([{ key: "export.csv", kind: "boolean" }]);
await client.admin.subjects.get("user_ada");
await client.admin.subjects.setOverride({ subject: "user_ada", feature: "export.png", limit: 10 });
await client.admin.aliases.add({ subject: "user_ada", kind: "stripe", value: "cus_ada" });
```

Config: `{ baseUrl }` for a self-hosted mount, or
`{ tenantId, apiKey }` for Kyoka Cloud (env fallbacks:
`KYOKA_BASE_URL`, `KYOKA_TENANT_ID`, `KYOKA_API_KEY`). Non-2xx responses
throw `KyokaApiError` (`status` + server `code`); transport failures
throw `KyokaNetworkError`. `client.verify` checks tokens against the
instance's JWKS endpoint — no API key needed for verification.
