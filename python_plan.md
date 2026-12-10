# Custom Compiled Flask + MySQL Block CMS — Implementation Plan

## 1. Architecture & Runtime Split

This plan adapts the CMS to **Python + Flask** for `/admin` and static compilation, while keeping **MySQL** as the source of truth and **`index.php`** as the fast public router over `dist/`.

### Why This Split Works
1. **Flask owns authoring & compilation**: schema validation, safe template rendering, `Pillow` image handling, CLI rebuilds, and admin screens.
2. **`index.php` owns public delivery**: reads `dist/routes.json` and streams `dist/pages/page-*.html` via `readfile()`. Public traffic never touches Flask, `gunicorn`, or MySQL.
3. **Bootstrap stays intact**: your existing Bootstrap assets and custom navbar CSS/JS load unchanged on compiled pages.
4. **Vue.js is optional**: server-rendered Jinja2 templates handle `/admin` cleanly; mount a small Vue island on `/admin/page-builder` only when repeaters, reordering, or live preview justify it.
5. **Clean URLs without `.html` or `.php`**:
   - `/` -> homepage
   - `/category1` -> category page
   - `/category1/category1_product1` -> product page

### Hosting Requirement
Run Flask behind `gunicorn` + `systemd` on a VPS (with Nginx or Apache proxying `/admin`). On classic shared PHP hosting without WSGI, stay with the PHP-only `plan.md`.

### Non-Goals (Keep Out of v1)
- Turning `/admin` into a full SPA with token auth and a separate API contract.
- Giving untrusted editors access to raw Jinja2 (`Template(user_string)` without sandboxing).
- Baking cart counts, login state, or form CSRF tokens into `dist/pages/*.html`.

---

## 2. Directory Layout

```text
/var/www/site/
├── public/                       # Web root
│   ├── index.php                 # Public custom router
│   ├── .htaccess                 # Apache rules (if not using Nginx)
│   ├── assets/
│   │   ├── bootstrap/            # Existing Bootstrap CSS & JS
│   │   ├── css/custom.css        # Existing site + navbar CSS
│   │   └── js/navbar.js          # Existing navbar JS
│   └── uploads/                  # Public media (script execution disabled)
├── dist/                         # Outside web root (shared by Flask & index.php)
│   ├── routes.json               # Active URL -> file or redirect map
│   ├── sitemap.xml               # Compiled sitemap
│   ├── 404.html                  # Compiled 404 page
│   ├── pages/
│   │   ├── page-1.html
│   │   ├── page-2.html
│   │   └── page-3.html
│   ├── previews/
│   │   └── page-3.draft.html
│   └── assets/
│       └── blocks/
│           ├── hero.a1b2c3d4.css
│           └── hero.e5f60718.js
├── cms/                          # Python + Flask application (outside web root)
│   ├── pyproject.toml
│   ├── wsgi.py
│   ├── manage.py                 # CLI: backfill, rebuild-all, prune-assets
│   ├── app/
│   │   ├── __init__.py           # Flask app factory
│   │   ├── config.py             # Env-driven config
│   │   ├── db.py                 # PyMySQL connection helper
│   │   ├── auth.py               # Session, roles, CSRF
│   │   ├── slugs.py              # Normalization, reserved paths, redirect checks
│   │   ├── sanitize.py           # Allowlisted richtext & URL checks
│   │   ├── renderer.py           # Block & repeater renderer
│   │   ├── compiler.py           # fcntl.flock + os.replace compiler
│   │   ├── media.py              # MIME check + Pillow resize/strip EXIF
│   │   ├── routes_admin.py       # Flask blueprint mounted at /admin
│   │   ├── templates/
│   │   │   ├── admin/            # Jinja2 admin screens
│   │   │   └── site/
│   │   │       └── shell.html    # Compiled page layout wrapper
│   │   └── static/
│   │       └── page-builder.js   # Vanilla JS (or optional Vue island)
└── storage/
    └── locks/
        └── build.lock            # fcntl.flock target
```

### Filesystem Permissions
- `dist/` and `public/uploads/` must be writable by the `gunicorn` user and readable by the web server (`nginx` or `www-data`).
- Putting `dist/` outside `public/` removes any chance of serving `dist/routes.json` or draft files directly.
- Expose `dist/assets/blocks/` either via an alias (`/block-assets/` -> `/var/www/site/dist/assets/blocks/`) or write hashed block assets into `public/assets/blocks/`. Writing them to `public/assets/blocks/` keeps static caching trivial.

