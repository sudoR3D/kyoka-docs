# Kyoka Docs

Public documentation content for **Kyoka** — the TypeScript entitlements
library (`@kyoka-js/kyoka`) and Kyoka Cloud (hosted).

This repository contains **markdown only** — no build code. The site is
built by the private `kyoka-site` repo (Astro Starlight), which pulls this
content at build time.

## Structure

```text
concepts/        Core concepts: subjects, aliases, plans, feature catalog, rules, status
guides/embed/    OSS embed library guides (quickstart, billing events, Stripe, catalog seeding)
guides/cloud/    Kyoka Cloud guides (signup, tenants, console, webhooks)
reference/       API reference, error codes, changelog pointers
```

## Writing

- Plain markdown. Pages under `concepts/`, `guides/`, and `reference/` must
  start with frontmatter:

  ```md
  ---
  title: Page title
  description: One-line summary.
  ---
  ```

- Normative contracts live in the OSS repo (`sudoR3D/kyoka`:
  `API_CONTRACT.md`, `DOMAIN.md`, `SCHEMA.md`, `STATE_MACHINE.md`). If a
  guide and a contract disagree, the contract wins — link to it.
- Internal/hosted-only documentation stays in the private cloud repo and
  must never be copied here.

## License

MIT — see [LICENSE](./LICENSE).
