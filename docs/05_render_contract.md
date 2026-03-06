# Render Contract

## 6.1 Contract Structure

The **Render Contract** is the API response delivered to the frontend. It is a flat, serializable JSON payload containing everything the frontend needs — and nothing it doesn't.

- Flags are **pre-resolved**
- The tree contains **only nodes that should render**
- The frontend never sees flag keys, rules, or variants

### RenderContract Fields

| Field        | Description                                                                        |
| ------------ | ---------------------------------------------------------------------------------- |
| `pageId`     | Unique page identifier                                                             |
| `locale`     | Active locale for this response                                                    |
| `meta`       | SEO and social metadata: title, description, og:image, canonical URL               |
| `tree`       | Flat array of `ResolvedNode` objects with `parentId` references for tree traversal |
| `blueprints` | Map of `blueprintType → WidgetBlueprint`. Lookup table for the renderer            |
| `flags`      | Map of `flagKey → resolvedVariant`. **For client-side analytics and logging only** |
| `ttl`        | Cache TTL in seconds. Set to `0` for personalized pages, higher for public pages   |

---

## 6.2 ResolvedNode

Nodes in the render contract are **flattened** from the tree structure. Parent-child relationships are preserved via `parentId` and `slot` references. There are **no feature flag references** in `ResolvedNode` — they were consumed during resolution.

### ResolvedNode Fields

| Field           | Description                                                             |
| --------------- | ----------------------------------------------------------------------- |
| `instanceId`    | UUID identifying this widget placement                                  |
| `parentId`      | UUID of parent node, or `null` for root nodes                           |
| `slot`          | Named slot string if the parent has multiple content zones, else `null` |
| `blueprintType` | String key into the `blueprints` lookup map                             |
| `data`          | Hydrated, validated field values ready for the renderer to consume      |

---

## Example Render Contract (Simplified)

```json
{
  "pageId": "page-abc-123",
  "locale": "en-US",
  "meta": {
    "title": "Home Page",
    "description": "Welcome to our site",
    "canonical": "https://example.com/"
  },
  "tree": [
    {
      "instanceId": "node-001",
      "parentId": null,
      "slot": null,
      "blueprintType": "hero",
      "data": { "headline": "Hello World", "ctaLabel": "Get Started", "ctaUrl": "/start" }
    },
    {
      "instanceId": "node-002",
      "parentId": "node-001",
      "slot": "footer",
      "blueprintType": "card_grid",
      "data": { "columns": 3, "items": [...] }
    }
  ],
  "blueprints": {
    "hero": { "type": "hero", "version": "2.1.0", "renderStrategy": { "kind": "static" }, ... },
    "card_grid": { "type": "card_grid", "version": "1.0.0", "renderStrategy": { "kind": "dynamic" }, ... }
  },
  "flags": {
    "hero_v2": "control"
  },
  "ttl": 3600
}
```

---

## Caching Implications

| Page Type                         | TTL               | Caching Layer                                  |
| --------------------------------- | ----------------- | ---------------------------------------------- |
| Public pages (no personalization) | High (e.g. 3600s) | CDN-cached                                     |
| Personalized pages                | `0`               | No CDN cache; vary by session/userId at origin |

---

## Related Documents

- [`03_feature_flagging.md`](./03_feature_flagging.md) — How flags are resolved before contract is built
- [`04_visibility_rules.md`](./04_visibility_rules.md) — How visibility rules prune the tree
- [`08_performance.md`](./08_performance.md) — TTL and caching strategy details
