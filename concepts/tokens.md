---
title: Tokens — JWT and JWKS
description: What check signs (ES256 JWT, allow and deny), how to verify it against the public JWKS, and token-less mode.
---

# Tokens: JWT and JWKS

When you configure an issuer and an ES256 key pair, every `check` result —
allow **and** deny — also carries a signed JSON Web Token and its expiry:

```json
{
  "allowed": true,
  "feature": "export.png",
  "subject": "user_ada",
  "subjectId": "sub_01HZX…",
  "plan": "free",
  "status": "free",
  "limit": 5,
  "used": 3,
  "reason": "plan:free",
  "expiresAt": "2026-11-14T03:00:00.000Z",
  "token": "eyJhbGciOiJFUzI1NiIs…"
}
```

The token is a *portable snapshot* of one judgment: one subject, one
feature. Downstream services can verify it offline against your public
JWKS — no Kyoka API key, no callback to your entitlement server. It is
not a login session and it does not replace re-checking when freshness
matters (see lifetimes below).

## Claims and signing

| Field           | Meaning                                                        |
|-----------------|----------------------------------------------------------------|
| Header `alg`    | `ES256`                                                        |
| Header `kid`    | Key id, default `kyoka-1` (`kid` option)                       |
| `sub`           | The subject's canonical `sub_…` id                            |
| `feature`       | Feature key that was checked                                   |
| `allowed`       | The judgment                                                     |
| `plan`          | Effective plan used for judgment (status-selected), not the raw stored slug |
| `reason`        | Machine-readable reason (see [Errors and reasons](/reference/errors-and-reasons)) |
| `limit`         | Winning rule's limit, or `null`/absent when unlimited          |
| `iss`           | Your configured `issuer`                                       |
| `iat` / `exp`   | Issued-at / expiry (default TTL 1 hour, `tokenTtlSeconds`)     |

Signing keys come from your Kyoka options: `issuer`, `privateKey`
(PKCS8 PEM), and optionally `publicKey` (SPKI PEM — derived from the
private key when omitted). The JWKS document is served from your mount
(`GET <basePath>/v1/jwks`, also `/jwks` and `/.well-known/jwks.json`)
and lists the public keys with their `kid` values, so verifiers can
rotate keys by `kid` without code changes.

## Verifying

Two supported helpers — both reject bad signatures, wrong issuers, and
expired tokens:

```ts
// From @kyoka-js/kyoka, against a JWKS document or URL:
import { verify } from "@kyoka-js/kyoka";

const claims = await verify(token, {
  jwksUrl: "https://your-app.example/api/kyoka/v1/jwks",
  issuer: "https://your-app.example/api/kyoka",
});
// { sub: "sub_…", feature: "export.png", allowed: true, plan: "free",
//   reason: "plan:free", limit: 5, iss: "…", iat: …, exp: … }
```

```ts
// From @kyoka-js/client, against its instance's JWKS endpoint:
import { createClient } from "@kyoka-js/client";

const client = createClient({ baseUrl: "https://your-app.example/api/kyoka" });
const claims = await client.verify(token, "https://your-app.example/api/kyoka");
```

`verify` also accepts a pre-fetched `{ jwks }` document or a `publicKey`
PEM. JWKS endpoints are public — verification never needs an API key.

## Lifetimes: snapshot TTL vs billing dates

A token's `exp` (default 1 hour) bounds how long *this snapshot* may be
trusted. It is independent of billing period/grace dates: entitlement
itself (status → effective plan, rule expiry) is evaluated fresh at each
`check`. So a token minted during `grace` keeps verifying until its own
`exp` even if the grace window ends sooner — re-check (`can()`) when you
need a current judgment rather than a cached one, and keep TTLs short
where entitlement can change quickly.

## Token-less mode

If `issuer` or `privateKey` is omitted, `check` still returns the full
JSON judgment but omits `token` and `expiresAt`, and the JWKS endpoint
responds `503 jwks_not_configured`. That is a fully supported embed
shape — many same-process embeds never mint tokens at all.

For browser delivery, Kyoka ships an `setEntitlementCookie` helper that
writes the token as an `HttpOnly` `kyoka_entitlement` cookie
(`Secure` + `SameSite=Lax` by default). UI booleans derived from a token
are soft signals only; enforcement belongs on your server/BFF. Rule
shapes and expiry behavior are normative in
[API_CONTRACT.md](https://github.com/sudoR3D/kyoka/blob/main/API_CONTRACT.md)
("JWT claims") in the OSS repo.

## Try it

```ts
const result = await entitlements.api.check({
  subject: "user_ada",
  feature: "export.csv",
});
const claims = await verify(result.token!, {
  jwksUrl: "http://localhost:8787/api/kyoka/v1/jwks",
  issuer: "http://localhost:8787/api/kyoka",
});
// claims.allowed === result.allowed, claims.sub === result.subjectId
```

Full walkthrough: [Embed quickstart](/guides/embed/).