---

## 3. MySQL Schema (Shared with Existing Catalog)

Use InnoDB and `utf8mb4_unicode_ci`. Keep your existing `products` columns.

```sql
CREATE TABLE users (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(190) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role ENUM('editor', 'developer') NOT NULL DEFAULT 'editor',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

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
  description VARCHAR(255) NOT NULL DEFAULT '',
  schema_json JSON NOT NULL,
  html_template MEDIUMTEXT NOT NULL,
  css MEDIUMTEXT NOT NULL,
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
  css MEDIUMTEXT NOT NULL,
  js MEDIUMTEXT NOT NULL,
  edited_by INT UNSIGNED NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_block_rev_block FOREIGN KEY (block_id) REFERENCES blocks(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE page_blocks (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  page_id INT UNSIGNED NOT NULL,
  block_id INT UNSIGNED NOT NULL,
  content_json JSON NOT NULL,
  sort_order INT NOT NULL DEFAULT 0,
  is_visible TINYINT(1) NOT NULL DEFAULT 1,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  KEY idx_page_blocks_page_order (page_id, sort_order),
  KEY idx_page_blocks_block (block_id),
  CONSTRAINT fk_page_blocks_page FOREIGN KEY (page_id) REFERENCES pages(id) ON DELETE CASCADE,
  CONSTRAINT fk_page_blocks_block FOREIGN KEY (block_id) REFERENCES blocks(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE nav_items (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  location ENUM('header', 'footer') NOT NULL DEFAULT 'header',
  parent_id INT UNSIGNED NULL,
  label VARCHAR(100) NOT NULL,
  route_id INT UNSIGNED NULL,
  external_url VARCHAR(255) NULL,
  open_new_tab TINYINT(1) NOT NULL DEFAULT 0,
  sort_order INT NOT NULL DEFAULT 0,
  CONSTRAINT fk_nav_parent FOREIGN KEY (parent_id) REFERENCES nav_items(id) ON DELETE CASCADE,
  CONSTRAINT fk_nav_route FOREIGN KEY (route_id) REFERENCES routes(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE media (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  filename VARCHAR(180) NOT NULL UNIQUE,
  original_name VARCHAR(255) NOT NULL,
  mime_type VARCHAR(80) NOT NULL,
  width INT UNSIGNED NULL,
  height INT UNSIGNED NULL,
  alt_default VARCHAR(255) NOT NULL DEFAULT '',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 4. Python Dependencies

Keep dependencies lean:
- `flask` — admin routes, forms, templates
- `gunicorn` — WSGI server
- `pymysql` — parameterized SQL without ORM friction
- `werkzeug` — password hashing (`generate_password_hash` / `check_password_hash`)
- `nh3` — fast HTML allowlist sanitizer for `richtext` fields
- `pillow` — image verification, EXIF stripping, optional max-width resize
- `jinja2` — `SandboxedEnvironment` (only if you enable Jinja expressions; otherwise stick to the minimal placeholder renderer)

---

## 5. Web Server + Custom PHP Router

### Nginx Config

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/site/public;

    client_max_body_size 15M;

    # Flask admin mounted at /admin
    location /admin {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Static assets & uploads
    location /assets/ {
        expires 7d;
        try_files $uri =404;
    }

    location /uploads/ {
        expires 7d;
        try_files $uri =404;
    }

    # All clean URLs -> custom PHP router
    location / {
        try_files $uri /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass unix:/run/php/php-fpm.sock;
    }
}
```

### Shared Draft Preview Cookie
Flask and PHP can share preview authorization without sharing session storage:
1. When an editor logs into Flask `/admin`, Flask sets an `HttpOnly`, `SameSite=Lax`, `Secure` cookie `cms_preview=<exp>.<hmac_sha256>`.
2. Both Flask and PHP read the same `PREVIEW_HMAC_SECRET` from environment/config.
3. On `GET /category1/category1_product1?preview=1`, `public/index.php` verifies the HMAC with `hash_equals()` and checks `time() < $exp`, then streams `/var/www/site/dist/previews/page-{id}.draft.html`.
4. Logout clears `cms_preview`.

### `public/index.php`

