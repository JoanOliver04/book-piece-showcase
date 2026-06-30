# API reference

> Part of the [Book Piece showcase](../../README.md). The source code is private. This reference lists the REST
> endpoints exposed by the PHP API, dispatched by `routes/web.php`. Path segments in `{braces}` are numeric IDs.

**Base path:** `/api` · **Format:** JSON · **Auth:** requests carry the acting user's identifier.

All responses are JSON. Most write operations return `{ "success": boolean, "message"?: string }`.

---

## Catalogue & reviews — `ProductController`

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/productos/top-general` | Best-selling titles overall |
| `GET` | `/api/productos/top-libros` | Best-selling books |
| `GET` | `/api/productos/top-comics` | Best-selling comics |
| `GET` | `/api/productos/top-mangas` | Best-selling manga |
| `GET` | `/api/productos` | Full catalogue |
| `POST` | `/api/productos/nuevo` | Create a title (multipart: PDF + cover) |
| `PUT` | `/api/productos/{id}` | Update a title |
| `POST` | `/api/productos/{id}/actualizar` | Update a title with new files (multipart) |
| `DELETE` | `/api/productos/{id}` | Delete a title |
| `GET` | `/api/productos/{id}/comentarios` | Reviews for a title |
| `POST` | `/api/productos/{id}/comentarios` | Create or update own review (owners only) |
| `GET` | `/api/productos/comentarios-todos` | All reviews (feed) |
| `GET` | `/api/productos/valoraciones-todas` | Aggregated rating averages |
| `POST` | `/api/comentarios/{id}/like` | Toggle like on a review |
| `DELETE` | `/api/comentarios/{id}/eliminar` | Delete own review |

---

## Users & profile — `UserController`

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/usuario/{id}` | User profile |
| `POST` | `/api/usuario/{id}/editar` | Edit profile (name, avatar) |
| `DELETE` | `/api/usuario/{id}/eliminar` | Delete own account |
| `POST` | `/api/usuarios/check-username` | Username availability |
| `GET` | `/api/usuario/{id}/perfil-publico` | Public profile of a user |
| `GET` | `/api/usuario/{id}/compras-stats` | Purchase statistics |
| `GET` | `/api/usuario/{id}/valoraciones` | Rating distribution |
| `GET` | `/api/usuario/{id}/leidos/{anio}` | Titles read in a year |
| `GET` | `/api/usuario/{id}/anios-lectura` | Years with reading activity |
| `GET` | `/api/avatares` | Available avatars |
| `POST` | `/api/usuario/{id}/subir-avatar` | Upload an avatar |

---

## Lycons & commerce

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/usuario/{id}/comprar` | Buy a title with Lycons |
| `GET` | `/api/usuario/{id}/compras` | Owned titles |
| `POST` | `/api/usuario/{id}/comprar-lycons` | Top up Lycons |
| `POST` | `/api/usuario/{id}/reclamar-recompensa` | Claim daily reward (1–6, every 24 h) |
| `GET` `POST` `DELETE` | `/api/usuario/{id}/deseados` | Wishlist: list / add / remove |
| `POST` | `/api/usuario/{id}/realizar-peticion` | Request a new title |
| `GET` | `/api/usuarios/peticiones` | All title requests (admin) |
| `DELETE` | `/api/peticion/{id}/eliminar` | Remove a request |

---

## Library & reading states

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/usuario/{id}/carpetas` | A user's lists |
| `GET` | `/api/carpetas/{id}` | A single list |
| `POST` | `/api/carpetas/crear` | Create a list |
| `PUT` | `/api/carpetas/editar` | Edit a list |
| `DELETE` | `/api/carpetas/{id}/eliminar` | Delete a list |
| `POST` | `/api/carpetas/agregar-producto` | Add a title to a list |
| `POST` | `/api/carpetas/quitar-producto` | Remove a title from a list |
| `POST` | `/api/carpetas/{id}/ordenar` | Reorder a ranked list |
| `GET` | `/api/usuario/{id}/estados-lectura` | Reading states |
| `POST` | `/api/estados-lectura/actualizar` | Set a title's reading state |

---

## Reading journal

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/usuario/{id}/diario` | Journal entries by month/year |
| `POST` | `/api/usuario/{id}/diario/empezar` | Start reading a title |
| `POST` | `/api/usuario/{id}/diario/terminar` | Finish a title |
| `DELETE` | `/api/usuario/{id}/diario/eliminar` | Remove a journal entry |

---

## Social graph

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/usuario/{id}/seguidos` | Following |
| `GET` | `/api/usuario/{id}/seguidores` | Followers |
| `POST` | `/api/usuario/{id}/seguir` | Follow a user |
| `DELETE` | `/api/usuario/{id}/dejar-seguir` | Unfollow a user |
| `GET` | `/api/usuario/{id}/buscar` | Search users |

---

## Notifications

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/usuario/{id}/notificaciones` | Notifications feed |
| `POST` | `/api/notificaciones/{id}/marcar-leida` | Mark one as read |
| `POST` | `/api/notificaciones/marcar-todas-leidas` | Mark all as read |
| `DELETE` | `/api/notificaciones/{id}/eliminar` | Delete one |
| `POST` | `/api/notificaciones/eliminar-todas` | Delete all |

---

## Administration

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/usuarios` | All users |
| `PUT` | `/api/usuario/{id}/cambiar-rol` | Change a user's role |
| `DELETE` | `/api/usuario/{id}` | Delete a user |

> Catalogue and request management reuse the catalogue and request endpoints above; the admin area is gated by
> the `admin` role.

---

## Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register.php` | Create an account (bcrypt hash, server-side validation) |
| `POST` | `/auth/login.php` | Authenticate and return the session |

See also: [Architecture](../architecture/ARCHITECTURE.md) · [Database](../database/DATABASE.md)
