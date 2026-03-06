# CMS Implementation Task Breakdown

> This document breaks down the Widget-Based Headless CMS into small, actionable engineering tasks.  
> Grouped by module/phase. Each task is scoped to ~0.5–2 days of work.

---

## Phase 1 — Project Setup & Infrastructure

### 1.1 Repository & Environment

- [ ] Initialize monorepo (or separate backend/frontend repos)
- [ ] Set up TypeScript config (`tsconfig.json`) with strict mode
- [ ] Configure ESLint + Prettier
- [ ] Set up environment variable management (`.env`, secret manager)
- [ ] Create Docker Compose with Postgres + Redis services

### 1.2 Database Setup

- [ ] Choose ORM (Prisma / Drizzle / TypeORM) and install
- [ ] Write migration: create `widget_blueprints` table
- [ ] Write migration: create `pages` table
- [ ] Write migration: create `widget_instances` table
- [ ] Write migration: create `feature_flags` table
- [ ] Add index on `widget_instances(page_id)`
- [ ] Add index on `feature_flags(key)`
- [ ] Write seed script with sample data (1 page, 3 widget types, 1 flag)

---

## Phase 2 — Core Data Layer

### 2.1 Widget Blueprint Repository

- [ ] `getBlueprint(type: string, version?: string)` — fetch single blueprint
- [ ] `batchGetBlueprints(types: string[])` — batch fetch blueprints
- [ ] `createBlueprint(input: WidgetBlueprintInput)` — insert new row
- [ ] `listBlueprints()` — list all with optional filters (type, renderStrategy)
- [ ] Unit tests for blueprint repository

### 2.2 Pages Repository

- [ ] `getPageBySlug(slug: string, locale: string)` — fetch page shell
- [ ] `createPage(input: PageInput)` — create draft page
- [ ] `publishPage(pageId: string)` — set `published_at`
- [ ] `updatePageTree(pageId: string, rootNode: WidgetNode)` — update composition tree
- [ ] Optimistic locking on `pages.version`
- [ ] Unit tests for pages repository

### 2.3 Widget Instances Repository

- [ ] `getWidgetInstance(instanceId: string)` — fetch single instance
- [ ] `batchGetWidgetInstances(instanceIds: string[])` — batch fetch (core perf method)
- [ ] `upsertWidgetInstance(input: WidgetInstanceInput)` — create or update
- [ ] `deleteWidgetInstance(instanceId: string)` — remove instance
- [ ] Unit tests for widget instances repository

### 2.4 Feature Flags Repository

- [ ] `getFlag(key: string)` — fetch flag definition
- [ ] `batchGetFlags(keys: string[])` — batch fetch flags
- [ ] `createFlag(input: FlagInput)` — create flag
- [ ] `updateFlag(key: string, input: Partial<FlagInput>)` — update rules/state
- [ ] `enableFlag(key: string)` / `disableFlag(key: string)` — master kill-switch
- [ ] Unit tests for flags repository

---

## Phase 3 — Feature Flag Engine

### 3.1 Condition Evaluator

- [ ] Implement `evaluateCondition(condition: Condition, traits: Record<string, unknown>): boolean`
- [ ] Operator: `eq` — equality check
- [ ] Operator: `in` — array membership
- [ ] Operator: `gt` — numeric greater-than
- [ ] Operator: `lt` — numeric less-than
- [ ] Operator: `contains` — string contains
- [ ] Operator: `regex` — regex match
- [ ] Unit tests for each operator (happy path + edge cases)

### 3.2 Rollout Hashing

- [ ] Implement deterministic hash function: `deterministicHash(input: string): number`
- [ ] Implement `isInRollout(userId: string, flagKey: string, percentage: number): boolean`
- [ ] Ensure anonymous users fall back to `sessionId`
- [ ] Unit tests: same user always gets same bucket; distribution is ~uniform

### 3.3 Flag Evaluator

- [ ] Implement `evaluateFlag(flag: FlagDefinition, userContext: UserContext): string`
- [ ] Support QA overrides from `userContext.overrides`
- [ ] Walk rules in order; apply conditions + rollout
- [ ] Return `flag.defaultVariant` when no rule matches
- [ ] Return `defaultVariant` when `flag.enabled === false`
- [ ] Integration tests: end-to-end flag scenarios (boolean on/off, multivariate, rollout)

---

## Phase 4 — Tree Resolution Engine

### 4.1 Visibility Rule Evaluators

