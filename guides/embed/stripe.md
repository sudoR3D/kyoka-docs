---
title: Stripe plugin
description: '@kyoka-js/stripe — webhook setup, saasUserId/kyokaSubjectId metadata, priceIdToPlan, and the subscription lifecycle mapping.'
---

# Stripe plugin

`@kyoka-js/stripe` turns Stripe webhooks into normalized billing events
and applies them through the core — idempotency included. It verifies
signatures, maps lifecycle events, and exposes one route:
`POST /webhooks/stripe` on your Kyoka mount (by default
`POST /api/kyoka/webhooks/stripe`). Checkout UI, portals, and tax stay
yours; the plugin is ingress only.

## Setup

```bash
bun add @kyoka-js/stripe
# or: npm install @kyoka-js/stripe
```

```ts
import { kyoka } from "@kyoka-js/kyoka";
import { stripe } from "@kyoka-js/stripe";

const entitlements = kyoka({
  database,
  planStore: "config",
  defaultPlan: "free",
  plans: { /* … */ },
  plugins: [
    stripe({
      webhookSecret: process.env.STRIPE_WEBHOOK_SECRET!,
      priceIdToPlan: { price_proMonthly: "pro", price_teamMonthly: "team" },
      // metadataSubjectKey: "saasUserId",       // default
      // metadataSubjectIdKey: "kyokaSubjectId", // default
      // graceDays: 3,                           // default
    }),
  ],
});
```

Point a Stripe webhook endpoint at your mount's
`/webhooks/stripe` path and subscribe it to the events in the mapping
table below. Raw-body signature verification runs in the plugin —
forward the request body unparsed (mounting Kyoka as shown in the
[quickstart](/guides/embed/) does this for you).

## Metadata: linking Stripe events to subjects

The plugin builds aliases from two metadata keys (both configurable):

| Metadata key (default)   | Becomes                                   |
|--------------------------|-------------------------------------------|
| `saasUserId`             | alias `{ kind: "auth", value: <value> }`  |
| `kyokaSubjectId`         | `subjectId` target — only if it starts with `sub_` |

Plus the Stripe customer id, always linked as
`{ kind: "stripe", value: "cus_…" }`. For subscription events the
metadata is read from the **subscription** object, for payment failures
from the **invoice**, and for checkout from the **session** — so put
`saasUserId` on both the Checkout Session and the subscription
(`subscription_data.metadata`) when you create them:

```ts
// At checkout creation:
metadata: { saasUserId: user.id }, // or: kyokaSubjectId: subjectIdFromEnsure
subscription_data: { metadata: { saasUserId: user.id } },
```

Two linking styles:

- **`saasUserId`** — the event resolves/creates the subject by alias and
  links the `stripe:cus_…` alias alongside. Use when your app user id is
  the natural key.
- **`kyokaSubjectId: "sub_…"`** — the event targets that exact subject
  (aliases then optional; the customer alias is still linked). Use when
  you have already ensured the subject and stored its `sub_…` id.

An event with neither aliases nor a valid `subjectId` is ignored
(`{ received: true, ignored: true }`), as are unhandled event types.

## `priceIdToPlan`

Plan slugs come from the subscription's **first item price** looked up in
your map:

```ts
priceIdToPlan: { price_1abc: "pro" }
```

If the price isn't in the map, the mapped event carries no `plan` —
existing subjects keep their current plan slug and brand-new subjects
start on your `defaultPlan`. Map every sellable price (including every
billing interval) or the upgrade silently won't apply. Canceled
subscriptions are the exception: they always map to plan `free`
regardless of the map.

## Lifecycle mapping

| Stripe event                            | Mapped to                                                                 |
|-----------------------------------------|---------------------------------------------------------------------------|
| `customer.subscription.created/updated` | Status per subscription state below; plan from `priceIdToPlan`          |
| `customer.subscription.deleted`         | `plan: "free"`, `status: "free"`, period/grace dates cleared            |
| `invoice.payment_failed`                | `status: "grace"`, `graceEndsAt` = now + `graceDays` (default 3 days)   |
| `checkout.session.completed`            | Linking-only: aliases/`subjectId`, **no `status`**, no plan             |
| anything else                           | Ignored (`{ received: true, ignored: true, type }`)                     |

Subscription states map as follows (from the plugin's mapper):

| Stripe subscription state | Kyoka status                              |
|---------------------------|-------------------------------------------|
| `trialing`                | `trial` (period end = `trial_end`)        |
| `active`                  | `active`, `periodEndsAt: null`            |
| `active` + `cancel_at_period_end` | `canceling`, `periodEndsAt` = current period end |
| `past_due` / `unpaid`     | `past_due`                                |
| `canceled` / `incomplete_expired` | `free` (and plan forced to `free`)  |
| other states (e.g. `incomplete`, `paused`) | `free` — fails closed; never grants paid access on an unrecognized state |

Remember status only *selects* the effective plan
([Rules, status, and caps](/concepts/rules-and-status)): a
`grace` subject with a future `graceEndsAt` is still judged against its
paid plan, and `past_due` subjects fall back to the default plan unless
a direct/force rule applies. A `checkout.session.completed` event only
links identities and sends no `status` — the entitlement upgrade arrives
with the subscription events that follow it, and an out-of-order checkout
delivery can never downgrade an already-active subscriber.

## Responses and errors

Successful deliveries return
`{ received: true, type, applied, duplicate, subjectId, created }`
where `duplicate: true` means Stripe redelivered an `event.id` that was
already applied (core idempotency, source `stripe`). Missing signature
header → `400 missing_signature`; bad signature →
`400 invalid_signature`. Unknown plans or catalog violations reject in
`applyBillingEvent` (`InvalidInputError`) and the delivery fails — if
you map a price to a plan slug that doesn't exist in your
`config`/`database` store, deliveries fail (and Stripe retries) until
the plan exists.

The mapper is also exported (`mapStripeEvent`) if you want to inspect or
reuse the normalization without the webhook route. Normative plugin
contract: [PLUGINS.md](https://github.com/sudoR3D/kyoka/blob/main/PLUGINS.md)
and [`packages/stripe/README.md`](https://github.com/sudoR3D/kyoka/blob/main/packages/stripe/README.md)
in the OSS repo.
