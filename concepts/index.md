---
title: Concepts
description: The core model — subjects, aliases, plans, the feature catalog, direct/force rules, and billing status.
---

# Concepts

Kyoka answers one question: **can this subject use this feature right now?**

Stub — full concept pages land in the documentation pass:

- Subject & aliases (`sub_…` bridged to your app's user ids)
- Plans & the seeded feature catalog
- Direct rules (billing) vs force rules (admin)
- Judgment precedence: `force → direct → effective plan → deny`
- Billing status selects the effective plan (no hard gate)
- Caps: Kyoka stores limits; your app tracks usage and passes `used`
