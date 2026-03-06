# CMS Architecture — Executive Overview

## What Is This System?

A **Widget-Based Headless CMS** with Dynamic Component Registration & Feature Flagging.

The system enables:

- **Non-engineers** to compose pages visually from reusable components (widgets)
- **Engineers** to ship new widget types with zero downtime
- **Product teams** to control feature rollouts via a built-in flagging engine

All of this is achieved without coupling the content layer to any specific frontend.

---

## Core Design Principles

| Principle                                  | Description                                                                       |
| ------------------------------------------ | --------------------------------------------------------------------------------- |
| **Widget definitions are data, not code**  | Stored in the database, not in the frontend bundle                                |
| **Pure resolution pipeline**               | Same inputs always produce the same render contract                               |
| **Feature flags are first-class citizens** | Evaluated server-side before any data is fetched                                  |
| **Open extension points**                  | Widget types, layout templates, flag rules are all additive — no breaking changes |
| **Dumb frontend**                          | The frontend never contains business logic, flag evaluation, or visibility rules  |

---

## System Summary

> **Architecture in one sentence:**
> A page is a flag-aware, schema-validated tree of versioned widget instances that resolves server-side into a clean render contract — enabling any frontend to render anything, for any audience, without ever containing business logic.

---

## Key Stakeholders & Their Benefits

| Stakeholder        | Benefit                                                                 |
| ------------------ | ----------------------------------------------------------------------- |
| Content Editors    | Visual page composition without code                                    |
| Frontend Engineers | Receive a clean, pre-resolved render contract                           |
| Platform Engineers | Define widget types once; ship new ones without risk                    |
| Product Managers   | A/B test at the component level; roll out features progressively        |
| DevOps             | No redeploys needed for new dynamic/remote widget types or flag changes |

---

## Related Documents

- [`01_system_architecture.md`](./01_system_architecture.md) — Layers, request lifecycle, component tiers
- [`02_data_model.md`](./02_data_model.md) — WidgetBlueprint, WidgetNode schemas
- [`03_feature_flagging.md`](./03_feature_flagging.md) — Flag evaluation algorithm
- [`04_visibility_rules.md`](./04_visibility_rules.md) — Temporal, device, audience rules
- [`05_render_contract.md`](./05_render_contract.md) — API response contract
- [`06_database_schema.md`](./06_database_schema.md) — DB tables & design decisions
- [`07_extension_points.md`](./07_extension_points.md) — How to extend the system
- [`08_performance.md`](./08_performance.md) — Batch strategy, caching, pruning
- [`TASKS.md`](./TASKS.md) — Full implementation task breakdown
