# Performance Considerations

## 9.1 Batch Everything

The resolution pipeline is designed around **three batch calls per request**. There are zero N+1 patterns by construction:

| Batch Call                               | Description                                    |
| ---------------------------------------- | ---------------------------------------------- |
| `flagStore.batchGet(flagKeys)`           | One call for **all flags** on the page         |
| `db.widgetData.batchGet(survivingIds)`   | One call for **all widget data** after pruning |
| `db.blueprints.batchGet(blueprintTypes)` | One call for **all blueprint lookups**         |

> Without batching, a page with 20 widgets and 10 flags would require 31 individual DB/store calls. With batching: exactly 3.

---

## 9.2 Caching Strategy

| Layer                                 | Caching Approach                                                                                                   |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Flag evaluation**                   | Cache resolved variants in a request-scoped context object. Re-used for each widget node referencing the same flag |
| **Blueprint lookups**                 | Cache **indefinitely** by `type+version`. Blueprints are immutable once versioned                                  |
| **Public pages** (no personalization) | Cache the full Render Contract at the **CDN layer**. TTL driven by `page.ttl` field                                |
| **Personalized pages**                | Set `ttl: 0`. No CDN caching. Vary by `session` or `userId` at the origin                                          |
| **Remote components**                 | Cache ESM modules **in memory** by URL. Busted by version suffix in URL                                            |

---

## 9.3 Prune Before Fetch

**The single most important performance decision:** feature flag and visibility resolution runs on the raw tree structure (pure in-memory computation) **before any database calls** for widget data.

```
Page Tree (20 widgets)
     ↓
Flag Evaluation (in-memory)  ← No DB calls here
     ↓
Visibility Rule Evaluation (in-memory) ← No DB calls here
     ↓
12 surviving widgets
     ↓
Single batch DB query for 12 widget instances  ← One DB call
```

On a page with 20 widgets where flags hide 8, you issue a batch query for **exactly 12** widget instances — not 20.

---

## 9.4 Request-Scoped Deduplication

If multiple widgets on a page reference the **same feature flag**, the flag is evaluated only once per request. The result is stored in the request-scoped context object and reused.

```ts
// Pseudocode
const evaluatedFlags = new Map<string, string>();

function getVariant(flagKey: string, userContext: UserContext): string {
  if (evaluatedFlags.has(flagKey)) return evaluatedFlags.get(flagKey)!;
  const variant = evaluateFlag(flagStore.get(flagKey), userContext);
  evaluatedFlags.set(flagKey, variant);
  return variant;
}
```

---

## 9.5 Performance Checklist

- [ ] Ensure `widget_instances(page_id)` index exists
- [ ] Ensure `feature_flags(key)` index exists
- [ ] Blueprint responses include proper `Cache-Control` headers (immutable by version)
- [ ] Public page TTLs are set appropriately in `pages.ttl`
- [ ] Remote component URLs include version suffixes for cache busting
- [ ] Personalized pages return `ttl: 0` in the render contract

---

## Related Documents

- [`01_system_architecture.md`](./01_system_architecture.md) — Request lifecycle showing where batching occurs
- [`03_feature_flagging.md`](./03_feature_flagging.md) — Flag evaluation integrated with tree resolution
- [`06_database_schema.md`](./06_database_schema.md) — Indexes and DB design decisions
