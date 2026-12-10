# Custom Compiled PHP + MySQL Block CMS — Implementation Plan

## 1. Goals & Architectural Decisions

This CMS lets a non-coder manage pages, navigation, and clean URLs while keeping your existing Bootstrap markup, custom navbar CSS/JS, and MySQL product catalog intact.

### Core Decisions
1. **MySQL is the source of truth** for pages, block placements, navigation, routes, categories, and products.
2. **Static compilation on publish** writes full HTML files and hashed block assets into `dist/`.
3. **Custom PHP front controller (`index.php`)** reads `dist/routes.json` and streams the compiled HTML with `readfile()`. Normal page views do not query MySQL or render blocks.
4. **Clean URLs without `.html` or `.php`**:
   - `/` -> homepage
   - `/category1` -> category page
   - `/category1/category1_product1` -> product page
5. **Two-layer blocks**:
   - `blocks` stores reusable structure (`schema_json`, `html_template`, `css`, `js`).
   - `page_blocks` stores per-page content (`content_json`, `sort_order`, `is_visible`).
6. **Role separation**:
   - `editor`: edits pages, fills block forms, manages nav items, changes slugs, publishes.
   - `developer`: edits block HTML/CSS/JS and `schema_json`, rolls back block revisions.

### Non-Goals (Keep Out of v1)
- Visual free-form canvas positioning (breaks Bootstrap grids).
- Executing arbitrary PHP inside block templates (`eval()`).
- Baking user-specific state (cart count, login status, CSRF tokens) into static HTML.
- Multi-language routing trees (add `locale` later only if needed).

---

## 2. Directory Layout

```text
/
├── admin/
│   ├── index.php                 # Dashboard & publish queue
│   ├── login.php                 # Auth (password_verify + session)
│   ├── logout.php
│   ├── pages.php                 # Page list, create, draft preview, publish
│   ├── page-builder.php          # Add/reorder/edit page_blocks
│   ├── blocks.php                # Block library (developer code editor)
│   ├── nav.php                   # Header/footer menu editor
│   ├── routes.php                # Slug editor, reserved checks, redirects
│   ├── media.php                 # Upload & browse images
│   └── api/                      # JSON endpoints for admin UI
├── assets/
│   ├── bootstrap/                # Existing Bootstrap CSS & JS
│   ├── css/custom.css            # Existing site + navbar CSS
│   └── js/navbar.js              # Existing navbar JS
├── dist/                         # Compiled output (direct web access blocked)
│   ├── routes.json               # Active URL -> file or redirect map
│   ├── 404.html                  # Compiled 404 page
│   ├── pages/
│   │   ├── page-1.html
│   │   ├── page-2.html
│   │   └── page-3.html
│   ├── previews/                 # Draft HTML (only served to logged-in admin)
│   │   └── page-3.draft.html
│   └── assets/
│       └── blocks/
│           ├── hero.a1b2c3d4.css
│           └── hero.e5f60718.js
├── src/
│   ├── db.php                    # PDO connection helper
│   ├── auth.php                  # Session, role checks, CSRF
│   ├── slugs.php                 # Normalization & reserved-path checks
│   ├── template.php              # Safe placeholder & repeater renderer
│   ├── compiler.php              # Page, asset, route, dependency compiler
│   └── media.php                 # Upload validation & resizing
├── storage/
│   └── locks/
│       └── build.lock            # flock() target for atomic builds
├── uploads/                      # Public uploaded media (PHP disabled)
├── .htaccess                     # Apache rewrite + /dist deny
└── index.php                     # Public custom router
```

### Security Rules on Folders
- Deny direct HTTP access to `/dist/`, `/src/`, and `/storage/`.
- Disable script execution inside `/uploads/`.
- Keep compiled filenames opaque (`pages/page-42.html`), never tied to URL slugs. Renaming `/category1/product1` only updates `dist/routes.json`.

---

## 3. MySQL Schema

Run with InnoDB and `utf8mb4_unicode_ci`. Keep your existing `products` columns and attach routing/page metadata.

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

