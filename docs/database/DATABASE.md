# Database

> Part of the [Book Piece showcase](../../README.md). The source code is private. The schema below is documented
> from the application's data access layer; column lists show the fields the application actually reads and writes.
> Join tables marked *(inferred)* are implied by the relationships in the code.

A relational **MySQL** database accessed exclusively through **PDO prepared statements**.

---

## Entity-relationship overview

```mermaid
erDiagram
    USUARIOS ||--o{ COMPRAS : makes
    USUARIOS ||--o{ COMENTARIOS : writes
    USUARIOS ||--o{ COMENTARIOS_LIKES : likes
    USUARIOS ||--o{ CARPETAS : owns
    USUARIOS ||--o{ DIARIO : records
    USUARIOS ||--o{ DESEADOS : wishlists
    USUARIOS ||--o{ PETICIONES : requests
    USUARIOS ||--o{ NOTIFICACIONES : receives
    USUARIOS ||--o{ SEGUIDORES : follows
    USUARIOS ||--o{ ESTADOS_LECTURA : tracks

    PRODUCTOS ||--o{ COMPRAS : "bought in"
    PRODUCTOS ||--o{ COMENTARIOS : "reviewed in"
    PRODUCTOS ||--o{ DIARIO : "appears in"
    PRODUCTOS ||--o{ DESEADOS : "wished"
    PRODUCTOS ||--o{ ESTADOS_LECTURA : "tracked"
    PRODUCTOS ||--o{ CARPETA_PRODUCTOS : "listed in"

    CARPETAS ||--o{ CARPETA_PRODUCTOS : contains
    COMENTARIOS ||--o{ COMENTARIOS_LIKES : "liked via"
```

---

## Tables

### `usuarios` — accounts
| Column | Notes |
|---|---|
| `id_usuario` | Primary key |
| `nombre_usuario` | Unique; server-validated (length, letters/numbers) |
| `email` | Unique |
| `contraseña` | **bcrypt** hash; never returned to the client |
| `rol` | `user` or `admin` |
| `saldo_lycons` | Virtual-currency balance |
| `foto_perfil` | Avatar filename |
| `modo_oscuro` | UI preference flag |
| `fecha_creacion` · `ultimo_login` | Timestamps |
| `ultima_recompensa` | Last daily-reward claim (drives the 24 h cooldown) |

### `productos` — catalogue
| Column | Notes |
|---|---|
| `id_producto` | Primary key |
| `titulo` · `autor` · `genero` · `anio` | Metadata (server-validated on create/update) |
| `tipo` | `libro` · `comic` · `manga` |
| `precio_lycons` | Price in Lycons |
| `archivo_pdf` · `portada` | Uploaded file and cover image |
| `vendidas` | Sales counter (drives "top sellers") |
| `fecha_subida` | Upload timestamp |

### Commerce
| Table | Purpose | Key columns |
|---|---|---|
| `compras` | Purchases (a user owns a title) | `id_usuario`, `id_producto` |
| `deseados` | Wishlist | `id_usuario`, `id_producto` |
| `peticiones` | User requests to add a title | `id_peticion`, `id_usuario`, `titulo`, `autor`, `genero`, `anio`, `tipo`, `fecha_peticion`, `estado` |

### Reviews
| Table | Purpose | Key columns |
|---|---|---|
| `comentarios` | One review per user per title | `id_comentario`, `id_usuario`, `id_producto`, `contenido`, `valoracion` (1–5), `likes`, `fecha` |
| `comentarios_likes` | Likes on reviews (one per user) | `id_usuario`, `id_comentario` |

### Library
| Table | Purpose | Key columns |
|---|---|---|
| `carpetas` | Custom lists | `id_carpeta`, `id_usuario`, `nombre`, `color`, `rankeada` |
| `carpeta_productos` *(inferred)* | Titles inside a list, with manual order for ranked lists | `id_carpeta`, `id_producto`, `posicion` / `posicion_ranking` |
| `estados_lectura` | Reading state per title | `id_usuario`, `id_producto`, `estado` (`pendiente` · `leyendo` · `leido`) |

### Journal
| Table | Purpose | Key columns |
|---|---|---|
| `diario` | Reading journal entries | `id_diario`, `id_usuario`, `id_producto`, `fecha_inicio`, `fecha_fin` |

### Social & notifications
| Table | Purpose | Key columns |
|---|---|---|
| `seguidores` | Follow graph | `id_usuario` (follower), `id_usuario_seguido` (followed) |
| `notificaciones` | Per-user feed | `id_notificacion`, `id_usuario`, `tipo`, `mensaje`, `leida`, `timestamp`, `referencia_id` |

---

## Data rules enforced in code

- **Ownership before review** — a review can only be created after a matching row exists in `compras`.
- **One review per user per title** — writing again updates the existing `comentarios` row instead of inserting.
- **One like per user per review** — toggling inserts/deletes a `comentarios_likes` row and adjusts the counter.
- **Daily reward cooldown** — `ultima_recompensa` must be at least 24 h old before a new claim.
- **Derived statistics** — yearly and lifetime reading counts come from `diario`; "top sellers" come from
  `productos.vendidas`; rating summaries are aggregated from `comentarios`.

See also: [Architecture](../architecture/ARCHITECTURE.md) · [API reference](../api/API-REFERENCE.md)
