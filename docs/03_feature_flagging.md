# Feature Flagging System

## 4.1 Design Philosophy

Feature flags in this CMS are **not an afterthought — they are a first-class delivery primitive**. Every widget node in a page tree can be independently gated behind a flag, enabling:

- A/B testing at the component level
- Progressive rollouts of new widget types
- Emergency kill-switches without a redeploy

> **Critical:** Flags are always evaluated **server-side** before the render contract is assembled. The frontend receives only the resolved tree — it never sees flag keys, rules, or variants. This eliminates flicker, prevents leaking unpublished content, and keeps all business logic out of the client bundle.

---

## 4.2 Flag Evaluation Algorithm

The evaluation function is a **pure function** of `(flag, userContext) → variant`. Same inputs always produce the same output — safe to cache and easy to test.

### Evaluation Steps (in order)

1. Check for **QA override** in `userContext.overrides` — always wins, used for testing
2. Walk the flag's **rules array in declaration order** — first matching rule wins
3. For each rule, evaluate all **conditions** (AND'd together) against `userContext.traits`
4. If conditions match, apply **rollout percentage**: `hash(userId + flagKey) % 100 < rolloutPercentage`
5. If percentage check passes, return the rule's `variant`
6. If no rule matches, return `flag.defaultVariant`

### Consistent Hashing for Rollouts

```ts
bucket = deterministicHash(userId + "::" + flagKey) % 100;
if (bucket < rule.rolloutPercentage) return rule.variant;
```

The percentage rollout uses **deterministic hashing** so the same user always lands in the same bucket across requests. This prevents users from seeing different variants on page reload — a critical UX requirement.

> If no `userId` is available (anonymous), `sessionId` is used as the hash input. This ensures anonymous users also have a stable experience within a session.

---

## 4.3 Flag Structure

### FlagDefinition Fields

| Field            | Description                                                                           |
| ---------------- | ------------------------------------------------------------------------------------- |
| `key`            | Unique identifier string referenced by `WidgetNode.featureFlag.flagKey`               |
| `type`           | `boolean` (on/off) or `multivariate` (named variants)                                 |
| `rules`          | Ordered array of `FlagRule` objects. First match wins                                 |
| `defaultVariant` | Returned when no rules match. For boolean: `'off'`. For multivariate: a named variant |
| `enabled`        | Master kill-switch. When `false`, always returns `defaultVariant`                     |

### FlagRule Fields

| Field               | Description                                                               |
| ------------------- | ------------------------------------------------------------------------- |
| `conditions`        | AND'd array of `Condition` objects evaluated against `userContext.traits` |
| `variant`           | String variant to return if all conditions and rollout check pass         |
| `rolloutPercentage` | 0–100. Percentage of matched users who receive this variant               |

### Condition Operators

| Operator    | Description                                                            |
| ----------- | ---------------------------------------------------------------------- |
| `eq`        | Exact string or numeric equality                                       |
| `in`        | Value is contained in a provided array                                 |
| `gt` / `lt` | Numeric greater-than / less-than (useful for account age, spend, etc.) |
| `contains`  | String contains substring (useful for email domain targeting)          |
| `regex`     | Full regex match against a string attribute                            |

---

## 4.4 Flag-Aware Tree Resolution

The tree resolution algorithm processes each node in a **depth-first walk**. Flag evaluation and visibility rules are applied **before** any widget data is fetched.

### Resolution Algorithm

```
1. Walk widget tree depth-first
2. At each node:
   a. If no featureFlag → include node, recurse into children
   b. If featureFlag present:
      - Evaluate flag against userContext → resolvedVariant
      - If variant matches node.featureFlag.passVariant → include node, recurse
      - If variant does NOT match:
          → Check for fallbackNodeId
          → If present: substitute that node
          → If absent: prune entire subtree
3. After flag resolution, evaluate visibilityRules on all surviving nodes
4. Prune nodes that fail schedule, device, or audience checks
5. Collect instanceIds of surviving nodes for batch data fetch
```

---

## Related Documents

- [`02_data_model.md`](./02_data_model.md) — WidgetNode & FeatureFlagRef structure
- [`04_visibility_rules.md`](./04_visibility_rules.md) — Visibility rules applied after flag resolution
- [`08_performance.md`](./08_performance.md) — Why prune-before-fetch matters