-- Alter your existing products table instead of recreating it:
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

### Backfill Strategy for Existing Products
1. Insert one `pages` row (`page_type = 'home'`) and one `routes` row (`path = '/'`).
2. Insert categories, create one `pages` row (`page_type = 'category'`) and one `routes` row (`path = '/category1'`) per category.
3. For each product, generate a URL-safe slug, create a `pages` row (`page_type = 'product'`), insert default starter blocks (`product-header`, `rich-text`), and insert a `routes` row (`path = '/category1/category1_product1'`).
4. Mark `category_id`, `slug`, and `page_id` `NOT NULL` once verified.

---

## 4. URL Normalization & Custom Router

### Path Rules
- Always start with `/`.
- Collapse repeated slashes (`/a//b` -> `/a/b`).
- Strip trailing slash except on `/` (`/category1/` -> `/category1`).
- Allowed slug characters: `a-z`, `0-9`, `-`, `_` (keep `_` because your example uses `category1_product1`).
- Reserved first segments: `admin`, `api`, `assets`, `dist`, `src`, `storage`, `uploads`, `robots.txt`, `sitemap.xml`, `favicon.ico`.

### Compiled `dist/routes.json` Format

```json
{
  "/": {
    "type": "file",
    "file": "pages/page-1.html",
    "page_id": 1
  },
  "/category1": {
    "type": "file",
    "file": "pages/page-2.html",
    "page_id": 2
  },
  "/category1/category1_product1": {
    "type": "file",
    "file": "pages/page-3.html",
    "page_id": 3
  },
  "/old-category": {
    "type": "redirect",
    "to": "/category1",
    "code": 301
  }
}
```

### Apache `.htaccess`

```apache
RewriteEngine On

# Block internal directories
RewriteRule ^(dist|src|storage)(/|$) - [F,L]

# Serve existing static files (/assets, /uploads, /admin/*.php)
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]

# Send all clean URLs to custom router
RewriteRule ^ index.php [L]
```

Nginx equivalent:

```nginx
location ~ ^/(dist|src|storage)(/|$) {
    deny all;
}

location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

### Public `index.php`

```php
<?php
declare(strict_types=1);

$rawUri = $_SERVER['REQUEST_URI'] ?? '/';
$rawPath = parse_url($rawUri, PHP_URL_PATH) ?? '/';
$query = parse_url($rawUri, PHP_URL_QUERY);

$cleanPath = '/' . trim((string) preg_replace('#/+#', '/', $rawPath), '/');

// Canonicalize trailing slash and collapsed slashes
if ($rawPath !== $cleanPath) {
    $target = $cleanPath . ($query ? '?' . $query : '');
    header('Location: ' . $target, true, 301);
    exit;
}

$routesFile = __DIR__ . '/dist/routes.json';
$routes = is_file($routesFile)
    ? (json_decode((string) file_get_contents($routesFile), true) ?? [])
    : [];

$entry = $routes[$cleanPath] ?? null;

if (!$entry) {
    http_response_code(404);
    header('Content-Type: text/html; charset=UTF-8');
    $notFound = __DIR__ . '/dist/404.html';
    if (is_file($notFound)) {
        readfile($notFound);
    } else {
        echo '<h1>404 Not Found</h1>';
    }
    exit;
}

if (($entry['type'] ?? '') === 'redirect') {
    $code = (int) ($entry['code'] ?? 301);
    header('Location: ' . (string) $entry['to'], true, $code);
    exit;
}

