# High-Level Design — Widget-Based Headless CMS

## System Architecture Diagram

```mermaid
graph TB
    subgraph Clients["👥 Clients"]
        Browser["🌐 End-User Browser"]
        CMS_User["🛠 Content Editor / Admin"]
    end

    subgraph CDN["☁️ CDN Layer"]
        CDN_Cache["CDN Cache\n(Public Pages · TTL-driven)"]
    end

    subgraph Frontend["🖥 Frontend — Dumb Renderer"]
        PageRenderer["Page Renderer\n(Reconstructs tree from flat array)"]
        subgraph WidgetTiers["Widget Rendering Tiers"]
            Tier1["Tier 1 · Static\nReact bundle components"]
            Tier2["Tier 2 · Dynamic\nSchema-driven generic renderer"]
            Tier3["Tier 3 · Remote\nLazy-loaded ESM from CDN"]
        end
    end

    subgraph AdminUI["🗂 CMS Admin UI"]
        PageComposer["Page Composer\n(Drag & drop tree editor)"]
        WidgetEditor["Widget Data Editor\n(Auto-form from blueprint schema)"]
        BlueprintMgr["Blueprint Manager\n(Widget type registry)"]
        FlagMgr["Feature Flag Manager\n(Rules, rollout, kill-switch)"]
    end

    subgraph API["⚙️ Resolution API — Backend"]
        PublicAPI["GET /api/v1/pages/:slug\n(Public endpoint)"]
        AdminAPI["Admin REST API\n/admin/blueprints · /admin/pages\n/admin/flags · /admin/instances"]

        subgraph Pipeline["Resolution Pipeline (pure function)"]
            P1["1 · Fetch Page Shell\n(tree structure only)"]
            P2["2 · Collect Flag Keys\n(single tree pass)"]
            P3["3 · Batch Fetch Flags\n(Redis/Flag Store)"]
            P4["4 · Evaluate Flags\n(consistent hashing)"]
            P5["5 · Apply Visibility Rules\nschedule · device · audience · locale"]
            P6["6 · Collect Surviving Instance IDs"]
            P7["7 · Batch Fetch Widget Data\n(only surviving nodes)"]
            P8["8 · Batch Fetch Blueprints\n(in-memory cache)"]
            P9["9 · Assemble Render Contract\n{tree, blueprints, meta, ttl}"]
        end

        subgraph FlagEngine["Feature Flag Engine"]
            CondEval["Condition Evaluator\neq · in · gt · lt · contains · regex"]
            Rollout["Rollout Hasher\ndeterministic hash → bucket"]
            FlagEval["Flag Evaluator\nrules → variant"]
        end

        subgraph VisibilityEngine["Visibility Rule Engine"]
            ScheduleRule["Schedule Rule"]
            DeviceRule["Device Rule"]
            AudienceRule["Audience Rule"]
            LocaleRule["Locale Rule"]
        end
    end

    subgraph DataLayer["🗄 Data Layer"]
        subgraph DB["PostgreSQL Database"]
            PagesTable["pages\n(id, slug, locale, root_node JSONB,\nversion, published_at, ttl)"]
            BlueprintsTable["widget_blueprints\n(type, version, schema, renderStrategy)"]
            InstancesTable["widget_instances\n(instance_id, page_id, blueprint_type, data JSONB)"]
            FlagsTable["feature_flags\n(key, enabled, rules JSONB, defaultVariant)"]
        end
        Redis["⚡ Redis\nFlag Variant Cache\n(request-scoped · short TTL)"]
    end

    subgraph CICD["🚀 CI/CD & Infrastructure"]
        GHActions["GitHub Actions\nlint → typecheck → test → build"]
        Docker["Docker Compose\nPostgres + Redis"]
        Migrations["DB Migrations\n(run before each deploy)"]
    end

    %% ── Client → CDN / Frontend ──
    Browser -->|"slug + locale + user context"| CDN_Cache
    CDN_Cache -->|"Cache HIT · Render Contract JSON"| Browser
    CDN_Cache -->|"Cache MISS"| PublicAPI
    Browser -->|"Personalized page (no CDN)"| PublicAPI

    %% ── Frontend rendering ──
    CDN_Cache -.->|"Render Contract"| PageRenderer
    PageRenderer --> Tier1
    PageRenderer --> Tier2
    PageRenderer --> Tier3
    Tier3 -.->|"ESM import(url)"| CDN_Cache

    %% ── Admin UI → Admin API ──
    CMS_User --> PageComposer & WidgetEditor & BlueprintMgr & FlagMgr
    PageComposer & WidgetEditor & BlueprintMgr & FlagMgr --> AdminAPI

    %% ── API Internal ──
    PublicAPI --> P1
    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8 --> P9
    P9 -->|"Render Contract"| PublicAPI
    P4 --> FlagEngine
    P5 --> VisibilityEngine
    CondEval & Rollout --> FlagEval

    %% ── API → Data Layer ──
    P1 -->|"getPageBySlug"| PagesTable
    P3 -->|"batchGetFlags"| Redis
    Redis -.->|"cache miss"| FlagsTable
    P7 -->|"batchGetWidgetInstances"| InstancesTable
    P8 -->|"batchGetBlueprints (in-memory cache)"| BlueprintsTable
    AdminAPI --> PagesTable & BlueprintsTable & InstancesTable & FlagsTable

    %% ── CI/CD ──
    GHActions --> Docker
    GHActions --> Migrations
    Migrations --> DB
```

---

## Request Lifecycle Summary

| Step | Action | Notes |
|------|--------|-------|
| 1 | Browser requests `slug + locale` | Public pages hit CDN first |
| 2 | API fetches **page shell** (tree only) | No widget data yet |
| 3 | Collect all **flag keys** in one tree pass | Pure in-memory |
| 4 | **Batch fetch** flags from Redis | One store call |
| 5 | **Evaluate flags** — consistent hashing per user | In-memory; prunes nodes |
| 6 | Apply **visibility rules** — schedule, device, audience, locale | In-memory |
| 7 | **Batch fetch** widget data for surviving nodes only | One DB call |
| 8 | **Batch fetch** blueprints (in-memory cache by version) | One DB call (usually cached) |
| 9 | Assemble & return **Render Contract** | Frontend renders dumbly |

> **Key performance insight:** For a page with 20 widgets and 10 flags — only **3 DB/store calls** total, and widget data is fetched for surviving nodes only.

---

## Caching Strategy

| Layer | Strategy |
|-------|----------|
| CDN | Full Render Contract for public pages; TTL from `pages.ttl` |
| Redis | Flag variants; request-scoped, short TTL |
| In-memory | Blueprint lookups; immutable by `type+version`, never expires |
| Remote ESM | Cached in-memory by URL; busted by version suffix |
| Personalized | `ttl: 0` — no CDN, vary by `session`/`userId` |

---

## Widget Tier System

| Tier | Who Creates | Code Required | Redeploy | Mechanism |
|------|-------------|---------------|----------|-----------|
| **Tier 1 — Static** | Platform engineers | Yes | Yes | React component in bundle |
| **Tier 2 — Dynamic** | Content editors | No | No | JSON schema + generic renderer |
| **Tier 3 — Remote** | Product engineers | Yes | No | Lazy-loaded ESM via CDN |
