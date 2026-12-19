---
title: Embed library
description: Use @kyoka-js/kyoka inside your own app — quickstart, billing events, Stripe, and the feature catalog.
---

# Embed library

Embed Kyoka in your own application, Better Auth–style: install the
library, configure it in-process, mount its HTTP handler if you want
routes, and call `check` wherever you need an entitlement answer.

This quickstart is based on the runnable
[`oss/examples/hono`](https://github.com/sudoR3D/kyoka/tree/main/examples/hono)
example. Every command and response below was executed against that
example; generated ids, timestamps, and tokens will differ on your run.

Requirements: Node 22+ (or Bun), and a TypeScript ESM app. The core
packages are `@kyoka-js/kyoka` 0.3.0 and `@kyoka-js/stripe` 0.3.0.

## 1. Install

```bash
bun add @kyoka-js/kyoka hono
# or: npm install @kyoka-js/kyoka hono
```

## 2. Configure Kyoka (config plan store)

Create `src/index.ts`. This mirrors the example app, minus the optional
Stripe plugin:

```ts
import { Hono } from "hono";
import { generateEs256KeyPair, kyoka, mountKyoka } from "@kyoka-js/kyoka";
import { memoryAdapter } from "@kyoka-js/kyoka/adapters/memory";

const keys = await generateEs256KeyPair(); // demo only — see note below
const entitlements = kyoka({
  database: memoryAdapter(), // demo only — see Postgres note below
  planStore: "config",
  defaultPlan: "free",
  issuer: "http://localhost:8787/api/kyoka",
  privateKey: keys.privateKey,
  publicKey: keys.publicKey,
  plans: {
    free: {
      features: {
        "export.csv": { enabled: true },
        "export.png": { limit: 5 },
      },
    },
    pro: {
      features: {
        "export.csv": { enabled: true },
        "export.png": { limit: null }, // unlimited
        "branding.hide": { enabled: true },
      },
    },
  },
});

const app = new Hono();
mountKyoka(app, entitlements); // serves everything under /api/kyoka

app.get("/", (c) => c.text("Kyoka example up. Try POST /api/kyoka/v1/check"));

const port = Number(process.env.PORT ?? 8787);
console.log(`Kyoka example listening on http://localhost:${port}`);
export default { port, fetch: app.fetch };
```

Run it:

```bash
bun run src/index.ts
# Kyoka example listening on http://localhost:8787
```

Two demo shortcuts to replace before production:

- **Storage:** `memoryAdapter()` keeps everything in process memory (fine
  for a tour and tests, not for real data). Swap in Postgres on your app's
  own database:

  ```ts
  import { pgAdapter } from "@kyoka-js/kyoka";

  const database = pgAdapter(process.env.DATABASE_URL!);
  await database.migrate(); // creates the kyoka_* tables
  // …then pass `database` as the `database` option above.
  ```

- **Signing keys:** `generateEs256KeyPair()` mints a fresh pair per boot,
  so restarts rotate your JWKS and invalidate outstanding tokens. In a
  real app, generate once and persist the PEMs (env or secret store),
  passing them as `privateKey`/`publicKey`.

## 3. Ensure a subject, then check

`subjects.ensure` is the idempotent create/link call. It creates the
subject on your `defaultPlan` (status `free`) only if no alias matches:

```bash
curl -s http://localhost:8787/api/kyoka/v1/subjects \
  -H 'content-type: application/json' \
  -d '{"aliases":[{"kind":"auth","value":"user_ada"}]}' | jq
```

```json
{
  "subjectId": "sub_01MA7P1ESHJ5BHF2DF7PE0R0B0",
  "created": true
}
```

Now check features. Kyoka stores the cap; your app tracks usage and
passes it in as `used`:

```bash
# Free plan allows CSV exports, unlimited:
curl -s http://localhost:8787/api/kyoka/v1/check \
  -H 'content-type: application/json' \
  -d '{"subject":"user_ada","feature":"export.csv"}' | jq

# PNG exports are capped at 5 on free; usage tracked by your app:
curl -s http://localhost:8787/api/kyoka/v1/check \
  -H 'content-type: application/json' \
  -d '{"subject":"user_ada","feature":"export.png","used":3}' | jq
curl -s http://localhost:8787/api/kyoka/v1/check \
  -H 'content-type: application/json' \
  -d '{"subject":"user_ada","feature":"export.png","used":5}' | jq
```

Observed output (trimmed to the relevant fields; token elided — yours is a fresh JWT):

```json
{ "allowed": true,  "feature": "export.csv", "plan": "free", "status": "free",
  "limit": null, "reason": "plan:free", "token": "eyJ…", "expiresAt": "…" }

{ "allowed": true,  "feature": "export.png", "used": 3, "limit": 5, "reason": "plan:free", … }

{ "allowed": false, "feature": "export.png", "used": 5, "limit": 5, "reason": "limit_reached", … }
```

A feature absent from the effective plan denies gracefully — no error:

```bash
curl -s http://localhost:8787/api/kyoka/v1/check \
  -H 'content-type: application/json' \
  -d '{"subject":"user_ada","feature":"branding.hide"}' | jq
# { "allowed": false, "reason": "unknown_feature", … }
```

And a subject you never ensured (without `lazyCreate`) is an HTTP error:

```bash
curl -s http://localhost:8787/api/kyoka/v1/check \
  -H 'content-type: application/json' \
  -d '{"subject":"user_missing","feature":"export.csv"}'
# {"error":"subject_not_found"}   (HTTP 404)
```

## 4. Verify the token

`check` signs allow *and* deny results. Anyone holding the token can
verify it against your public JWKS — no API key required. Save this as
`verify-token.ts` next to your app and run it with `bun run verify-token.ts`
while the server above is running:

```ts
import { verify } from "@kyoka-js/kyoka";

const base = "http://localhost:8787/api/kyoka";
const res = await fetch(`${base}/v1/check`, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ subject: "user_ada", feature: "export.csv" }),
});
const { token } = await res.json();

const claims = await verify(token, {
  jwksUrl: `${base}/v1/jwks`,
  issuer: base,
});
console.log(claims.allowed, claims.feature, claims.reason);
// true export.csv plan:free
```

The JWKS document itself is public:

```bash
curl -s http://localhost:8787/api/kyoka/v1/jwks | jq '.keys[0] | {kid, alg, kty, crv}'
# { "kid": "kyoka-1", "alg": "ES256", "kty": "EC", "crv": "P-256" }
```

Prefer calling over HTTP from another process? `@kyoka-js/client`
(0.2.0) wraps the same calls: `createClient({ baseUrl })`, then
`client.check(…)`, `client.subjects.ensure(…)`, `client.verify(token, issuer)`.
See the [reference](/reference/in-process-api/).

## Where to next

- [Plans and catalog seeding](/guides/embed/plans-and-catalog/) — `config` vs
  `database` stores; seed-first under strict writes.
- [Billing events](/guides/embed/billing-events/) — partial updates,
  `features`/`unsetFeatures`, idempotency.
- [Stripe plugin](/guides/embed/stripe/) — metadata keys, `priceIdToPlan`, lifecycle mapping.
- [Admin API](/guides/embed/admin/) — force overrides with expiry/reason, subject view.
- [Lazy creation](/guides/embed/lazy-create/) — opt-in `lazyCreate` semantics.

Concepts behind these steps: [Subjects and aliases](/concepts/subjects/) ·
[Tokens](/concepts/tokens/) · normative detail in
[API_CONTRACT.md](https://github.com/sudoR3D/kyoka/blob/main/API_CONTRACT.md).
