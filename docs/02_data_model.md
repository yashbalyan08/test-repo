# Data Model

## 3.1 Widget Blueprint

Every widget type in the system is described by a **`WidgetBlueprint`** — an immutable definition of its schema, rendering strategy, and access permissions. This is the contract between the backend and any frontend consumer.

### WidgetBlueprint Fields

| Field            | Description                                                                             |
| ---------------- | --------------------------------------------------------------------------------------- |
| `type`           | Unique identifier string — e.g. `'hero'`, `'card_grid'`, `'testimonial_carousel'`       |
| `version`        | Semver string. Old instances pin to specific versions; migration is explicit and opt-in |
| `schema`         | Array of `FieldSchema` objects defining all data fields the widget accepts              |
| `renderStrategy` | One of: `static` (bundle), `dynamic` (schema-driven), or `remote` (CDN ESM URL)         |
| `permissions`    | Array of role strings. Controls who can place this widget type on a page                |

### FieldSchema — Supported Types

| Type        | Use Case                                                          |
| ----------- | ----------------------------------------------------------------- |
| `text`      | Short strings — headline, label, eyebrow text                     |
| `richtext`  | HTML-safe long-form content — body copy, descriptions             |
| `image`     | Media asset reference — URL + alt text                            |
| `url`       | Link target — CTA href, external reference                        |
| `boolean`   | Toggles — show badge, enable animation, full-bleed                |
| `number`    | Numeric config — columns, min-height, overlay opacity             |
| `list`      | Repeating sub-objects — cards in a grid, testimonials in carousel |
| `reference` | Pointer to another content entity — related post, product         |

---

## 3.2 Page Composition Tree

A page is stored as a **tree of `WidgetNodes`**. The tree structure (composition) is stored separately from widget instance data, enabling page restructuring without data migrations.

### WidgetNode Fields

| Field              | Description                                                                  |
| ------------------ | ---------------------------------------------------------------------------- |
| `instanceId`       | UUID. Unique per widget placement on a page                                  |
| `blueprintType`    | FK to `WidgetBlueprint.type`                                                 |
| `blueprintVersion` | Pinned semver — locks instance to a specific schema version                  |
| `data`             | Flat, serializable key-value map of field values                             |
| `featureFlag`      | Optional `FeatureFlagRef`. If present, this node is flag-gated               |
| `visibilityRules`  | Optional array of `VisibilityRule`. Schedule, device, or audience conditions |
| `children`         | Nested `WidgetNodes`. Enables section → row → column → widget hierarchies    |
| `slot`             | Named slot identifier for parents with multiple content zones                |

### Tree Structure Example

```
Page Root
 └── Section [instanceId: A]
      ├── Row [instanceId: B]
      │    ├── HeroWidget [instanceId: C, featureFlag: "hero_v2"]
      │    └── ImageWidget [instanceId: D]
      └── Row [instanceId: E]
           └── CardGrid [instanceId: F, visibilityRules: [device: mobile]]
```

---

## Key Design Decisions

1. **Composition vs. Data separation** — The page tree stores only `instanceId`s and structural metadata. Actual widget data is stored separately per instance. Page reordering (drag-drop) requires no data migration.

2. **Blueprint versioning is additive** — New versions are new rows. Old instances keep working. Migration is a background job, not a deploy requirement.

3. **Flat data model** — `WidgetNode.data` is a flat, serializable key-value map (no nested objects). This keeps data portable across rendering strategies.

---

## Related Documents

- [`01_system_architecture.md`](./01_system_architecture.md) — How the tree is resolved
- [`06_database_schema.md`](./06_database_schema.md) — How these are stored in DB
