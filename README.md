<div align="center">

# 📚 Book Piece

### A digital marketplace and reading companion for books, comics and manga.

[![Angular](https://img.shields.io/badge/Angular-19-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![RxJS](https://img.shields.io/badge/RxJS-7.8-B7178C?style=for-the-badge&logo=reactivex&logoColor=white)](https://rxjs.dev/)
[![PHP](https://img.shields.io/badge/PHP-8-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-PDO-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![REST](https://img.shields.io/badge/REST_API-025E8C?style=for-the-badge&logo=json&logoColor=white)](#api-overview)

![Status](https://img.shields.io/badge/status-completed-2ea44f?style=flat-square)
![Source](https://img.shields.io/badge/source_code-private-lightgrey?style=flat-square)
![Type](https://img.shields.io/badge/showcase-portfolio-1d3a5f?style=flat-square)

<br/>

<img src="docs/screenshots/home-logged-in.png" alt="Book Piece — home page" width="100%"/>

</div>

---

> [!NOTE]
> **This is a public showcase repository.**
> The application's source code is kept **private**. This repository exists to present the product, its
> architecture, the technologies used and the engineering behind it — without publishing the implementation.
>
> Book Piece is my **final project (Proyecto Final)** for the second year of the Spanish higher vocational
> diploma in **Web Application Development — *Desarrollo de Aplicaciones Web (DAW)***.

---

## Overview

Book Piece brings four things that usually live in separate apps into one product: a **store** to buy titles, a
**library** to organise what you own, a **journal** to track what you read, and a **social layer** to follow
other readers and review books. Purchases run on an in-app currency, **Lycons**.

It ships as **two independent applications** joined only by a JSON contract — each can be developed, deployed and
reasoned about on its own.

| Layer | What it is |
|---|---|
| **Frontend** | Angular 19 single-page app (standalone components). Owns all rendering and routing. |
| **Backend** | Dependency-free PHP REST API on MySQL. Owns all data, validation and business rules. |

---

## Screenshots

> A clean, light interface with a navy theme, card-based catalogue and modal-driven interactions.

<table>
  <tr>
    <td width="50%" align="center"><strong>Store — catalogue & filters</strong><br/>
      <img src="docs/screenshots/store.png" alt="Store catalogue with filters" width="100%"/>
    </td>
    <td width="50%" align="center"><strong>My Library — custom lists</strong><br/>
      <img src="docs/screenshots/library.png" alt="Personal library with lists" width="100%"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center"><strong>Reading journal</strong><br/>
      <img src="docs/screenshots/reading-diary.png" alt="Monthly reading journal" width="100%"/>
    </td>
    <td width="50%" align="center"><strong>Profile — Lycons & rewards</strong><br/>
      <img src="docs/screenshots/profile.png" alt="User profile with balance and rewards" width="100%"/>
    </td>
  </tr>
</table>

<details>
<summary><b>🛒 Store & purchasing</b></summary>
<br/>
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/store.png" alt="Store" width="100%"/><br/><sub>Catalogue with multi-criteria filters</sub></td>
    <td align="center"><img src="docs/screenshots/store-product-not-purchased.png" alt="Product not purchased" width="100%"/><br/><sub>Product — buy / reviews / wishlist</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/store-product-purchased.png" alt="Product purchased" width="100%"/><br/><sub>Product — already owned</sub></td>
    <td align="center"><img src="docs/screenshots/wishlist-add.png" alt="Wishlist" width="100%"/><br/><sub>Added to wishlist</sub></td>
  </tr>
</table>
</details>

<details>
<summary><b>📖 Library, journal & reviews</b></summary>
<br/>
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/library-lists.png" alt="Library lists" width="100%"/><br/><sub>Custom & ranked lists</sub></td>
    <td align="center"><img src="docs/screenshots/library-book.png" alt="Library book detail" width="100%"/><br/><sub>Owned title with reading state</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/reading-diary.png" alt="Reading diary" width="100%"/><br/><sub>Monthly reading journal</sub></td>
    <td align="center"><img src="docs/screenshots/comments.png" alt="Comments" width="100%"/><br/><sub>Ratings, reviews & likes</sub></td>
  </tr>
</table>
</details>

<details>
<summary><b>👥 Social & profile</b></summary>
<br/>
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/social-search.png" alt="Social search" width="100%"/><br/><sub>Find & follow readers</sub></td>
    <td align="center"><img src="docs/screenshots/public-profile.png" alt="Public profile" width="100%"/><br/><sub>Public profile of another user</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/profile-stats.png" alt="Profile stats" width="100%"/><br/><sub>Personal reading statistics</sub></td>
    <td align="center"><img src="docs/screenshots/notifications.png" alt="Notifications" width="100%"/><br/><sub>Notifications feed</sub></td>
  </tr>
</table>
</details>

<details>
<summary><b>🛠️ Admin & requests</b></summary>
<br/>
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/admin-products.png" alt="Admin products" width="100%"/><br/><sub>Catalogue management</sub></td>
    <td align="center"><img src="docs/screenshots/admin-users.png" alt="Admin users" width="100%"/><br/><sub>User & role management</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/admin-requests.png" alt="Admin requests" width="100%"/><br/><sub>User title requests</sub></td>
    <td align="center"><img src="docs/screenshots/request-product.png" alt="Request a title" width="100%"/><br/><sub>Request a new title</sub></td>
  </tr>
</table>
</details>

---

## Key features

<table>
<tr>
<td width="33%" valign="top">

### 🛒 Store & catalogue
- Books, comics and manga
- "Top sellers" overall and per type
- Filter by title, author, genre, year, type, reading state and rating
- Product detail modal with cover, price and rating

</td>
<td width="33%" valign="top">

### 🪙 Lycons economy
- Virtual currency for every purchase
- Buy Lycons from the profile
- **Daily reward** (random 1–6 Lycons, once every 24 h)
- Server-side balance checks on purchase

</td>
<td width="33%" valign="top">

### 📚 Personal library
- Everything you own in one place
- Custom **lists** with colours
- Optional **ranked** lists with manual ordering
- Per-title reading state: *pending · reading · read*

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 📖 Reading journal
- Month/year reading diary
- Start / finish dates per title
- Your personal rating per entry
- Feeds yearly & lifetime reading stats

</td>
<td width="33%" valign="top">

### ⭐ Reviews & social
- One review per owned title (1–5 stars)
- Likes on reviews
- Follow / unfollow readers
- Public profiles & user search

</td>
<td width="33%" valign="top">

### 🛠️ Admin & wishlist
- Role-based admin area
- Manage catalogue, users, roles
- Wishlist of titles to buy later
- **Title requests** queue for users

</td>
</tr>
</table>

> [!TIP]
> A **notifications** feed keeps users informed of relevant events (new followers, request updates, and similar),
> with read/unread state and bulk actions.

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend · Angular 19 SPA"]
        direction TB
        UI["Standalone components<br/>pages · popups · cards"]
        SVC["Services<br/>Auth · User · Product"]
        GUARD["AuthGuard<br/>route protection"]
        STORE["Session state<br/>BehaviorSubject + localStorage"]
        UI --> SVC
        UI --> GUARD
        SVC --> STORE
    end

    subgraph API["Backend · PHP REST API"]
        direction TB
        FC["index.php<br/>front controller"]
        ROUTER["routes/web.php<br/>method + path router"]
        CTRL["Controllers<br/>ProductController · UserController"]
        MODEL["Models<br/>Product · Database (PDO)"]
        FC --> ROUTER --> CTRL --> MODEL
    end

    DB[("MySQL<br/>relational schema")]
    AUTH["auth/login.php<br/>auth/register.php"]

    SVC -- "HTTP · JSON" --> FC
    SVC -- "login / register" --> AUTH
    AUTH --> DB
    MODEL --> DB
```

**Request flow** for a typical authenticated action (e.g. buying a title):

```mermaid
sequenceDiagram
    participant U as User
    participant C as Angular component
    participant S as ProductService
    participant R as routes/web.php
    participant K as UserController
    participant DB as MySQL (PDO)

    U->>C: Click "Buy"
    C->>S: comprarProducto(userId, productId)
    S->>R: POST /api/usuario/{id}/comprar
    R->>K: route match → comprarProducto()
    K->>DB: check balance · check not owned
    alt enough Lycons & not owned
        DB-->>K: ok
        K->>DB: insert purchase · debit Lycons · bump "vendidas"
        K-->>S: { success: true }
        S-->>C: update UI & balance
    else insufficient funds / already owned
        K-->>S: { success: false, message }
        S-->>C: show message
    end
```

📐 **Deeper dive:** [`docs/architecture/ARCHITECTURE.md`](docs/architecture/ARCHITECTURE.md)

---

## Technology stack

| Area | Choice | Why |
|---|---|---|
| **Framework** | Angular 19, standalone components | Modern Angular without NgModules; router, DI and strong typing built in. |
| **Language** | TypeScript 5.7 | Shared models (`Product`, `Usuario`, `Carpeta`) typed from API to view. |
| **Reactivity** | RxJS 7 | HTTP as observables; a `BehaviorSubject` broadcasts the session app-wide. |
| **Styling** | SCSS, per-component | Scoped styles; consistent navy / light theme. |
| **UI extras** | Angular CDK · ngx-owl-carousel-o | Primitives and the "top sellers" carousels. |
| **Backend** | PHP 8, no framework | Front controller, hand-written router, thin controllers, PDO models. |
| **Data** | MySQL via PDO | Prepared statements throughout; one connection helper. |
| **Auth** | bcrypt (`password_hash`) | Hashed passwords; never returned to the client. |
| **Server** | Apache (`.htaccess`) | Rewrites every non-file request to `index.php`. |

---

## Authentication & authorization

```mermaid
flowchart LR
    A["Login / Register<br/>(email + password)"] --> B{"Valid?"}
    B -- no --> A
    B -- yes --> C["bcrypt verify<br/>(password_verify)"]
    C --> D["Return user + session token"]
    D --> E["Store in localStorage<br/>(AuthService)"]
    E --> F["AuthGuard protects<br/>client routes"]
    F --> G["Requests carry the<br/>user identifier"]
```

- **Registration** validates the username server-side (length, allowed characters, letter/number ratio),
  rejects duplicate emails/usernames, and stores a **bcrypt** password hash.
- **Login** verifies the hash, updates `ultimo_login`, and never sends the password field back.
- The **frontend** persists the session in `localStorage` and exposes it through a `BehaviorSubject` so every
  component reacts to login/logout instantly. An `AuthGuard` blocks protected routes for anonymous users.
- **Authorization** is role-based (`user` / `admin`): the admin area and management endpoints are gated by role,
  and sensitive operations are re-checked server-side (for example, only buyers of a title can review it, and a
  user can only edit or delete their own review).

> [!NOTE]
> As a course project, the session token is intentionally simple rather than a signed JWT — hardening the auth
> layer is the first [future improvement](#future-improvements).

---

## Database

A relational MySQL schema. The core entities and their relationships:

```mermaid
erDiagram
    USUARIOS ||--o{ COMPRAS : makes
    USUARIOS ||--o{ COMENTARIOS : writes
    USUARIOS ||--o{ CARPETAS : owns
    USUARIOS ||--o{ DIARIO : records
    USUARIOS ||--o{ DESEADOS : wishlists
    USUARIOS ||--o{ PETICIONES : requests
    USUARIOS ||--o{ NOTIFICACIONES : receives
    USUARIOS ||--o{ SEGUIDORES : follows
    USUARIOS ||--o{ ESTADOS_LECTURA : tracks
    PRODUCTOS ||--o{ COMPRAS : "is bought in"
    PRODUCTOS ||--o{ COMENTARIOS : "is reviewed in"
    PRODUCTOS ||--o{ DIARIO : "appears in"
    CARPETAS ||--o{ CARPETA_PRODUCTOS : contains
    PRODUCTOS ||--o{ CARPETA_PRODUCTOS : "listed in"
    COMENTARIOS ||--o{ COMENTARIOS_LIKES : "liked via"
```

| Domain | Tables |
|---|---|
| **Identity** | `usuarios` |
| **Catalogue** | `productos` |
| **Commerce** | `compras`, `deseados`, `peticiones` |
| **Reviews** | `comentarios`, `comentarios_likes` |
| **Library** | `carpetas`, `carpeta_productos`, `estados_lectura` |
| **Journal** | `diario` |
| **Social** | `seguidores` |
| **Notifications** | `notificaciones` |

🗄️ **Full schema notes & rules:** [`docs/database/DATABASE.md`](docs/database/DATABASE.md)

---

## API overview

A flat, resource-oriented REST API. Every request enters through `index.php` and is dispatched by method + path
in `routes/web.php`. A selection of the endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/productos/top-general` | Best-selling titles overall |
| `GET` | `/api/productos/top-{libros\|comics\|mangas}` | Best sellers per type |
| `GET` · `POST` | `/api/productos` · `/api/productos/nuevo` | List / create catalogue items |
| `PUT` · `DELETE` | `/api/productos/{id}` | Update / remove a title |
| `GET` · `POST` | `/api/productos/{id}/comentarios` | Read / write a review |
| `POST` | `/api/usuario/{id}/comprar` | Buy a title with Lycons |
| `POST` | `/api/usuario/{id}/comprar-lycons` | Top up Lycons |
| `POST` | `/api/usuario/{id}/reclamar-recompensa` | Claim the daily reward |
| `GET` · `POST` · `DELETE` | `/api/usuario/{id}/deseados` | Wishlist management |
| `POST` | `/api/carpetas/crear` · `/api/carpetas/agregar-producto` | Library lists |
| `POST` | `/api/usuario/{id}/diario/empezar` · `/diario/terminar` | Reading journal |
| `POST` · `DELETE` | `/api/usuario/{id}/seguir` · `/dejar-seguir` | Follow graph |
| `GET` | `/api/usuario/{id}/notificaciones` | Notifications feed |

📡 **Full endpoint reference:** [`docs/api/API-REFERENCE.md`](docs/api/API-REFERENCE.md)

---

## Project structure

A two-application monorepo-style layout (each app is its own private repository).

```
Book Piece
├── frontend/                  Angular 19 single-page application
│   └── src/app/
│       ├── pages/             Routed views — home, store, library, diary,
│       │                      social, notifications, profile, admin
│       ├── components/        Reusable UI & modals — cards, popups, nav, footer
│       ├── services/          Auth · User · Product (HTTP + session)
│       ├── guards/            AuthGuard (route protection)
│       └── environments/      API base URLs per environment
│
└── backend/                   PHP REST API
    ├── index.php              Front controller (CORS + bootstrap)
    ├── .htaccess              Rewrite all requests → index.php
    ├── routes/web.php         Method + path router
    ├── controllers/           ProductController · UserController
    ├── models/                Product · Database (PDO)
    └── auth/                  login.php · register.php
```

---

## Engineering notes

A few decisions that shaped the project, and what they taught me.

- **A framework-free backend, on purpose.** Writing the router and controllers by hand made the request
  lifecycle — routing, controllers, models, prepared statements — explicit, and showed exactly what a framework
  does for you.
- **Server-authoritative rules.** Integrity checks live in the API, never the UI alone: parameterised PDO
  queries, regex-validated input, and ownership rules (only a buyer can review a title; only the author can edit
  it).
- **State without a state library.** A single `BehaviorSubject` over `localStorage` was enough to propagate
  login/logout instantly app-wide — no heavier dependency for this scope.
- **Data model first.** Custom *and* ranked lists, the reading journal and the social graph each needed their
  own tables. Modelling them up front kept the API small and predictable.

---

## Future improvements

- [ ] Replace the simple session token with **signed JWTs** and enforce authorization on **every** endpoint.
- [ ] Move configuration and secrets to **environment variables**.
- [ ] Add an **automated test suite** (unit + API integration) on both sides.
- [ ] Introduce **pagination and indexing** on the largest catalogue/notification queries.
- [ ] Set up **CI** (lint, type-check, build) and containerised local development.

---

## At a glance

| | |
|---|---|
| **Project** | Book Piece — digital marketplace & reading companion |
| **Type** | Final project — *Desarrollo de Aplicaciones Web (DAW)*, year 2 |
| **Stack** | Angular 19 · PHP 8 · MySQL |
| **Status** | Completed · source code private |

<div align="center">
<br/>
<sub>Every screenshot in this repository is from the working application.</sub>
</div>
