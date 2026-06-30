# Architecture

> Part of the [Book Piece showcase](../../README.md). The source code is private; this document describes how the
> application is structured.

Book Piece is a **decoupled single-page application and REST API**. The two sides are separate codebases with
their own repositories and share nothing but a JSON contract.

---

## High-level view

```mermaid
flowchart TB
    subgraph Browser
        SPA["Angular 19 SPA<br/>(standalone components)"]
    end

    subgraph Server["Apache + PHP"]
        HT[".htaccess<br/>rewrite → index.php"]
        FC["index.php<br/>front controller (CORS)"]
        RT["routes/web.php<br/>method + path router"]
        PC["ProductController"]
        UC["UserController"]
        AU["auth/login.php<br/>auth/register.php"]
        PM["models/Product.php"]
        DBH["models/Database.php<br/>(PDO factory)"]
    end

    DB[("MySQL")]

    SPA -->|HTTP/JSON| HT --> FC --> RT
    RT --> PC
    RT --> UC
    SPA -->|login / register| AU
    PC --> PM --> DBH --> DB
    UC --> DBH
    AU --> DBH
```

**Separation of concerns**

| Side | Owns | Never does |
|---|---|---|
| Angular SPA | Rendering, routing, client state, input UX | Touch SQL or business rules |
| PHP API | Data, validation, business rules, persistence | Render HTML |

---

## Frontend architecture

A standalone-component Angular application (no NgModules). Configuration lives in `app.config.ts`, which wires
the router, `HttpClient` and the shared layout.

```
src/app/
├── pages/            Routed views (one folder per screen)
│   ├── pantalla-principal   Home — top sellers, carousels
│   ├── tienda               Store / catalogue
│   ├── mi-biblioteca        Personal library (lists + reading states)
│   ├── diario               Reading journal
│   ├── social               Followers / following / search
│   ├── notificaciones       Notifications feed
│   ├── perfil               Profile, Lycons, stats
│   └── admin                Role-gated admin area
├── components/       Reusable UI & modal popups
│   ├── nav · footer
│   ├── producto-card
│   └── popup-* (product, comments, request, profile, folders, login, register…)
├── services/         AuthService · UserService · ProductService
├── guards/           AuthGuard
└── environments/     API base URLs
```

**Layering**

```mermaid
flowchart LR
    P["Pages / Components"] --> S["Services<br/>(HTTP + types)"]
    S --> H["HttpClient"]
    H -->|JSON| API["PHP REST API"]
    P -.reads.-> ST["AuthService<br/>BehaviorSubject + localStorage"]
    G["AuthGuard"] -.protects.-> P
```

- **Services** centralise every HTTP call and carry the typed contracts (`Product`, `Usuario`, `Carpeta`).
  Components never call `HttpClient` directly.
- **Session state** is a single `BehaviorSubject` in `AuthService`, hydrated from `localStorage`. Any component
  that subscribes reacts to login/logout immediately.
- **Routing** uses Angular's router; protected routes (`/perfil`, `/tienda`, `/biblioteca`, `/diario`,
  `/social`, `/notificaciones`, `/admin`) are guarded by `AuthGuard`.

---

## Backend architecture

A small, framework-free MVC-style PHP API.

```mermaid
flowchart LR
    REQ["HTTP request"] --> HT[".htaccess rewrite"]
    HT --> FC["index.php<br/>CORS · OPTIONS short-circuit"]
    FC --> RT["routes/web.php"]
    RT -->|"match method + path"| CTRL["Controller method"]
    CTRL --> MODEL["PDO query<br/>(prepared statement)"]
    MODEL --> JSON["JSON response"]
```

- **Front controller** — `index.php` sets CORS headers, answers `OPTIONS` pre-flight requests, then includes the
  router.
- **Router** — `routes/web.php` is a `switch` over the request path (with regex matches for `{id}` segments)
  combined with the HTTP method, dispatching to the right controller method.
- **Controllers** — `ProductController` (catalogue, reviews) and `UserController` (users, commerce, library,
  journal, social, notifications). They validate input and orchestrate persistence.
- **Models** — `Product` encapsulates catalogue/review queries; `Database` is a small PDO connection factory used
  across controllers and auth.
- **Auth** — `auth/login.php` and `auth/register.php` handle credentials and bcrypt hashing.

---

## Request flow — reviewing a title

A concrete example that shows where the rules live.

```mermaid
sequenceDiagram
    participant C as Component (popup-comentarios)
    participant S as ProductService
    participant R as routes/web.php
    participant K as ProductController
    participant M as Product (model)
    participant DB as MySQL

    C->>S: crearOActualizarComentario(productId, { contenido, valoracion })
    S->>R: POST /api/productos/{id}/comentarios
    R->>K: crearOActualizarComentario()
    K->>M: ownership check (must have purchased)
    M->>DB: SELECT FROM compras WHERE user & product
    alt not purchased
        M-->>K: false
        K-->>S: { success:false, "must own to review" }
    else purchased
        M->>DB: upsert review (insert or update existing)
        M-->>K: ok
        K-->>S: { success:true }
    end
    S-->>C: update review list
```

---

## Cross-cutting choices

- **Parameterised queries everywhere** — all SQL uses PDO prepared statements.
- **Server-authoritative rules** — balance checks, ownership checks and input validation run in the API, not the
  UI.
- **Stateless API surface** — each request carries the acting user's identifier; there is no server session
  affinity.
- **Environment-aware client** — API base URLs are isolated in Angular environment files.

See also: [Database](../database/DATABASE.md) · [API reference](../api/API-REFERENCE.md)
