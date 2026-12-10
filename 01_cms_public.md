# Module 01 — Public Website CMS & Static Compiler

## 1. Purpose

Let non-coders edit pages, navigation, and URLs while developers control block markup and JS. Public URLs stay clean with no `.html` or `.php`:
- `/` -> homepage
- `/category1` -> category page
- `/category1/category1_product1` -> product page

## 2. Ownership & Boundaries

| Concern | Owner |
| :--- | :--- |
| Product specs, price, SKU, active flag | Existing `products` table |
| Page layout & block content | `pages` + `page_blocks` |
| Reusable block markup & schema | `blocks` (`developer` role only) |
| Styling | Standalone **Tailwind v4** CLI -> `public/assets/site.<hash>.css` |
| Public delivery | `public/index.php` reading `dist/routes.json` |

Keep `public/assets/js/navbar.js` and `public/assets/css/custom.css` during migration; remove Bootstrap once public blocks use Tailwind classes.

## 3. Data Model

```sql
CREATE TABLE pages (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(190) NOT NULL,
  meta_description VARCHAR(320) NOT NULL DEFAULT '',
  page_type ENUM('standard', 'home', 'category', 'product', 'not_found') NOT NULL DEFAULT 'standard',
  status ENUM('draft', 'published') NOT NULL DEFAULT 'draft',
  published_at TIMESTAMP NULL DEFAULT NULL,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE categories (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  slug VARCHAR(120) NOT NULL UNIQUE,
  name VARCHAR(160) NOT NULL,
  page_id INT UNSIGNED NOT NULL,
  sort_order INT NOT NULL DEFAULT 0,
  CONSTRAINT fk_categories_page FOREIGN KEY (page_id) REFERENCES pages(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE products
  ADD COLUMN category_id INT UNSIGNED NULL,
  ADD COLUMN slug VARCHAR(140) NULL,
  ADD COLUMN page_id INT UNSIGNED NULL,
  ADD COLUMN is_active TINYINT(1) NOT NULL DEFAULT 1,
  ADD UNIQUE KEY uq_products_cat_slug (category_id, slug),
  ADD CONSTRAINT fk_products_category FOREIGN KEY (category_id) REFERENCES categories(id),
  ADD CONSTRAINT fk_products_page FOREIGN KEY (page_id) REFERENCES pages(id);

CREATE TABLE routes (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  path VARCHAR(255) NOT NULL UNIQUE,
  target_type ENUM('page', 'category', 'product', 'redirect') NOT NULL,
  target_id INT UNSIGNED NULL,
  redirect_to VARCHAR(255) NULL,
  http_code SMALLINT UNSIGNED NOT NULL DEFAULT 301,
  is_active TINYINT(1) NOT NULL DEFAULT 1,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE blocks (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  slug VARCHAR(80) NOT NULL UNIQUE,
  name VARCHAR(120) NOT NULL,
  schema_json JSON NOT NULL,
  html_template MEDIUMTEXT NOT NULL,
  custom_css MEDIUMTEXT NOT NULL,
  js MEDIUMTEXT NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE block_revisions (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  block_id INT UNSIGNED NOT NULL,
  version INT UNSIGNED NOT NULL,
  schema_json JSON NOT NULL,
  html_template MEDIUMTEXT NOT NULL,
  custom_css MEDIUMTEXT NOT NULL,
  js MEDIUMTEXT NOT NULL,
  edited_by INT UNSIGNED NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_cms_block_rev FOREIGN KEY (block_id) REFERENCES blocks(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE page_blocks (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  page_id INT UNSIGNED NOT NULL,
  block_id INT UNSIGNED NOT NULL,
  content_json JSON NOT NULL,
  sort_order INT NOT NULL DEFAULT 0,
  is_visible TINYINT(1) NOT NULL DEFAULT 1,
  KEY idx_pb_page_order (page_id, sort_order),
  CONSTRAINT fk_pb_page FOREIGN KEY (page_id) REFERENCES pages(id) ON DELETE CASCADE,
  CONSTRAINT fk_pb_block FOREIGN KEY (block_id) REFERENCES blocks(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE nav_items (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  location ENUM('header', 'footer') NOT NULL DEFAULT 'header',
  parent_id INT UNSIGNED NULL,
  label VARCHAR(100) NOT NULL,
  route_id INT UNSIGNED NULL,
  external_url VARCHAR(255) NULL,
  sort_order INT NOT NULL DEFAULT 0,
  CONSTRAINT fk_nav_parent FOREIGN KEY (parent_id) REFERENCES nav_items(id) ON DELETE CASCADE,
  CONSTRAINT fk_nav_route FOREIGN KEY (route_id) REFERENCES routes(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 4. Block Schema & Tailwind Rules

Supported `schema_json` types: `text`, `textarea`, `richtext` (`nh3`), `image`, `url`, `select`, `repeater`.

1. Never interpolate partial class names such as `bg-{{tone}}-600`. Put full utility strings (`bg-slate-900`, `bg-emerald-700`) in `select` options.
2. Wrap each block in `<section data-block="hero">` and initialize JS per element on `DOMContentLoaded`.
3. Keep `custom_css` empty for normal blocks; use it only for selectors Tailwind utilities cannot express.

## 5. Compile Pipeline (`build.lock`)

```css
/* cms/styles/input.css */
@import "tailwindcss";
@source "../../dist/pages/*.html";
@source "../app/templates/site/*.html";
@source "../../storage/build/block_templates.html";
```

Order inside `fcntl.flock(build.lock)`:
1. Render target HTML pages using the previous CSS filename (or placeholder token `__SITE_CSS__`).
2. Dump all `blocks.html_template` rows to `storage/build/block_templates.html`.
3. Run `tailwindcss -i cms/styles/input.css -o public/assets/.site.tmp.css --minify`.
4. Hash output -> `site.<hash>.css`, swap atomically with `os.replace()`.
5. Replace `__SITE_CSS__` and write `dist/pages/page-<id>.html` atomically.
6. Rewrite `dist/routes.json` and `dist/sitemap.xml` atomically.

## 6. Clean-URL Router & Draft Preview

- `public/index.php` normalizes duplicate/trailing slashes (`301`), checks `dist/routes.json`, validates `pages/page-[0-9]+\.html`, sets `ETag` + `Last-Modified`, and streams with `readfile()`.
- Reserved paths (`admin`, `portal`, `assets`, `uploads`, `api`, `sitemap.xml`) cannot be registered as slugs.
- Draft preview (`?preview=1`) verifies an HMAC-signed `cms_preview` cookie shared between Flask and PHP, then streams `dist/previews/page-<id>.draft.html`.
- Renaming `/category1` cascades to `/category1/*` and inserts `301` redirects while blocking chains and loops.

## 7. Admin Screens (`/admin/cms`)

- `/admin/cms/pages`: list, filter by type/status, create, publish.
- `/admin/cms/pages/<id>`: add block, edit `schema_json` form, reorder, toggle visibility, preview draft.
- `/admin/cms/nav`: edit header/footer tree linked to `route_id`.
- `/admin/cms/routes`: inspect active paths, edit slugs, manage redirects.
- `/admin/cms/blocks` (`developer` only): edit template/schema, view affected page count, rollback from `block_revisions`.

## 8. Acceptance Checks

- [ ] `/`, `/category1`, and `/category1/category1_product1` return `200` with zero MySQL queries.
- [ ] Tailwind bundle contains classes used in published blocks without loading Bootstrap.
- [ ] Renaming a category updates navbar links and returns `301` on old URLs.
- [ ] Dynamic state (cart, login, forms) never lands in `dist/pages/*.html`.
