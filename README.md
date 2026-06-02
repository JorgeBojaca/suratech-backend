# SuraTech — Backend

The headless CMS and API behind the [SuraTech portfolio frontend](../suratech-frontend).
It serves the curated showcase and per-project case studies as a REST API, with a
full admin panel for managing content and media.

**Stack:** Strapi 5 · Node 20 / 22 / 24 (LTS only) · SQLite · Users & Permissions plugin.

## Quick start (local)

> **Requires** an Active or Maintenance **LTS** Node release — **v20, v22, or v24**.
> Non-LTS versions (v21, v23) are unsupported by Strapi 5.

```bash
npm install                                       # 1. install deps
cp .env.example .env                              # 2. env (works as-is for local)
npm run strapi import -- -f suratech-seed.tar.gz  # 3. load the seed data + media
npm run dev                                        # 4. run it
```

That's it. Strapi boots in develop mode with auto-reload:

- **Admin panel:** `http://localhost:1337/admin` — create your admin user on first visit
- **REST API:** `http://localhost:1337/api` (e.g. `GET /api/projects`)

The default SQLite database lives at `.tmp/data.db`, so there's nothing else to set up.

## Scripts

| Command               | Description                                    |
| --------------------- | --------------------------------------------- |
| `npm run dev`         | Start Strapi in develop mode with auto-reload |
| `npm start`           | Start Strapi without auto-reload              |
| `npm run build`       | Build the admin panel                         |
| `npm run console`     | Open an interactive Strapi REPL               |
| `npm run upgrade`     | Upgrade Strapi to the latest version          |
| `npm run upgrade:dry` | Preview an upgrade without applying it        |

## Environment

`cp .env.example .env` is enough to run locally — the placeholder values work out of
the box. The real `.env` is git-ignored.

| Variable          | Default   | Description                  |
| ----------------- | --------- | --------------------------- |
| `HOST`            | `0.0.0.0` | Bind address                |
| `PORT`            | `1337`    | HTTP port                   |
| `DATABASE_CLIENT` | `sqlite`  | Local DB engine             |

CORS is open to all origins in [`config/middlewares.js`](config/middlewares.js) so the
frontend can call the API during development.

## Loading / resetting the data

`suratech-seed.tar.gz` (tracked in this repo) is the exported dataset — all content
plus uploaded media. Re-run the import any time to reset to a known-good state:

```bash
npm run strapi import -- -f suratech-seed.tar.gz
```

> ⚠️ Import **replaces** the current database (it doesn't merge). To keep your local
> changes, copy `.tmp/data.db` and `public/uploads/` somewhere first.

### Updating the dataset (export)

After changing content in the admin panel, regenerate `suratech-seed.tar.gz` so the
new state is tracked in the repo:

```bash
npm run strapi export -- --no-encrypt -f suratech-seed
```

This writes `suratech-seed.tar.gz` (the `.tar.gz` suffix is added automatically).
`--no-encrypt` keeps the archive importable without a key; commit the regenerated file.

## Project structure

Standard Strapi 5 layout. Each content type owns its schema, controller, routes, and
service under `src/api/<name>/`.

```
config/                 # server, database, middlewares, plugins, api, admin
src/
├─ api/
│  ├─ project/          # ← portfolio content type (the frontend's data source)
│  │  ├─ content-types/project/schema.json
│  │  ├─ controllers/   # request handlers (default core controller)
│  │  ├─ routes/        # REST route definitions
│  │  └─ services/      # business logic (default core service)
│  ├─ product-catalog-page/   # ← catalog landing single type (hero content)
│  │  ├─ content-types/product-catalog-page/schema.json
│  │  ├─ controllers/   # request handlers (default core controller)
│  │  ├─ routes/        # REST route definitions
│  │  └─ services/      # business logic (default core service)
│  ├─ about/ article/ author/ category/ global/   # Strapi blog template types
├─ components/shared/   # reusable field groups (seo, media, quote, rich-text, slider)
└─ index.js             # register / bootstrap hooks
database/migrations/    # schema migrations
```

The **Project** collection type and the **Product Catalog Page** single type are the
ones consumed by the frontend; the `about`, `article`, `author`, `category`, and
`global` types are carried over from Strapi's blog template.

## Data contract

The **Project** collection type (`draftAndPublish` enabled) exposes these attributes
via `GET /api/projects` (and `GET /api/projects/:id`):

| Field           | Type                | Notes                                  |
| --------------- | ------------------- | -------------------------------------- |
| `name`          | string (required)   | Project title                          |
| `slug`          | string (required)   | Unique URL slug                        |
| `summary`       | text                | Short description for the showcase     |
| `rol`           | string              | Role on the project                    |
| `year`          | integer             | Year completed                         |
| `stack`         | json                | Array of technologies                  |
| `coverUrl`      | string              | External cover image URL               |
| `coverImage`    | media (single)      | Uploaded cover asset                   |
| `gallery`       | json                | Array of external gallery URLs         |
| `galleryImages` | media (multiple)    | Uploaded gallery assets                |
| `liveUrl`       | string              | Link to the live project               |
| `repoUrl`       | string              | Link to the source repository          |
| `body`          | text                | Long-form case-study content           |
| `outcome`       | text                | Results / impact summary               |
| `order`         | integer             | Manual sort order in the showcase      |
| `featured`      | boolean             | Highlight on the home page             |
| `prev` / `next` | json                | Adjacent-project navigation hints      |

Schema source: [`src/api/project/content-types/project/schema.json`](src/api/project/content-types/project/schema.json).

The **Product Catalog Page** single type (`draftAndPublish` enabled) holds the catalog
landing's hero content, exposed via `GET /api/product-catalog-page`:

| Field             | Type   | Notes                          |
| ----------------- | ------ | ------------------------------ |
| `title`           | string | Page title                     |
| `heroTitle`       | string | Hero headline                  |
| `heroDescription` | text   | Hero supporting copy           |

Schema source: [`src/api/product-catalog-page/content-types/product-catalog-page/schema.json`](src/api/product-catalog-page/content-types/product-catalog-page/schema.json).

## Conventions

- **Core controllers/services:** content types use Strapi's default factory
  controllers and services — extend them in the respective `controllers/` and
  `services/` files only when custom logic is needed.
- **Components over duplication:** shared field groups live in
  [`src/components/shared/`](src/components/shared) and are reused across content types.
- **Secrets stay out of git:** `.env` is ignored; only `.env.example` is committed.