// Optional draft preview for logged-in CMS users
if (isset($_GET['preview']) && $_GET['preview'] === '1') {
    session_start();
    if (!empty($_SESSION['cms_user_id']) && !empty($entry['page_id'])) {
        $draftFile = __DIR__ . '/dist/previews/page-' . (int) $entry['page_id'] . '.draft.html';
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

$fullPath = __DIR__ . '/dist/' . $relFile;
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

## 5. Block System Design

### `schema_json` Contract
Every block defines the form controls a non-coder sees. Keep field types small and predictable:

| Field `type` | Admin input | Output escaping rule |
|---|---|---|
| `text` | `<input type="text">` | `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` |
| `textarea` | `<textarea>` | Escaped + `nl2br()` |
| `richtext` | Controlled editor (bold, italic, links, lists) | Allowlisted tags + safe `href` (`https://`, `http://`, `/`) |
| `image` | Media picker + alt text | Validated `/uploads/...` path + escaped alt |
| `url` | Route picker or external URL | Reject `javascript:` and `data:` schemes |
| `select` | `<select>` from `options` | Must match allowlisted option value |
| `repeater` | Add/remove/reorder sub-items | Recursively apply field rules per item |

Example `schema_json` for a Bootstrap Hero block:

```json
{
  "fields": [
    { "key": "heading", "label": "Heading", "type": "text", "required": true },
    { "key": "lead", "label": "Subtitle", "type": "textarea" },
    { "key": "image", "label": "Background image", "type": "image" },
    { "key": "cta_label", "label": "Button text", "type": "text" },
    { "key": "cta_url", "label": "Button link", "type": "url" }
  ]
}
```

### Template Syntax (No `eval()`)
Support only three constructs in `html_template`:
1. `{{field}}` -> escaped block content field.
2. `{{product.name}}`, `{{product.price}}`, `{{category.name}}` -> live catalog context read during compilation.
3. `{{#items}} ... {{/items}}` -> loop over a `repeater` array or `category.products`.

Example `html_template`:

```html
<section class="cms-block py-5 bg-light" data-block="hero">
  <div class="container">
    <div class="row align-items-center g-4">
      <div class="col-lg-6">
        <h1 class="display-5 fw-bold">{{heading}}</h1>
        <p class="lead">{{lead}}</p>
        <a class="btn btn-primary btn-lg" href="{{cta_url}}">{{cta_label}}</a>
      </div>
      <div class="col-lg-6">
        <img class="img-fluid rounded" src="{{image}}" alt="{{image_alt}}">
      </div>
    </div>
  </div>
</section>
```

### CSS & JS Scoping Rules
- Wrap every block root element with `data-block="<slug>"`.
- Scope block CSS under `[data-block="<slug>"] { ... }` (native CSS nesting works in modern browsers; or prefix selectors on save) so block styles never override your navbar.
- Initialize block JS per instance instead of by hardcoded ID:

```js
document.addEventListener('DOMContentLoaded', () => {
  document.querySelectorAll('[data-block="faq"]').forEach((root) => {
    if (root.dataset.initialized === '1') return;
    root.dataset.initialized = '1';
    // attach listeners scoped to `root`
  });
});
```

### Starter Prebuilt Blocks (Ship These 6 First)
1. `hero`: heading, lead, CTA, image.
2. `rich-text`: Bootstrap container + allowlisted HTML body.
3. `media-split`: 2-column image + text with left/right `select`.
4. `card-grid`: `repeater` of title, text, image, link.
5. `category-products`: loops `{{#category.products}}` so adding a product updates the category page automatically.
6. `product-header`: binds `{{product.name}}`, `{{product.price}}`, `{{product.sku}}`, and main image; editors still place extra story/FAQ blocks below it.

---

## 6. Compiler Architecture (`src/compiler.php`)

### Atomic File Write Helper

```php
<?php
declare(strict_types=1);

function writeFileAtomic(string $targetPath, string $contents): void
{
    $dir = dirname($targetPath);
    if (!is_dir($dir) && !mkdir($dir, 0755, true) && !is_dir($dir)) {
        throw new RuntimeException('Cannot create directory: ' . $dir);
    }

    $tmpPath = $dir . '/.' . basename($targetPath) . '.tmp.' . getmypid() . '.' . bin2hex(random_bytes(4));
    if (file_put_contents($tmpPath, $contents, LOCK_EX) === false) {
        throw new RuntimeException('Failed writing temp file: ' . $tmpPath);
    }

    if (!rename($tmpPath, $targetPath)) {
        @unlink($tmpPath);
        throw new RuntimeException('Failed renaming temp file to: ' . $targetPath);
    }
}
```

### Build Lock
Wrap every publish or dependency rebuild in `flock($fp, LOCK_EX)` on `storage/locks/build.lock`. Two editors saving at once will queue cleanly instead of clobbering `dist/routes.json`.

### Step-by-Step `compilePage(int $pageId, bool $draft = false)`
1. Fetch `pages` row.
2. Load context:
   - If `page_type = 'category'`, fetch category + active products ordered by `sort_order, id`.
   - If `page_type = 'product'`, fetch product + parent category.
3. Build header and footer HTML from `nav_items` joined to `routes.path` (fallback to `external_url`). Keep your exact Bootstrap `<nav>` wrapper and custom JS hooks.
4. Fetch visible `page_blocks` joined to `blocks` ordered by `sort_order, id`.
5. Collect unique `block_id`s used on the page:
   - For each block with non-empty `css`, compute `substr(sha1($css), 0, 8)`, write `dist/assets/blocks/{slug}.{hash}.css` if missing.
   - Do the same for `js` -> `dist/assets/blocks/{slug}.{hash}.js`.
   - Emit each `<link rel="stylesheet">` once in `<head>` and each `<script defer>` once before `</body>`.
6. Render each block instance and concatenate into `<main>`.
7. Wrap in layout shell (Bootstrap CSS, `/assets/css/custom.css`, deduplicated block CSS, navbar, `<main>`, footer, Bootstrap JS, `/assets/js/navbar.js`, deduplicated block JS).
8. Write atomically to `dist/pages/page-{id}.html` (or `dist/previews/page-{id}.draft.html` when `$draft === true`).

### Dependency Rebuild Matrix

| Trigger | Action |
|---|---|
| Save draft in Page Builder | `compilePage($pageId, draft: true)` |
| Publish page | `compilePage($pageId, draft: false)` + `rebuildRoutesJson()` |
| Update product in MySQL | Rebuild that product's page + its category page |
| Add or deactivate product | Rebuild its category page (+ product page + `routes.json`) |
| Edit `nav_items` | Rebuild all `status = 'published'` pages |
| Edit a block's HTML/CSS/JS | Save `block_revisions`, then rebuild all published pages referencing `block_id` |
| Rename category slug `/category1` -> `/tools` | Update category route, update child product routes `/tools/...`, insert `301` redirects for old paths, rebuild `routes.json`, rebuild published pages (navbar) |
| Delete / unpublish page | Remove from `routes.json`, unlink `dist/pages/page-{id}.html` |

### Pruning Old Hashed Block Assets
After a full or block rebuild, scan referenced filenames in `dist/pages/*.html` and delete unreferenced `dist/assets/blocks/*` files older than 24 hours (grace window avoids 404s for cached HTML).

---

## 7. Admin Screens & Workflows

### Auth & Baseline Security
- Passwords hashed with `password_hash($pw, PASSWORD_DEFAULT)`.
- `session_regenerate_id(true)` on login; `HttpOnly`, `SameSite=Lax`, `Secure` cookies.
- CSRF token checked on every `POST`.
- `PDO` prepared statements everywhere (`EMULATE_PREPARES => false`).
- Media uploads: verify MIME with `finfo`, allow `image/jpeg`, `image/png`, `image/webp`, rename to random hex, reject SVG uploads from `editor` accounts.

### Screen 1: Page Builder (`/admin/page-builder.php?page_id=...`)
- Edit `title` and `meta_description`.
- Add block from library modal/drawer.
- Auto-generated form from `schema_json` (including add/remove/move for `repeater`).
- Per-block controls: Move Up, Move Down, Hide/Show, Duplicate, Delete.
- Buttons: **Save Draft**, **Preview** (opens clean URL + `?preview=1`), **Publish**.

### Screen 2: Block Builder (`/admin/blocks.php`, `developer` only)
- Tabs: `HTML Template`, `CSS`, `JS`, `Schema JSON`.
- Use CodeMirror or Ace for syntax highlighting.
- Validate `schema_json` before saving.
- Validate placeholder syntax (`{{...}}`, balanced `{{#...}}` / `{{/...}}`).
- Insert previous version into `block_revisions` before overwriting.
- Show count of affected published pages before clicking **Save & Rebuild Affected Pages**.
- Include a **Rollback** button per revision.

### Screen 3: Navigation Editor (`/admin/nav.php`)
- Switch between `header` and `footer`.
- Limit dropdown nesting to 1 level (`parent_id`) to match Bootstrap navbar behavior cleanly.
- Link type radio: **Internal route** (`route_id`, auto-updates on slug rename) vs **External URL**.
- **Save & Rebuild Navbar** recompiles published pages.

### Screen 4: Routes & Redirects (`/admin/routes.php`)
- Searchable table of paths, targets, and `301`/`302` redirects.
- Slug edit form runs normalization, reserved-prefix check, and collision check.
- Warn when renaming a category slug because child product URLs move with it.
- Prevent redirect loops (`A -> B -> A`) and chains longer than 1 hop (rewrite `old -> A` to `old -> B`).

---

## 8. Dynamic Features on a Static Site

Static HTML works best when interactive state stays separate:
- **Contact forms**: POST to `/api/contact.php`, fetch a short-lived token via `fetch('/api/token.php')`, never bake a session CSRF token into `dist/pages/*.html`.
- **Cart / account badge**: hydrate via `fetch('/api/session-summary.php')` after load.
- **Search**: query MySQL via `/api/search.php?q=...` (or generate `dist/search-index.json` if catalog is small).
- **`/sitemap.xml`**: generate atomically into `dist/sitemap.xml` on route changes and serve it from `index.php`.

---

## 9. Step-by-Step Build Order

### Phase 1 — Schema, Backfill, Custom Router (Days 1–2)
- Run SQL migrations and backfill `pages`, `categories`, `products`, and `routes`.
- Add `.htaccess` (or Nginx config) and `index.php`.
- Seed a minimal `dist/routes.json` and test `/`, `/category1`, `/category1/category1_product1`, trailing-slash `301`, and `404`.
- Confirm `/dist/pages/page-1.html` returns `403`.

### Phase 2 — Template Engine & Atomic Compiler (Days 3–5)
- Implement `src/template.php` (escaped fields, allowlisted `richtext`, repeaters, catalog context).
- Implement `src/compiler.php` (`flock`, `writeFileAtomic`, hashed block assets, `routes.json`).
- Seed the 6 starter blocks.
- Compile existing homepage, categories, and products from CLI (`php bin/rebuild-all.php`).

### Phase 3 — Auth, Media, Page Builder (Days 6–9)
- Build login, role checks, and CSRF middleware.
- Build `/admin/media.php` upload + picker.
- Build `/admin/page-builder.php` with draft preview and publish.

### Phase 4 — Navigation & Routes (Days 10–11)
- Build `/admin/nav.php` wired to existing Bootstrap navbar markup.
- Build `/admin/routes.php` with category-cascade slug renames and automatic `301`s.

### Phase 5 — Developer Block Builder & Hardening (Days 12–14)
- Build `/admin/blocks.php` with `block_revisions`, affected-page count, and rollback.
- Add product save hook so catalog updates recompile product + category pages.
- Run verification checklist before cutover.

---

## 10. Pre-Launch Verification Checklist

- [ ] `/` returns `200` with no `.html` or `.php` in URL.
- [ ] `/category1` and `/category1/category1_product1` return `200`.
- [ ] `/category1/` redirects `301` to `/category1`.
- [ ] Direct request to `/dist/routes.json` or `/dist/pages/page-1.html` is blocked.
- [ ] Uploading a `.php` file disguised as `.jpg` in `/admin/media.php` is rejected.
- [ ] `<script>alert(1)</script>` entered into a `text` block field renders escaped.
- [ ] Placing the same block 3 times on one page emits its CSS and JS once.
- [ ] Renaming `/category1` updates child product routes, header nav links, and creates `301`s.
- [ ] Logged-out visit to `?preview=1` serves the published page, not the draft.
- [ ] Two concurrent publishes do not corrupt `dist/routes.json`.