```php
<?php
declare(strict_types=1);

$distDir = dirname(__DIR__) . '/dist';
$previewSecret = (string) (getenv('PREVIEW_HMAC_SECRET') ?: '');

$rawUri = $_SERVER['REQUEST_URI'] ?? '/';
$rawPath = parse_url($rawUri, PHP_URL_PATH) ?? '/';
$query = parse_url($rawUri, PHP_URL_QUERY);

$cleanPath = '/' . trim((string) preg_replace('#/+#', '/', $rawPath), '/');

if ($rawPath !== $cleanPath) {
    $target = $cleanPath . ($query ? '?' . $query : '');
    header('Location: ' . $target, true, 301);
    exit;
}

if ($cleanPath === '/sitemap.xml' && is_file($distDir . '/sitemap.xml')) {
    header('Content-Type: application/xml; charset=UTF-8');
    readfile($distDir . '/sitemap.xml');
    exit;
}

$routesFile = $distDir . '/routes.json';
$routes = is_file($routesFile)
    ? (json_decode((string) file_get_contents($routesFile), true) ?? [])
    : [];

$entry = $routes[$cleanPath] ?? null;

if (!$entry) {
    http_response_code(404);
    header('Content-Type: text/html; charset=UTF-8');
    $notFound = $distDir . '/404.html';
    if (is_file($notFound)) {
        readfile($notFound);
    } else {
        echo '<h1>404 Not Found</h1>';
    }
    exit;
}

if (($entry['type'] ?? '') === 'redirect') {
    header('Location: ' . (string) $entry['to'], true, (int) ($entry['code'] ?? 301));
    exit;
}

function hasValidPreviewCookie(string $secret): bool
{
    if ($secret === '' || empty($_COOKIE['cms_preview'])) {
        return false;
    }
    $parts = explode('.', (string) $_COOKIE['cms_preview'], 2);
    if (count($parts) !== 2 || !ctype_digit($parts[0])) {
        return false;
    }
    $exp = (int) $parts[0];
    if ($exp < time()) {
        return false;
    }
    $expected = hash_hmac('sha256', $parts[0], $secret);
    return hash_equals($expected, $parts[1]);
}

if (isset($_GET['preview']) && $_GET['preview'] === '1' && !empty($entry['page_id'])) {
    if (hasValidPreviewCookie($previewSecret)) {
        $draftFile = $distDir . '/previews/page-' . (int) $entry['page_id'] . '.draft.html';
        if (is_file($draftFile)) {
            header('Content-Type: text/html; charset=UTF-8');
            header('Cache-Control: no-store');
            readfile($draftFile);
            exit;
        }
    }
}

$relFile = (string) ($entry['file'] ?? '');
if (!preg_match('#^pages/page-[0-9]+\.html$#', $relFile)) {
    http_response_code(500);
    exit;
}

$fullPath = $distDir . '/' . $relFile;
if (!is_file($fullPath)) {
    http_response_code(404);
    exit;
}

$mtime = (int) filemtime($fullPath);
$etag = '"' . md5($relFile . ':' . $mtime . ':' . filesize($fullPath)) . '"';

header('Content-Type: text/html; charset=UTF-8');
header('Cache-Control: public, max-age=60');
header('ETag: ' . $etag);
header('Last-Modified: ' . gmdate('D, d M Y H:i:s', $mtime) . ' GMT');

if (
    (isset($_SERVER['HTTP_IF_NONE_MATCH']) && trim($_SERVER['HTTP_IF_NONE_MATCH']) === $etag) ||
    (isset($_SERVER['HTTP_IF_MODIFIED_SINCE']) && strtotime($_SERVER['HTTP_IF_MODIFIED_SINCE']) >= $mtime)
) {
    http_response_code(304);
    exit;
}

readfile($fullPath);
```

---

## 6. Block Contract & Safe Rendering (`app/sanitize.py`, `app/renderer.py`)

### Field Types in `schema_json`
- `text`: escaped plain text (`markupsafe.escape`).
- `textarea`: escaped + `<br>`.
- `richtext`: sanitized with `nh3.clean(..., tags={...}, attributes={...})` and allowed URL schemes `{"http", "https"}` (plus root-relative `/...`).
- `image`: must match `/uploads/<filename>` verified against `media`.
- `url`: reject `javascript:`, `vbscript:`, `data:`.
- `select`: value must exist in field `options`.
- `repeater`: list of dicts validated recursively against `fields`.