- [ ] `evaluateScheduleRule(rule: ScheduleRule, now: Date): boolean`
- [ ] `evaluateDeviceRule(rule: DeviceRule, device: string): boolean`
- [ ] `evaluateAudienceRule(rule: AudienceRule, traits: Record<string, unknown>): boolean`
- [ ] `evaluateLocaleRule(rule: LocaleRule, locale: string): boolean`
- [ ] `evaluateVisibilityRules(rules: VisibilityRule[], context: RequestContext): boolean` (AND logic)
- [ ] Unit tests for each evaluator

### 4.2 Tree Walker

- [ ] Implement `resolveWidgetTree(rootNode: WidgetNode, context: ResolveContext): WidgetNode[]`
- [ ] Depth-first traversal
- [ ] Flag gate check per node (include / fallback / prune)
- [ ] Visibility rule check on surviving nodes
- [ ] Return flat list of surviving `WidgetNode`s with their `instanceId`s
- [ ] Test: flag hides 8 of 20 nodes → exactly 12 returned
- [ ] Test: visibility rule prunes device-specific nodes correctly
- [ ] Test: fallback node substitution works correctly

### 4.3 Resolution Pipeline Orchestrator

- [ ] Implement `resolvePage(slug: string, locale: string, userContext: UserContext): RenderContract`
- [ ] Step 1: fetch page shell from DB
- [ ] Step 2: collect all flag keys from tree (single pass)
- [ ] Step 3: batch fetch flags
- [ ] Step 4: run `resolveWidgetTree` → surviving nodes
- [ ] Step 5: batch fetch widget instance data
- [ ] Step 6: batch fetch blueprints
- [ ] Step 7: assemble and return `RenderContract`
- [ ] Integration tests: full pipeline with mocked DB

---

## Phase 5 — API Layer

### 5.1 Page Resolution Endpoint

- [ ] `GET /api/v1/pages/:slug` — accepts `locale` query param + user context headers
- [ ] Parse and validate request; build `UserContext` from headers/session
- [ ] Call resolution pipeline; return `RenderContract` as JSON
- [ ] Set `Cache-Control: max-age=<ttl>` for public pages
- [ ] Return `Cache-Control: no-store` for personalized pages (`ttl: 0`)
- [ ] Error handling: 404 for draft/non-existent pages

### 5.2 Widget Blueprint Endpoints (CMS Admin)

- [ ] `GET /admin/blueprints` — list all blueprints
- [ ] `GET /admin/blueprints/:type` — get blueprint by type
- [ ] `POST /admin/blueprints` — create new blueprint (Tier 1/3 via API, Tier 2 via UI)
- [ ] Input validation (schema, renderStrategy, permissions)

### 5.3 Page Management Endpoints (CMS Admin)

- [ ] `GET /admin/pages` — list pages (slug, locale, published status)
- [ ] `GET /admin/pages/:id` — get full page with tree
- [ ] `POST /admin/pages` — create draft page
- [ ] `PUT /admin/pages/:id/tree` — update page composition tree
- [ ] `POST /admin/pages/:id/publish` — publish page
- [ ] Optimistic locking: reject updates with stale `version`

### 5.4 Widget Instance Endpoints (CMS Admin)

- [ ] `GET /admin/pages/:pageId/instances/:instanceId` — get widget data
- [ ] `PUT /admin/pages/:pageId/instances/:instanceId` — upsert widget data
- [ ] `DELETE /admin/pages/:pageId/instances/:instanceId` — remove widget instance

### 5.5 Feature Flag Endpoints (CMS Admin)

- [ ] `GET /admin/flags` — list all flags
- [ ] `GET /admin/flags/:key` — get flag
- [ ] `POST /admin/flags` — create flag
- [ ] `PUT /admin/flags/:key` — update flag rules/rollout
- [ ] `PATCH /admin/flags/:key/enable` — enable flag
- [ ] `PATCH /admin/flags/:key/disable` — disable flag (kill-switch)

---

## Phase 6 — Frontend Renderer

### 6.1 Widget Registry

- [ ] Create `widgetRegistry` map: `Record<string, React.ComponentType<WidgetProps>>`
- [ ] Register all Tier 1 (static) widgets
- [ ] Implement `getWidget(blueprintType: string)` lookup with fallback to unknown widget

### 6.2 Dynamic Widget Renderer (Tier 2)

- [ ] Implement `DynamicWidgetRenderer` — schema-driven renderer for `renderStrategy: dynamic`
- [ ] Parse `blueprint.schema` and render appropriate field types
- [ ] Support: `text`, `richtext`, `image`, `url`, `boolean`, `number`, `list`, `reference`

### 6.3 Remote Widget Loader (Tier 3)

