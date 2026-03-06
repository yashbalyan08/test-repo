# Extension Points

## 8.1 Adding a New Widget Type

New widget types can be added at any of the three tiers **without modifying existing code**.

---

### Tier 1 — Static (New Core Widget)

> Best for performance-critical, stable widgets that are part of the main product.

**Steps:**

1. Write the React component (e.g. `MyWidget.tsx`)
2. Register it in the widget registry:
   ```ts
   widgetRegistry["my_widget"] = MyWidget;
   ```
3. Insert a `WidgetBlueprint` row:
   ```sql
   INSERT INTO widget_blueprints (type, version, schema, render_strategy, permissions)
   VALUES ('my_widget', '1.0.0', '[...]', '{"kind": "static"}', '{editor}');
   ```
4. Deploy the frontend bundle

---

### Tier 2 — Dynamic (Editor-Created, Zero Code)

> Best for simple, schema-driven content blocks that content editors can manage entirely.

**Steps:**

1. Editor opens **"Create Widget Type"** in CMS admin UI
2. Fills in field definitions (text, image, richtext, etc.) and selects a layout template
3. CMS inserts a `WidgetBlueprint` row:
   ```sql
   -- render_strategy is automatically set to dynamic
   { kind: 'dynamic' }
   ```
4. Widget is **immediately available** — no code, no deploy

---

### Tier 3 — Remote (Engineer, No Redeploy)

> Best for custom widgets that need code but shouldn't block a frontend deploy.

**Steps:**

1. Engineer builds and publishes a React component as an **ESM module** to CDN
2. Insert a `WidgetBlueprint` row:
   ```sql
   INSERT INTO widget_blueprints (type, version, schema, render_strategy, permissions)
   VALUES ('my_remote_widget', '1.0.0', '[...]',
           '{"kind": "remote", "url": "https://cdn.example.com/my-widget@1.0.0.mjs"}',
           '{editor}');
   ```
3. Frontend lazy-loads and caches the module on first render
4. **Rollback** = update the URL to a previous version (e.g. `@0.9.0.mjs`)

---

## 8.2 Adding a New Flag Rule Operator

The `Condition` evaluator is an **open switch statement**. Adding a new operator requires:

1. Add the string literal to the operator union type:
   ```ts
   type Operator =
     | "eq"
     | "in"
     | "gt"
     | "lt"
     | "contains"
     | "regex"
     | "my_new_op";
   ```
2. Implement the evaluation case in the `evaluateCondition` function
3. Write tests for the new operator

**No existing conditions are affected.**

---

## 8.3 Adding a New Visibility Rule Type

Visibility rules follow the same **open-closed pattern**. Each rule type is a separate evaluator function. The `resolveWidgetTree` function dispatches to the correct evaluator by `rule.type`.

Adding a new rule type requires:

1. Define the new rule type literal:
   ```ts
   type VisibilityRuleType =
     | "schedule"
     | "device"
     | "audience"
     | "locale"
     | "my_new_rule";
   ```
2. Write a new evaluator function:
   ```ts
   function evaluateMyNewRule(rule: MyNewRule, context: RequestContext): boolean { ... }
   ```
3. Add a dispatch case in `resolveWidgetTree`:
   ```ts
   case 'my_new_rule': return evaluateMyNewRule(rule, context)
   ```
4. Write tests

**Existing rules are completely untouched.**

---

## Open-Closed Principle Summary

| Extension Point          | What to Add                     | What to Change            |
| ------------------------ | ------------------------------- | ------------------------- |
| New widget type (Tier 1) | React component + DB row        | Registry lookup (minimal) |
| New widget type (Tier 2) | Nothing (CMS UI creates it)     | Nothing                   |
| New widget type (Tier 3) | ESM module on CDN + DB row      | Nothing                   |
| New flag operator        | Union type + evaluator function | Nothing                   |
| New visibility rule type | Union type + evaluator function | Dispatch switch           |

---

## Related Documents

- [`02_data_model.md`](./02_data_model.md) — WidgetBlueprint fields used in extension
- [`06_database_schema.md`](./06_database_schema.md) — DB inserts for new widget types