### Why Not Full Jinja2 for `blocks.html_template`
Even `jinja2.sandbox.SandboxedEnvironment` exposes more template surface than blocks need. Prefer the small placeholder + repeater syntax:
- `{{field}}`
- `{{product.name}}`, `{{product.price}}`, `{{category.name}}`
- `{{#items}} ... {{/items}}`

If you do use Jinja2 for developer-only blocks, always wrap it in `SandboxedEnvironment(autoescape=True)` and pass plain dicts only—never Flask `request`, `current_app`, or DB connections.

### Asset Scoping & Deduplication
- Root element of every block carries `data-block="<slug>"`.
- Scope CSS to `[data-block="<slug>"]` so block edits cannot alter your navbar.
- Initialize JS per `[data-block="<slug>"]` instance on `DOMContentLoaded`.
- When compiling a page, preserve first-seen order of `block_id`s and emit each hashed `.css` and `.js` file once.

---

## 7. Atomic Compiler (`app/compiler.py`)

```python
from __future__ import annotations

import fcntl
import hashlib
import json
import os
from contextlib import contextmanager
from pathlib import Path


@contextmanager
def build_lock(lock_path: Path):
    lock_path.parent.mkdir(parents=True, exist_ok=True)
    with lock_path.open("a+") as fh:
        fcntl.flock(fh.fileno(), fcntl.LOCK_EX)
        try:
            yield
        finally:
            fcntl.flock(fh.fileno(), fcntl.LOCK_UN)


def write_file_atomic(target: Path, content: str) -> None:
    target.parent.mkdir(parents=True, exist_ok=True)
    tmp = target.parent / f".{target.name}.tmp.{os.getpid()}"
    tmp.write_text(content, encoding="utf-8")
    os.replace(tmp, target)


def write_hashed_block_asset(asset_dir: Path, slug: str, ext: str, content: str) -> str | None:
    cleaned = content.strip()
    if not cleaned:
        return None
    digest = hashlib.sha1(cleaned.encode("utf-8")).hexdigest()[:8]
    filename = f"{slug}.{digest}.{ext}"
    target = asset_dir / filename
    if not target.exists():
        write_file_atomic(target, cleaned + "\n")
    return filename


def rebuild_routes_json(conn, dist_dir: Path) -> None:
    sql = """
        SELECT r.path, r.target_type, r.target_id, r.redirect_to, r.http_code,
               c.page_id AS category_page_id,
               p.page_id AS product_page_id,
               pg.status AS direct_status,
               cpg.status AS cat_status,
               ppg.status AS prod_status
        FROM routes r
        LEFT JOIN pages pg ON r.target_type = 'page' AND r.target_id = pg.id
        LEFT JOIN categories c ON r.target_type = 'category' AND r.target_id = c.id
        LEFT JOIN pages cpg ON c.page_id = cpg.id
        LEFT JOIN products p ON r.target_type = 'product' AND r.target_id = p.id
        LEFT JOIN pages ppg ON p.page_id = ppg.id
        WHERE r.is_active = 1
    """
    route_map: dict[str, dict] = {}
    with conn.cursor() as cur:
        cur.execute(sql)
        for row in cur.fetchall():
            if row["target_type"] == "redirect":
                route_map[row["path"]] = {
                    "type": "redirect",
                    "to": row["redirect_to"],
                    "code": int(row["http_code"] or 301),
                }
                continue

            if row["target_type"] == "page" and row["direct_status"] == "published":
                page_id = int(row["target_id"])
            elif row["target_type"] == "category" and row["cat_status"] == "published":
                page_id = int(row["category_page_id"])
            elif row["target_type"] == "product" and row["prod_status"] == "published":
                page_id = int(row["product_page_id"])
            else:
                continue

            route_map[row["path"]] = {
                "type": "file",
                "file": f"pages/page-{page_id}.html",
                "page_id": page_id,
            }

    write_file_atomic(
        dist_dir / "routes.json",
        json.dumps(route_map, indent=2, sort_keys=True) + "\n",
    )
```

### Dependency Rebuild Rules