- [ ] Implement `RemoteWidgetLoader` — lazy-loads ESM module from `renderStrategy.url`
- [ ] In-memory cache by URL (avoid re-fetching on every render)
- [ ] Error boundary for failed remote loads (fallback to placeholder)

### 6.4 Page Renderer

- [ ] Fetch render contract from API: `GET /api/v1/pages/:slug`
- [ ] Reconstruct tree from flat `tree` array using `parentId` references
- [ ] Render each node using registry: Tier 1 widget / `DynamicWidgetRenderer` / `RemoteWidgetLoader`
- [ ] Support slot-based layout (multi-zone parent widgets)

### 6.5 SEO & Meta

- [ ] Apply `meta.title`, `meta.description`, `meta.canonical` from render contract
- [ ] Set Open Graph tags (`og:image`, `og:title`, etc.)

---

## Phase 7 — CMS Admin UI

### 7.1 Page Composer UI

- [ ] Page list view (slug, locale, draft/published status)
- [ ] Page detail view with widget tree
- [ ] Drag-and-drop widget reorder (updates `root_node` JSONB via API)
- [ ] Add widget dialog: select blueprint type, fills slot

### 7.2 Widget Data Editor

- [ ] Per-widget data form, auto-generated from `blueprint.schema`
- [ ] Field components: text input, richtext editor, image uploader, URL, boolean toggle, number input, list editor

### 7.3 Blueprint Manager

- [ ] List all widget blueprint types
- [ ] "Create Widget Type" flow (Tier 2: no-code, schema builder)
- [ ] Form: add fields (name, type, required), select layout template

### 7.4 Feature Flag Manager

- [ ] Flag list view (key, type, enabled status)
- [ ] Flag detail: edit rules, conditions, rollout percentage
- [ ] One-click enable/disable (kill-switch button)
- [ ] Rule builder UI (condition rows with operator dropdowns)

---

## Phase 8 — Testing & QA

### 8.1 Unit Tests

- [ ] Condition evaluator — all 6 operators
- [ ] Rollout hashing — determinism + distribution
- [ ] Flag evaluator — all code paths
- [ ] Visibility rule evaluators — all 4 types
- [ ] Tree walker — pruning, fallback, traversal

### 8.2 Integration Tests

- [ ] Full resolution pipeline (end-to-end with real DB)
- [ ] Flag evaluation with real flag fixtures
- [ ] Visibility rules on real tree fixtures

### 8.3 API Tests

- [ ] Page resolution endpoint happy paths (public, personalized, localized)
- [ ] Edge cases: 404, draft page, invalid slug
- [ ] Admin CRUD endpoints for blueprints, pages, flags

### 8.4 Performance Tests

- [ ] Benchmark: page with 20 widgets, 10 flags, 5 visibility rules
- [ ] Verify exactly 3 DB/store calls per resolution
- [ ] Load test: 1000 concurrent requests for same public page (CDN cache hit rate)

---

## Phase 9 — Observability & Deployment

### 9.1 Logging & Metrics

- [ ] Structured logging for each resolution pipeline step (duration, node count, pruned count)
- [ ] Metrics: `flag_evaluations_total`, `nodes_pruned_total`, `resolution_duration_ms`
- [ ] Alert: resolution time > 200ms p95

### 9.2 Caching Infrastructure

- [ ] Redis for flag variant cache (request-scoped → short TTL)
- [ ] CDN configuration for public page render contracts
- [ ] Blueprint in-memory cache (immutable by version; never expires)

### 9.3 Deployment

- [ ] Dockerfile for backend API service
- [ ] Dockerfile for CMS admin UI
- [ ] GitHub Actions CI pipeline (lint → type-check → test → build)
- [ ] DB migration step in CI/CD before API deploy
- [ ] Environment config for staging + production

---

## Quick Reference — Priority Order

| Phase                       | Priority    | Effort |
| --------------------------- | ----------- | ------ |
| Phase 1 — Setup             | 🔴 Critical | Small  |
| Phase 2 — Data Layer        | 🔴 Critical | Medium |
| Phase 3 — Flag Engine       | 🔴 Critical | Medium |
| Phase 4 — Tree Resolution   | 🔴 Critical | Large  |
| Phase 5 — API Layer         | 🔴 Critical | Medium |
| Phase 6 — Frontend Renderer | 🟡 High     | Large  |
| Phase 7 — Admin UI          | 🟡 High     | Large  |
| Phase 8 — Testing           | 🟡 High     | Medium |
| Phase 9 — Observability     | 🟢 Normal   | Medium |
