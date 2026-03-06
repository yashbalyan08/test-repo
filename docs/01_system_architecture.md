# System Architecture

## 2.1 High-Level Overview

The system is composed of **four independent layers** that communicate through well-defined contracts:

```
┌────────────────────────────────────────────────────────┐
│                   Frontend (Dumb Renderer)              │
│  Receives render contract. No business logic inside.   │
└────────────────────────┬───────────────────────────────┘
                         │ HTTP Request (slug + locale)
┌────────────────────────▼───────────────────────────────┐
│              Resolution API (Backend)                   │
│  Orchestrates flag eval → visibility → data fetch       │
└──────┬──────────────────┬──────────────────────────────┘
       │                  │
┌──────▼──────┐   ┌───────▼────────────┐
│ Feature Flag │   │  Widget / Blueprint │
│   Store      │   │    Database (DB)    │
└─────────────┘   └────────────────────┘
```

---

## 2.2 Request Lifecycle

When a frontend requests a page, the following **pure-function pipeline** executes:

| Step | Action                                                                           |
| ---- | -------------------------------------------------------------------------------- |
| 1    | Frontend requests page by **slug + locale**                                      |
| 2    | API fetches the **page shell** (tree structure only — no widget data yet)        |
| 3    | All **feature flag keys** referenced in the tree are collected in a single batch |
| 4    | Flags are **evaluated** against the user context using consistent hashing        |
| 5    | **Visibility rules** (schedule, device, audience) applied to surviving nodes     |
| 6    | Widget **instance IDs** for surviving nodes are collected                        |
| 7    | Widget **data** is batch-fetched only for surviving nodes                        |
| 8    | **Blueprints** are batch-fetched for all widget types in the resolved tree       |
| 9    | **Render contract** is assembled and returned                                    |

> **Key insight:** Steps 3–5 run entirely on the tree structure before any widget data is loaded. You never pay the DB cost for hidden content. On a page with 20 widgets where a flag hides 8, you fetch data for exactly 12.

---

## 2.3 Component Tier System

The system supports **three tiers** of widget implementation, giving teams a full spectrum from zero-code to full engineering control:

| Tier                 | Who Creates It     | Code Required? | Redeploy?         | Mechanism                      |
| -------------------- | ------------------ | -------------- | ----------------- | ------------------------------ |
| **Tier 1 — Static**  | Platform engineers | Yes            | Yes (intentional) | React component in bundle      |
| **Tier 2 — Dynamic** | Content editors    | No             | No                | JSON schema + generic renderer |
| **Tier 3 — Remote**  | Product engineers  | Yes            | No                | Lazy-loaded ESM module via CDN |

### Tier Details

**Tier 1 — Static**

- Highest performance; part of the build bundle
- Best for core, stable widgets (hero, nav, footer)
- Requires a frontend deploy to add/update

**Tier 2 — Dynamic**

- No code; defined entirely through the CMS admin UI
- Schema-driven rendering (generic renderer consumes FieldSchema)
- Immediately available after creation

**Tier 3 — Remote**

- Custom React components hosted on CDN as ES Modules
- Loaded on demand via `import()` (lazy)
- Rollback = update the `url` field to a previous version URL

---

## Related Documents

- [`00_overview.md`](./00_overview.md) — Executive overview
- [`02_data_model.md`](./02_data_model.md) — WidgetBlueprint & tree data structures
- [`03_feature_flagging.md`](./03_feature_flagging.md) — Flag evaluation details
