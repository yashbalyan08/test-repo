# Visibility Rules

## Overview

Visibility rules are **orthogonal to feature flags**:

- **Feature flags** control _which variant_ renders
- **Visibility rules** control _whether_ a node renders based on temporal, contextual, or audience criteria

They are evaluated in the **same tree-resolution pass**, after flag evaluation. Any node that fails visibility rules is pruned before widget data is fetched.

---

## Rule Types

| Rule Type  | Description                                                                                                  |
| ---------- | ------------------------------------------------------------------------------------------------------------ |
| `schedule` | Node is only visible between `startsAt` and `endsAt` ISO timestamps. Used for campaigns and seasonal content |
| `device`   | Node is only visible on specified device classes: `mobile`, `tablet`, `desktop`                              |
| `audience` | Node is only visible to users matching specific trait conditions (same Condition DSL as flags)               |
| `locale`   | Node is only visible for specific locale codes: `en-US`, `de-DE`, etc.                                       |

---

## Composability

Multiple visibility rules on a single node are **AND'd together**:

> A node with a `schedule` rule AND a `device` rule only renders if **both** conditions are satisfied.

This enables precise targeting without combinatorial flag explosion.

```ts
// Example: Show a Christmas banner only on mobile during the holiday period
visibilityRules: [
  {
    type: "schedule",
    startsAt: "2025-12-20T00:00:00Z",
    endsAt: "2026-01-02T00:00:00Z",
  },
  { type: "device", devices: ["mobile"] },
];
```

---

## How Rules are Evaluated

After flag-based tree resolution:

1. Walk all **surviving nodes** (nodes that passed flag evaluation)
2. For each node, evaluate **each visibility rule**
3. If **any** rule fails → prune the node (and its children)
4. Surviving nodes proceed to batch widget data fetch

---

## Visibility Rules vs. Feature Flags — When to use which?

| Use Case                           | Use                                  |
| ---------------------------------- | ------------------------------------ |
| Show widget only to beta users     | Feature Flag (`audience` conditions) |
| Show widget only on mobile devices | Visibility Rule (`device`)           |
| Show seasonal promotion banner     | Visibility Rule (`schedule`)         |
| A/B test two hero variants         | Feature Flag (`multivariate`)        |
| Show widget only in German locale  | Visibility Rule (`locale`)           |
| Emergency kill-switch              | Feature Flag (`enabled: false`)      |

---

## Related Documents

- [`03_feature_flagging.md`](./03_feature_flagging.md) — Flag evaluation (runs before visibility rules)
- [`01_system_architecture.md`](./01_system_architecture.md) — Step 5 in the request lifecycle
