# nodejs-backend — API Reference

REST API for the `nodejs-backend` service: an Express 5 + TypeScript application
backed by Prisma / PostgreSQL. It exposes JWT authentication and admin-only CRUD
over the [`dvdrental`](https://www.postgresqltutorial.com/postgresql-getting-started/postgresql-sample-database/)
sample dataset.

- **Last updated:** 2026-08-27
- **Source of truth:** this document is hand-maintained from the zod request
  schemas (`src/modules/*/*.schema.ts`), the route files (`src/modules/*/*.routes.ts`)
  and the Prisma schema (`prisma/schema.prisma`). There is no OpenAPI/Swagger spec.

---

## Table of contents

1. [Overview](#1-overview)
2. [Base URL & versioning](#2-base-url--versioning)
3. [Authentication](#3-authentication)
4. [Request conventions](#4-request-conventions)
5. [Response conventions](#5-response-conventions)
6. [Error handling](#6-error-handling)
7. [Rate limiting](#7-rate-limiting)
8. [Endpoints](#8-endpoints)
   - [Health](#81-health)
   - [Auth](#82-auth)
   - [Users](#83-users)
   - [dvdrental resources — shared CRUD contract](#84-dvdrental-resources--shared-crud-contract)
   - [dvdrental resources — per-resource request bodies](#85-dvdrental-resources--per-resource-request-bodies)
   - [Read-only join tables](#86-read-only-join-tables)
9. [Data models](#9-data-models)
10. [Running locally](#10-running-locally)
11. [Changelog](#11-changelog)

---

## 1. Overview

| | |
|---|---|
| Style | REST over HTTP, JSON request/response bodies |
| Framework | Express 5 (`src/app.ts`) |
| Auth | JWT access token (Bearer) + rotating opaque refresh token |
| Persistence | PostgreSQL via Prisma 6 |
| Content type | `application/json` (except `GET /` which returns `text/plain`) |
| Soft deletes | Rows are never hard-deleted; `deleted_at` is stamped and the row is hidden from all reads |

---

## 2. Base URL & versioning

| Environment | Base URL |
|---|---|
| Local dev | `http://localhost:3001` (port from `PORT`, default `3001`) |
| Vercel | `https://<deployment-host>/` (all paths routed through `api/index.ts`) |

There is **no path prefix** — routers are mounted at the root (`/auth`, `/users`,
`/films`, …). There is **no API version segment** (`/v1`) at this time; treat the
current surface as unversioned and subject to change.

---

## 3. Authentication

Protected endpoints expect an **access token** in the `Authorization` header:

```
Authorization: Bearer <accessToken>
```

### Tokens

| Token | Format | Lifetime | Where it comes from |
|---|---|---|---|
| Access token | Signed JWT (HS256), payload `{ id, role }` | `JWT_ACCESS_EXPIRES_IN`, default **15m** | `POST /auth/login`, `POST /auth/refresh` |
| Refresh token | Opaque 40-byte hex string (stored server-side as a SHA-256 hash) | `JWT_REFRESH_EXPIRES_IN`, default **7d** | `POST /auth/login`, `POST /auth/refresh` |

Refresh tokens are **single-use**: each call to `POST /auth/refresh` revokes the
presented token and issues a new pair. Reusing a revoked/expired token returns
`401`. Tokens are returned in the JSON body — they are **not** set as cookies.

### Roles

`role` is one of `USER` or `ADMIN` (`Role` enum).

- `POST /auth/register` always creates a `USER`.
- `ADMIN` accounts are created only by seeding (`npm run prisma:seed`) or by an
  existing admin via `POST /users` / `PATCH /users/:id`.

### Typical flow

```
POST /auth/register   ->  create a USER account
POST /auth/login      ->  { accessToken, refreshToken, user }
(use accessToken on protected routes)
POST /auth/refresh    ->  { accessToken, refreshToken }   (when access token expires)
POST /auth/logout     ->  204   (revoke the refresh token)
```

### Auth requirements by route group

| Route group | Auth | Role |
|---|---|---|
| `GET /` | none | – |
| `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout` | none | – |
| `GET /auth/me` | Bearer | any authenticated user |
| `/users`, `/films`, `/actors`, `/addresses`, `/categories`, `/cities`, `/countries`, `/customers`, `/film-actors`, `/film-categories`, `/inventories`, `/languages`, `/payments`, `/rentals`, `/staff`, `/stores` | Bearer | **`ADMIN` only** |

---

## 4. Request conventions

- Send `Content-Type: application/json`; bodies are parsed by `express.json()`.
  There is no `multipart`, form-url-encoded, or query-based body handling.
- Path IDs:
  - `users` uses a **UUID** (`GET /users/:id` etc.).
  - Every dvdrental resource uses a **positive integer** id.
- Query strings are coerced (`?take=5` → number). Unknown query params are ignored.
- Request bodies are validated with zod. Unlisted properties are stripped;
  missing required properties produce a `400` (see [Error handling](#6-error-handling)).
- `PATCH` bodies are partial — every field of the corresponding create schema is
  optional, but at least the field(s) you want to change must be provided.

---

## 5. Response conventions

- **No envelope.** Successful responses return the entity (or an array of
  entities) directly as JSON — there is no `{ data, error, meta }` wrapper.
- **Lists** are a plain JSON array. Pagination is offset-based via query params:

  | Param | Type | Default | Bounds |
  |---|---|---|---|
  | `take` | integer | `10` | `1`–`100` |
  | `skip` | integer | `0` | `>= 0` |

  There is **no pagination metadata** (no total count, no `hasMore`). Soft-deleted
  rows (`deleted_at` not null) are excluded from every list and single-item read.
  Ordering: `users` by `created_at desc`; all other resources by `last_update desc`.

- **Status codes**

  | Code | When |
  |---|---|
  | `200 OK` | successful `GET`, `PATCH`, `POST /auth/login`, `POST /auth/refresh` |
  | `201 Created` | successful `POST` create (`/auth/register`, `POST /<resource>`) — returns the new entity |
  | `204 No Content` | successful `DELETE` and `POST /auth/logout` — empty body |

- **Serialization notes**
  - Timestamps (`created_at`, `last_update`, `payment_date`, …) are ISO-8601 strings.
  - Prisma `Decimal` fields (`rental_rate`, `replacement_cost`, `amount`) serialize
    as **strings**, e.g. `"4.99"`.
  - `film.rating` serializes as the Prisma identifier (`"PG_13"`, `"NC_17"`), not
    the underlying DB label (`PG-13`, `NC-17`).
  - `language.name` is a fixed `CHAR(20)` column and comes back space-padded.
  - `user.password` is **never** returned (globally omitted by the Prisma client).
  - `film.fulltext` (a Postgres `tsvector`) is not returned.

---

## 6. Error handling

All errors (except an empty `204`/`text` path) return a single JSON shape:

```json
{ "error": "<message>" }
```

Validation errors add a `details` object (the zod `flatten()` output):

```json
{
  "error": "Validation failed",
  "details": {
    "formErrors": [],
    "fieldErrors": { "email": ["Invalid email"] }
  }
}
```

| Status | Meaning | Example `error` message |
|---|---|---|
| `400 Bad Request` | request body/params failed zod validation | `"Validation failed"` |
| `401 Unauthorized` | missing/invalid/expired access token; bad login; bad refresh token | `"Unauthorized"`, `"Invalid credentials"`, `"Invalid refresh token"` |
| `403 Forbidden` | authenticated but wrong role (non-admin on an admin route) | `"Forbidden"` |
| `404 Not Found` | entity does not exist or is soft-deleted; unmatched route | `"Film not found"`, `"Not found: GET /nope"` |
| `409 Conflict` | unique-constraint violation (Prisma `P2002`) | `"email already in use"` |
| `500 Internal Server Error` | unhandled exception | `"Internal server error"` |

Handled in `src/middleware/errorHandler.ts` and `src/middleware/notFound.ts`.

---

## 7. Rate limiting

**None.** There is currently no rate limiting, throttling, CORS policy, or request
quota. There is also no request-id or correlation header.

---

## 8. Endpoints

### 8.1 Health

#### `GET /`

Liveness check. No auth.

| | |
|---|---|
| Auth | none |
| Response | `200 OK`, `Content-Type: text/plain`, body `root url is good!` |

```bash
curl http://localhost:3001/
# root url is good!
```

---

### 8.2 Auth

Base path `/auth`. Files: `src/modules/auth/`.

#### `POST /auth/register`

Create a new `USER` account.

| | |
|---|---|
| Auth | none |
| Body | see table |
| Success | `201 Created` → the created user (no `password`) |
| Errors | `400` validation · `409` `"email already in use"` |

| Field | Type | Required | Constraints |
|---|---|---|---|
| `email` | string | yes | valid email, unique |
| `password` | string | yes | min 8 chars |
| `name` | string | no | min 1 char |

```bash
curl -X POST http://localhost:3001/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"email":"jo@example.com","password":"s3cret-pw","name":"Jo"}'
```

```json
{
  "id": "7f1c...uuid",
  "email": "jo@example.com",
  "name": "Jo",
  "role": "USER",
  "created_at": "2026-08-27T10:00:00.000Z",
  "deleted_at": null
}
```

#### `POST /auth/login`

| | |
|---|---|
| Auth | none |
| Body | `email` (string, valid email), `password` (string, min 1) |
| Success | `200 OK` |
| Errors | `400` validation · `401` `"Invalid credentials"` |

```bash
curl -X POST http://localhost:3001/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@example.com","password":"admin12345"}'
```

```json
{
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "3f9a...80hex",
  "user": {
    "id": "…",
    "email": "admin@example.com",
    "name": "Admin",
    "role": "ADMIN",
    "created_at": "2026-08-20T00:00:00.000Z"
  }
}
```

#### `POST /auth/refresh`

Rotate the token pair. The presented refresh token is revoked.

| | |
|---|---|
| Auth | none (the refresh token itself is the credential) |
| Body | `refreshToken` (string, min 1) |
| Success | `200 OK` → `{ accessToken, refreshToken }` |
| Errors | `400` validation · `401` `"Invalid refresh token"` (unknown / revoked / expired) |

```bash
curl -X POST http://localhost:3001/auth/refresh \
  -H 'Content-Type: application/json' \
  -d '{"refreshToken":"3f9a...80hex"}'
```

#### `POST /auth/logout`

Revoke a refresh token.

| | |
|---|---|
| Auth | none |
| Body | `refreshToken` (string, min 1) |
| Success | `204 No Content` |
| Errors | `400` validation |

```bash
curl -X POST http://localhost:3001/auth/logout \
  -H 'Content-Type: application/json' \
  -d '{"refreshToken":"3f9a...80hex"}'
```

#### `GET /auth/me`

Return the currently authenticated user.

| | |
|---|---|
| Auth | Bearer (any role) |
| Success | `200 OK` → user row (no `password`) |
| Errors | `401` · `404` `"User not found"` |

```bash
curl http://localhost:3001/auth/me -H "Authorization: Bearer $ACCESS_TOKEN"
```

---

### 8.3 Users

Base path `/users`. **All routes require `ADMIN`.** Files: `src/modules/users/`.

> Normal signup goes through `POST /auth/register`. `POST /users` is an
> admin-only utility that can also set `role`.

| Method | Path | Description |
|---|---|---|
| `POST` | `/users` | create a user |
| `GET` | `/users` | list users (`?take`, `?skip`; ordered by `created_at desc`) |
| `GET` | `/users/:id` | get a user by UUID |
| `PATCH` | `/users/:id` | update a user |
| `DELETE` | `/users/:id` | soft-delete a user |

Create body:

| Field | Type | Required | Constraints |
|---|---|---|---|
| `email` | string | yes | valid email, unique |
| `password` | string | yes | min 8 chars |
| `name` | string | no | min 1 char |

Update body (all optional): `email`, `name`, `password` (min 8, re-hashed),
`role` (`"USER"` \| `"ADMIN"`).

```bash
curl -X POST http://localhost:3001/users \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"email":"ops@example.com","password":"another-pw","name":"Ops","role":"ADMIN"}'
```

---

### 8.4 dvdrental resources — shared CRUD contract

The following **14 resources** expose the exact same five endpoints with the same
behavior. Only the request body differs (see [§8.5](#85-dvdrental-resources--per-resource-request-bodies)).

`/users` also follows this shape, except its `:id` is a UUID and its list is
ordered by `created_at` — see [§8.3](#83-users).

**Resources & base paths:**
`/films` · `/actors` · `/addresses` · `/categories` · `/cities` · `/countries` ·
`/customers` · `/inventories` · `/languages` · `/payments` · `/rentals` ·
`/staff` · `/stores`

**Endpoints (for each `<resource>`):**

| Method | Path | Auth | Params | Query | Body | Success | Errors |
|---|---|---|---|---|---|---|---|
| `POST` | `/<resource>` | `ADMIN` | – | – | create schema (§8.5) | `201` → created row | `400` · `409` (`P2002`) |
| `GET` | `/<resource>` | `ADMIN` | – | `take` (1–100, def 10), `skip` (≥0, def 0) | – | `200` → array of rows (soft-deleted excluded, `last_update desc`) | `400` |
| `GET` | `/<resource>/:id` | `ADMIN` | `id` (positive int) | – | – | `200` → row | `404` `"<Entity> not found"` |
| `PATCH` | `/<resource>/:id` | `ADMIN` | `id` | – | create schema, all fields optional | `200` → updated row | `400` · `404` · `409` |
| `DELETE` | `/<resource>/:id` | `ADMIN` | `id` | – | – | `204` (soft delete: stamps `deleted_at`) | `404` |

Notes:
- `PATCH` / `DELETE` on an already soft-deleted row return `404`.
- Responses are flat Prisma rows — **no** related records are embedded.

```bash
# List
curl "http://localhost:3001/films?take=2&skip=0" -H "Authorization: Bearer $ADMIN_TOKEN"

# Get one
curl http://localhost:3001/films/1 -H "Authorization: Bearer $ADMIN_TOKEN"

# Delete (soft)
curl -X DELETE http://localhost:3001/films/1 -H "Authorization: Bearer $ADMIN_TOKEN" -i
# HTTP/1.1 204 No Content
```

---

### 8.5 dvdrental resources — per-resource request bodies

For each resource: **create** requires the fields marked required; **update**
(`PATCH`) takes the same fields, all optional. `_id` fields are foreign keys —
no existence check is performed beyond the database constraint (a bad FK surfaces
as `500`/`409` from Prisma).

#### `/films`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `title` | string | yes | 1–255 chars |
| `language_id` | integer | yes | FK → `language` |
| `special_features` | string[] | yes | array (may be empty) |
| `description` | string | no | |
| `release_year` | integer | no | |
| `rental_duration` | integer | no | DB default `3` |
| `rental_rate` | number | no | DB default `4.99` |
| `length` | integer | no | |
| `replacement_cost` | number | no | DB default `19.99` |
| `rating` | enum | no | `G` \| `PG` \| `PG_13` \| `R` \| `NC_17` (DB default `G`) |

```bash
curl -X POST http://localhost:3001/films \
  -H "Authorization: Bearer $ADMIN_TOKEN" -H 'Content-Type: application/json' \
  -d '{"title":"The Test Reel","language_id":1,"rating":"PG_13","special_features":["Trailers"]}'
```

```json
{
  "film_id": 1001,
  "title": "The Test Reel",
  "description": null,
  "release_year": null,
  "language_id": 1,
  "rental_duration": 3,
  "rental_rate": "4.99",
  "length": null,
  "replacement_cost": "19.99",
  "rating": "PG_13",
  "last_update": "2026-08-27T10:00:00.000Z",
  "special_features": ["Trailers"],
  "deleted_at": null
}
```

#### `/actors`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `first_name` | string | yes | 1–45 chars |
| `last_name` | string | yes | 1–45 chars |

#### `/addresses`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `address` | string | yes | 1–50 chars |
| `district` | string | yes | 1–20 chars |
| `city_id` | integer | yes | FK → `city` |
| `phone` | string | yes | 1–20 chars |
| `address2` | string | no | ≤ 50 chars |
| `postal_code` | string | no | ≤ 10 chars |

#### `/categories`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `name` | string | yes | 1–25 chars |

#### `/cities`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `city` | string | yes | 1–50 chars |
| `country_id` | integer | yes | FK → `country` |

#### `/countries`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `country` | string | yes | 1–50 chars |

#### `/customers`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `store_id` | integer | yes | |
| `first_name` | string | yes | 1–45 chars |
| `last_name` | string | yes | 1–45 chars |
| `address_id` | integer | yes | FK → `address` |
| `email` | string | no | valid email, ≤ 50 chars |
| `activebool` | boolean | no | DB default `true` |
| `active` | integer | no | legacy 0/1 flag |

#### `/inventories`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `film_id` | integer | yes | FK → `film` |
| `store_id` | integer | yes | FK → `store` |

#### `/languages`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `name` | string | yes | 1–20 chars (stored as `CHAR(20)`, returned space-padded) |

#### `/payments`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `customer_id` | integer | yes | FK → `customer` |
| `staff_id` | integer | yes | FK → `staff` |
| `rental_id` | integer | yes | FK → `rental` |
| `amount` | number | yes | stored as `DECIMAL(5,2)`, returned as string |
| `payment_date` | string/date | yes | coerced to a date (ISO-8601 accepted) |

#### `/rentals`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `rental_date` | string/date | yes | coerced to a date |
| `inventory_id` | integer | yes | FK → `inventory` |
| `customer_id` | integer | yes | FK → `customer` |
| `staff_id` | integer | yes | FK → `staff` |
| `return_date` | string/date | no | coerced to a date |

#### `/staff`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `first_name` | string | yes | 1–45 chars |
| `last_name` | string | yes | 1–45 chars |
| `address_id` | integer | yes | FK → `address` |
| `store_id` | integer | yes | FK → `store` |
| `username` | string | yes | 1–16 chars |
| `email` | string | no | valid email, ≤ 50 chars |
| `active` | boolean | no | DB default `true` |
| `password` | string | no | ≤ 40 chars (dvdrental legacy field, not used for API auth) |

#### `/stores`

| Field | Type | Required | Constraints |
|---|---|---|---|
| `manager_staff_id` | integer | yes | FK → `staff`, unique |
| `address_id` | integer | yes | FK → `address` |

---

### 8.6 Read-only join tables

These two resources expose **only a list endpoint**. They have no `deleted_at`
column, so nothing is filtered out.

| Method | Path | Auth | Query | Response |
|---|---|---|---|---|
| `GET` | `/film-actors` | `ADMIN` | `take` (1–100, def 10), `skip` (≥0, def 0) | `200` → array of `{ actor_id, film_id, last_update }` |
| `GET` | `/film-categories` | `ADMIN` | same | `200` → array of `{ film_id, category_id, last_update }` |

```bash
curl "http://localhost:3001/film-actors?take=3" -H "Authorization: Bearer $ADMIN_TOKEN"
```

---

## 9. Data models

Defined in `prisma/schema.prisma`. Every model except `refresh_token`,
`film_actor` and `film_category` has a nullable `deleted_at` timestamp used for
soft deletes.

### Auth

**`user`**

| Field | Type | Notes |
|---|---|---|
| `id` | string (UUID) | PK |
| `email` | string | unique |
| `name` | string \| null | |
| `password` | string | bcrypt hash; **never returned** by the API |
| `role` | `Role` | `USER` (default) \| `ADMIN` |
| `created_at` | datetime | |
| `deleted_at` | datetime \| null | soft delete |

**`refresh_token`** (not exposed directly by any endpoint)

| Field | Type | Notes |
|---|---|---|
| `id` | string (UUID) | PK |
| `token_hash` | string | SHA-256 of the raw token, unique |
| `user_id` | string | FK → `user`, cascade delete |
| `expires_at` | datetime | |
| `revoked` | boolean | default `false` |
| `created_at` | datetime | |

### dvdrental

| Model | PK | Notable fields |
|---|---|---|
| `film` | `film_id` | `title`, `description?`, `release_year?`, `language_id`, `rental_duration` (def 3), `rental_rate` (Decimal, def 4.99), `length?`, `replacement_cost` (Decimal, def 19.99), `rating` (`mpaa_rating?`, def `G`), `special_features` (string[]), `last_update` |
| `actor` | `actor_id` | `first_name`, `last_name`, `last_update` |
| `address` | `address_id` | `address`, `address2?`, `district`, `city_id`, `postal_code?`, `phone`, `last_update` |
| `category` | `category_id` | `name`, `last_update` |
| `city` | `city_id` | `city`, `country_id`, `last_update` |
| `country` | `country_id` | `country`, `last_update` |
| `customer` | `customer_id` | `store_id`, `first_name`, `last_name`, `email?`, `address_id`, `activebool` (def true), `create_date` (date), `active?` (int), `last_update?` |
| `inventory` | `inventory_id` | `film_id`, `store_id`, `last_update` |
| `language` | `language_id` | `name` (`CHAR(20)`), `last_update` |
| `payment` | `payment_id` | `customer_id`, `staff_id`, `rental_id`, `amount` (Decimal), `payment_date` |
| `rental` | `rental_id` | `rental_date`, `inventory_id`, `customer_id`, `return_date?`, `staff_id`, `last_update`; unique `(rental_date, inventory_id, customer_id)` |
| `staff` | `staff_id` | `first_name`, `last_name`, `address_id`, `email?`, `store_id`, `active` (def true), `username`, `password?`, `picture?` (bytes), `last_update` |
| `store` | `store_id` | `manager_staff_id` (unique), `address_id`, `last_update` |
| `film_actor` | `(actor_id, film_id)` | `last_update` — **no soft delete** |
| `film_category` | `(film_id, category_id)` | `last_update` — **no soft delete** |

### Enums

| Enum | Values |
|---|---|
| `Role` | `USER`, `ADMIN` |
| `mpaa_rating` | `G`, `PG`, `PG_13` (DB `PG-13`), `R`, `NC_17` (DB `NC-17`) |

---

## 10. Running locally

See [`README.md`](../README.md) for full setup. In short:

```bash
npm install
cp .env.example .env          # set JWT_ACCESS_SECRET / JWT_REFRESH_SECRET (32+ chars)
npm run docker:up             # start Postgres
npm run prisma:migrate        # create tables
npm run prisma:seed           # seed ADMIN: admin@example.com / admin12345
npm run dev                   # http://localhost:3001
```

### Environment variables (`src/config/env.ts`)

| Var | Required | Default |
|---|---|---|
| `DATABASE_URL` | yes | – |
| `DIRECT_URL` | no | – (non-pooled URL for `prisma migrate`) |
| `PORT` | no | `3001` |
| `JWT_ACCESS_SECRET` | yes | – (min 32 chars) |
| `JWT_REFRESH_SECRET` | yes | – (min 32 chars) |
| `JWT_ACCESS_EXPIRES_IN` | no | `15m` |
| `JWT_REFRESH_EXPIRES_IN` | no | `7d` |

### Quick smoke test

```bash
# 1. health
curl http://localhost:3001/

# 2. login as the seeded admin
ADMIN_TOKEN=$(curl -s -X POST http://localhost:3001/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@example.com","password":"admin12345"}' | jq -r .accessToken)

# 3. authenticated list
curl "http://localhost:3001/films?take=2" -H "Authorization: Bearer $ADMIN_TOKEN"

# 4. missing token -> 401
curl -i http://localhost:3001/films
```

---

## 11. Changelog

| Date | Change |
|---|---|
| 2026-08-27 | Initial API reference. Covers auth, users, health, 14 dvdrental CRUD resources, and 2 read-only join tables. |
