# Database Schema

## 7.1 Core Tables

### `widget_blueprints`

| Column            | Type & Notes                                         |
| ----------------- | ---------------------------------------------------- | --------- | ----------------- |
| `type`            | `VARCHAR PRIMARY KEY` — e.g. `'hero'`, `'card_grid'` |
| `version`         | `VARCHAR NOT NULL` — semver string                   |
| `schema`          | `JSONB NOT NULL` — `FieldSchema[]` array             |
| `render_strategy` | `JSONB NOT NULL` — `{ kind: 'static'                 | 'dynamic' | 'remote', url? }` |
| `permissions`     | `TEXT[]` — role strings                              |

---

### `pages`

| Column         | Type & Notes                                                       |
| -------------- | ------------------------------------------------------------------ |
| `id`           | `UUID PRIMARY KEY`                                                 |
| `slug`         | `VARCHAR UNIQUE NOT NULL`                                          |
| `locale`       | `VARCHAR NOT NULL` — e.g. `'en-US'`                                |
| `root_node`    | `JSONB NOT NULL` — full widget tree structure (**no widget data**) |
| `published_at` | `TIMESTAMP` — `null` means draft                                   |
| `version`      | `INT DEFAULT 1` — optimistic locking                               |

---

### `widget_instances`

| Column           | Type & Notes                                       |
| ---------------- | -------------------------------------------------- |
| `instance_id`    | `UUID PRIMARY KEY`                                 |
| `page_id`        | `UUID REFERENCES pages(id)`                        |
| `blueprint_type` | `VARCHAR REFERENCES widget_blueprints(type)`       |
| `data`           | `JSONB NOT NULL` — flat, serializable field values |
| `updated_at`     | `TIMESTAMP`                                        |

---

### `feature_flags`

| Column            | Type & Notes                                         |
| ----------------- | ---------------------------------------------------- |
| `key`             | `VARCHAR PRIMARY KEY`                                |
| `type`            | `VARCHAR NOT NULL` — `'boolean'` or `'multivariate'` |
| `rules`           | `JSONB NOT NULL` — `FlagRule[]` array                |
| `default_variant` | `VARCHAR NOT NULL`                                   |
| `enabled`         | `BOOLEAN DEFAULT true` — master kill-switch          |

---

## 7.2 Key Design Decisions

### Page Composition as JSONB

The page composition tree is stored as a **single JSONB column** (`root_node`). Widget data is stored separately per instance. This means:

- Page restructuring (drag-drop reorder) requires **no data migration**
- The page row stays small and fast to fetch (only `instanceId`s + structural metadata, not actual content)

### Blueprint Versioning is Additive

New versions are **new rows**. Old instances keep working with their pinned version. Migration is a background job, not a deploy requirement.

### Critical Indexes

```sql
-- Batch fetch performance is critical at scale
CREATE INDEX ON widget_instances(page_id);
CREATE INDEX ON feature_flags(key);
```

### Root Node Structure

```jsonc
// pages.root_node stores only instanceIds + structure, NOT widget data
{
  "instanceId": "root-001",
  "blueprintType": "section",
  "children": [
    {
      "instanceId": "node-002",
      "blueprintType": "hero",
      "featureFlag": { "flagKey": "hero_v2", "passVariant": "treatment" },
      "children": [],
    },
  ],
}
```

---

## Related Documents

- [`02_data_model.md`](./02_data_model.md) — Logical data model (before DB mapping)
- [`08_performance.md`](./08_performance.md) — Why batch queries and indexes matter