| Event | Rebuild scope |
|---|---|
| Save draft | `compile_page(page_id, draft=True)` |
| Publish page | `compile_page(page_id, draft=False)` + `rebuild_routes_json()` + `rebuild_sitemap()` |
| Edit product fields | Product page + parent category page |
| Add/hide product | Product page + category page + `routes.json` + `sitemap.xml` |
| Edit `nav_items` | All `status = 'published'` pages |
| Edit block code | Save `block_revisions`, then rebuild published pages using `block_id` |
| Rename category slug | Update category + child product routes, write `301`s, rebuild `routes.json`, `sitemap.xml`, and published pages |

---

## 8. When & How to Add Vue.js

Start `/admin/page-builder` with Jinja2 + ~150 lines of vanilla JS. Upgrade only that screen to a Vue island when editors need:
- Nested repeaters (e.g., tabs containing cards).
- Drag-and-drop block reordering with instant state updates.
- Undo/redo history before saving.

### Guardrails If You Add Vue
1. Keep Flask session auth and CSRF header (`X-CSRF-Token`)—do not introduce JWTs.
2. Mount Vue inside `/admin/page-builder` (`<div id="page-builder-app"></div>`), not across login, routes, media, or block code editing.
3. Pass initial `page`, `blocks`, and `page_blocks` as JSON; save via `PUT /admin/api/pages/<id>/blocks`.
4. Still run `schema_json` validation and `nh3` sanitization on the server. Vue improves UX; Flask enforces rules.

---

## 9. CLI Commands (`cms/manage.py`)

Build these early so recovery is always one command away:
- `python manage.py backfill` — creates homepage, category pages, product pages, starter blocks, and routes from existing MySQL data.
- `python manage.py rebuild-all` — recompiles every published page, `404.html`, `routes.json`, and `sitemap.xml` under `build_lock`.
- `python manage.py prune-assets --hours 24` — deletes unreferenced hashed block CSS/JS files older than 24 hours.
- `python manage.py create-user --email ... --role developer` — creates initial admin user.

---

## 10. Systemd Unit for Flask Admin

```ini
[Unit]
Description=CMS Flask Admin
After=network.target mysql.service

[Service]
User=cms
Group=www-data
WorkingDirectory=/var/www/site/cms
EnvironmentFile=/var/www/site/cms/.env
ExecStart=/var/www/site/cms/.venv/bin/gunicorn -w 2 -b 127.0.0.1:8000 wsgi:app
Restart=always

[Install]
WantedBy=multi-user.target
```

Two workers are plenty for `/admin` because public traffic never hits `gunicorn`.

---

## 11. Build Order

1. **Schema + `manage.py backfill`** (Days 1–2): add tables, link existing `products`, verify routes in SQL.
2. **Router + Nginx/Apache** (Days 2–3): deploy `public/index.php`, confirm `/`, `/category1`, `/category1/category1_product1`, `301` trailing slashes, and `404`.
3. **Renderer + Compiler** (Days 4–6): implement `sanitize.py`, `renderer.py`, `compiler.py`, seed 6 starter blocks, run `manage.py rebuild-all`.
4. **Flask Auth + Media + Page Builder** (Days 7–10): login, `cms_preview` cookie, `Pillow` uploads, draft preview, publish.
5. **Nav + Routes** (Days 11–12): `nav_items` bound to `route_id`, category-cascade slug renames, redirect loop/chain prevention.
6. **Developer Block Builder + Optional Vue** (Days 13–15): CodeMirror/Ace editor, `block_revisions` + rollback, affected-page counter, optional Vue mount on page builder.

---

## 12. Verification Checklist

- [ ] `/` returns `200` with no `.html` or `.php` in the URL.
- [ ] `/category1` and `/category1/category1_product1` stream from `dist/pages/page-*.html` with zero MySQL queries.
- [ ] `/category1/` returns `301` -> `/category1`.
- [ ] `dist/` is outside web root and unreachable over HTTP.
- [ ] Logged-in `?preview=1` serves `dist/previews/page-*.draft.html`; logged-out ignores `?preview=1`.
- [ ] Logout clears `cms_preview`.
- [ ] Disguised `.php` upload is rejected by `Pillow` verification.
- [ ] `<script>` in a `text` field renders escaped; `javascript:` in `url` or `richtext` is stripped.
- [ ] Updating a product rebuilds both its product page and its category page.
- [ ] Concurrent saves block on `build.lock` and leave valid `routes.json`.
