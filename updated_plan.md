# Custom Compiled Flask + MySQL + Tailwind Platform — Implementation Plan

## 1. Architecture & Runtime Split

One modular **Python + Flask + MySQL** platform with shared business entities (`companies`, `users`, `products`, `documents`), **Tailwind v4** compiled on publish for the public site, and **`public/index.php`** streaming static HTML for public traffic.

### Modules
| Module | Prefix | Audience | Output |
| :--- | :--- | :--- | :--- |
| Public site | `/`, `/category1`, `/category1/category1_product1` | Anonymous | Compiled HTML + `site.<hash>.css` |
| CMS | `/admin/cms/*` | `editor`, `developer` | Rebuilds `dist/` + CSS |
| Billing | `/admin/billing/*` | `admin`, `finance` | Quotes, invoices, *avoirs*, archived PDFs |
| Analysis | `/admin/analysis/*` | `analyst`, `reviewer` | Samples, `.xlsx` imports, editable reports, PDFs |
| Kits & vials | `/admin/kits/*` | `ops`, `admin` | Orders, production lots, vials, shipments |
| Customer portal | `/portal/*` | `client_user` | Released reports, invoices, kit status, charts |

### Core Decisions
1. **MySQL is the source of truth** for CMS content, catalog, billing, analysis, and kits.
2. **Public pages are compiled**: `public/index.php` reads `dist/routes.json` and streams `dist/pages/page-*.html`. Normal visits never touch Flask, `gunicorn`, or MySQL.
3. **Standalone Tailwind CLI (`tailwindcss`)**: no `node_modules` needed on the VPS. Emits one hashed `public/assets/site.<hash>.css`.
4. **Separate `print.css` for A4 PDFs**: WeasyPrint renders quotes, invoices, and HPLC/bio reports from `@page { size: A4; }` CSS instead of Tailwind v4.
5. **Two-layer blocks** shared by web and A4 (`target = 'web' | 'print_a4'`): `blocks` holds structure; `page_blocks` / document sections hold content.
6. **Vue.js stays optional**: server-rendered Jinja2 handles `/admin`; mount a Vue island on `/admin/cms/page-builder` only when nested repeaters, drag-and-drop, or undo/redo earn it.

### Hosting Requirement
VPS with Nginx + PHP-FPM + `gunicorn` (`systemd`). On shared PHP hosting without WSGI, use the PHP-only plan.

---

## 2. Directory Layout

```text
/var/www/site/
├── public/                       # Web root
│   ├── index.php                 # Public custom router
│   ├── assets/
│   │   ├── site.<hash>.css       # Compiled Tailwind v4 bundle
│   │   ├── css/custom.css        # Custom rules (e.g. navbar edge cases)
│   │   ├── js/navbar.js          # Existing navbar JS
│   │   └── blocks/               # Rare per-block hashed JS (and optional CSS)
│   └── uploads/                  # Public CMS media only (no private PDFs)
├── dist/                         # Outside web root
│   ├── routes.json
│   ├── sitemap.xml
│   ├── 404.html
│   ├── pages/page-1.html
│   └── previews/page-1.draft.html
├── storage/                      # Outside web root (never public)
│   ├── locks/build.lock
│   ├── build/block_templates.html
│   ├── imports/                  # Raw .xlsx files + SHA-256
│   └── documents/                # Archived invoice & report PDFs (X-Accel-Redirect)
└── cms/
    ├── wsgi.py
    ├── manage.py
    ├── styles/
    │   ├── input.css             # Tailwind v4 entry
    │   └── print.css             # A4 WeasyPrint stylesheet
    ├── blueprints/               # Versioned Excel import YAML/JSON specs
    └── app/
        ├── db.py
        ├── auth.py               # Internal roles + client company_id scoping
        ├── slugs.py
        ├── sanitize.py           # nh3 allowlist + URL checks
        ├── renderer.py           # Placeholder + repeater renderer
        ├── tailwind.py           # Standalone CLI runner + asset pruner
        ├── compiler.py           # HTML -> Tailwind -> final swap under flock
        ├── importer.py           # row_records & key_value_columns parser
        ├── pdf.py                # WeasyPrint + SHA-256 archiving
        ├── routes_admin.py
        ├── routes_billing.py
        ├── routes_analysis.py
        ├── routes_kits.py
        └── routes_portal.py
```

---

## 3. MySQL Schema

InnoDB, `utf8mb4_unicode_ci`. Keep existing `products` columns and extend them.

### 3.1 Identity & Companies
```sql
CREATE TABLE companies (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(190) NOT NULL,
  siren VARCHAR(9) NULL,
  siret VARCHAR(14) NULL,
  vat_number VARCHAR(32) NULL,
  billing_address TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE users (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(190) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role ENUM('editor','developer','analyst','reviewer','finance','ops','admin','client_user') NOT NULL,
  company_id INT UNSIGNED NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_users_company FOREIGN KEY (company_id) REFERENCES companies(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 3.2 CMS, Catalog & Routing
```sql
CREATE TABLE pages (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(190) NOT NULL,
  meta_description VARCHAR(320) NOT NULL DEFAULT '',
  page_type ENUM('standard','home','category','product','not_found') NOT NULL DEFAULT 'standard',
  status ENUM('draft','published') NOT NULL DEFAULT 'draft',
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
  target_type ENUM('page','category','product','redirect') NOT NULL,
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
  target ENUM('web','print_a4') NOT NULL DEFAULT 'web',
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
  KEY idx_page_blocks_page_order (page_id, sort_order),
  KEY idx_page_blocks_block (block_id),
  CONSTRAINT fk_page_blocks_page FOREIGN KEY (page_id) REFERENCES pages(id) ON DELETE CASCADE,
  CONSTRAINT fk_page_blocks_block FOREIGN KEY (block_id) REFERENCES blocks(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE nav_items (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  location ENUM('header','footer') NOT NULL DEFAULT 'header',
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

### 3.3 Quotes, Invoices & Credit Notes (*Avoirs*)
```sql
CREATE TABLE billing_documents (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  doc_type ENUM('quote','invoice','credit_note') NOT NULL,
  doc_number VARCHAR(40) NULL UNIQUE,
  status ENUM('draft','issued','paid','cancelled') NOT NULL DEFAULT 'draft',
  company_id INT UNSIGNED NOT NULL,
  related_doc_id INT UNSIGNED NULL,
  issue_date DATE NULL,
  due_date DATE NULL,
  subtotal_ht DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  vat_total DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  total_ttc DECIMAL(12,2) NOT NULL DEFAULT 0.00,
  snapshot_json JSON NULL,
  pdf_path VARCHAR(255) NULL,
  pdf_sha256 CHAR(64) NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_billing_company FOREIGN KEY (company_id) REFERENCES companies(id),
  CONSTRAINT fk_billing_related FOREIGN KEY (related_doc_id) REFERENCES billing_documents(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE billing_lines (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  document_id INT UNSIGNED NOT NULL,
  description VARCHAR(255) NOT NULL,
  quantity DECIMAL(10,3) NOT NULL DEFAULT 1.000,
  unit_price_ht DECIMAL(12,2) NOT NULL,
  vat_rate DECIMAL(5,2) NOT NULL DEFAULT 20.00,
  sort_order INT NOT NULL DEFAULT 0,
  CONSTRAINT fk_billing_lines_doc FOREIGN KEY (document_id) REFERENCES billing_documents(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
- Assign `doc_number` only on `issued`, inside a transaction, with gap-free sequences per type/year.
- Never mutate an `issued` invoice; issue a `credit_note` (*avoir*) and a replacement invoice.

### 3.4 Analysis, Excel Imports & Reports
```sql
CREATE TABLE samples (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  company_id INT UNSIGNED NOT NULL,
  sample_code VARCHAR(80) NOT NULL UNIQUE,
  client_ref VARCHAR(120) NOT NULL DEFAULT '',
  matrix VARCHAR(120) NOT NULL DEFAULT '',
  received_at DATETIME NULL,
  status ENUM('received','in_analysis','reported','archived') NOT NULL DEFAULT 'received',
  CONSTRAINT fk_samples_company FOREIGN KEY (company_id) REFERENCES companies(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE import_runs (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  blueprint_name VARCHAR(80) NOT NULL,
  blueprint_version INT UNSIGNED NOT NULL,
  file_path VARCHAR(255) NOT NULL,
  file_sha256 CHAR(64) NOT NULL,
  status ENUM('staged','committed','rejected') NOT NULL DEFAULT 'staged',
  staged_json JSON NOT NULL,
  warnings_json JSON NOT NULL,
  created_by INT UNSIGNED NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE analysis_results (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  sample_id INT UNSIGNED NOT NULL,
  import_run_id INT UNSIGNED NULL,
  run_label VARCHAR(80) NOT NULL DEFAULT 'run-1',
  analyte VARCHAR(120) NOT NULL,
  value_num DECIMAL(18,6) NULL,
  value_raw VARCHAR(64) NOT NULL,
  unit VARCHAR(40) NOT NULL DEFAULT '',
  qualifier ENUM('exact','lt_loq','gt_uloq','nd','blq') NOT NULL DEFAULT 'exact',
  measured_at DATETIME NULL,
  KEY idx_results_sample_analyte (sample_id, analyte),
  CONSTRAINT fk_results_sample FOREIGN KEY (sample_id) REFERENCES samples(id),
  CONSTRAINT fk_results_import FOREIGN KEY (import_run_id) REFERENCES import_runs(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE analysis_reports (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  company_id INT UNSIGNED NOT NULL,
  sample_id INT UNSIGNED NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  status ENUM('draft','in_review','released','superseded') NOT NULL DEFAULT 'draft',
  snapshot_json JSON NOT NULL,
  narrative_html MEDIUMTEXT NOT NULL,
  pdf_path VARCHAR(255) NULL,
  pdf_sha256 CHAR(64) NULL,
  released_at DATETIME NULL,
  KEY idx_reports_company_status (company_id, status),
  CONSTRAINT fk_reports_company FOREIGN KEY (company_id) REFERENCES companies(id),
  CONSTRAINT fk_reports_sample FOREIGN KEY (sample_id) REFERENCES samples(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 3.5 Kits, Production Batches & Vials
```sql
CREATE TABLE kit_orders (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  company_id INT UNSIGNED NOT NULL,
  order_ref VARCHAR(80) NOT NULL UNIQUE,
  status ENUM('ordered','queued','producing','qc_pending','ready','shipped','delivered') NOT NULL DEFAULT 'ordered',
  target_ship_date DATE NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_kit_orders_company FOREIGN KEY (company_id) REFERENCES companies(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE production_batches (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  lot_code VARCHAR(80) NOT NULL UNIQUE,
  kit_order_id INT UNSIGNED NULL,
  qc_sample_id INT UNSIGNED NULL,
  status ENUM('queued','producing','qc_pending','released','rejected') NOT NULL DEFAULT 'queued',
  started_at DATETIME NULL,
  released_at DATETIME NULL,
  CONSTRAINT fk_batches_order FOREIGN KEY (kit_order_id) REFERENCES kit_orders(id),
  CONSTRAINT fk_batches_qc_sample FOREIGN KEY (qc_sample_id) REFERENCES samples(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE vials (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  batch_id INT UNSIGNED NOT NULL,
  vial_code VARCHAR(80) NOT NULL UNIQUE,
  volume_ul DECIMAL(10,2) NULL,
  storage_temp_c DECIMAL(5,1) NULL,
  expires_on DATE NULL,
  CONSTRAINT fk_vials_batch FOREIGN KEY (batch_id) REFERENCES production_batches(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 4. Tailwind v4 Compilation Pipeline

### `cms/styles/input.css`
```css
@import "tailwindcss";
@source "../../dist/pages/*.html";
@source "../app/templates/site/*.html";
@source "../../storage/build/block_templates.html";
```

### Exact Build Order Inside `build.lock`
Order matters: Tailwind must see every class before `site.<hash>.css` is named.

1. Acquire `fcntl.flock(LOCK_EX)` on `storage/locks/build.lock`.
2. Dump all `blocks.html_template` rows (`target = 'web'`) to `storage/build/block_templates.html`.
3. Render all affected pages into `dist/pages/page-*.html` using a placeholder token `__SITE_CSS__`.
4. Run standalone `tailwindcss -i styles/input.css -o public/assets/.site.tmp.css --minify` (`timeout=30`).
5. Hash output -> `public/assets/site.<sha1[:8]>.css` and swap with `os.replace()`.
6. Replace `__SITE_CSS__` with `/assets/site.<hash>.css` and atomically swap each page.
7. Rebuild `dist/routes.json` and `dist/sitemap.xml`.

### `cms/app/tailwind.py`
```python
from __future__ import annotations

import hashlib
import os
import subprocess
from pathlib import Path


def build_tailwind_css(tailwind_bin: Path, input_css: Path, out_dir: Path) -> str:
    out_dir.mkdir(parents=True, exist_ok=True)
    tmp_out = out_dir / f".site.tmp.{os.getpid()}.css"
    subprocess.run(
        [str(tailwind_bin), "-i", str(input_css), "-o", str(tmp_out), "--minify"],
        check=True,
        timeout=30,
    )
    css = tmp_out.read_text(encoding="utf-8")
    digest = hashlib.sha1(css.encode("utf-8")).hexdigest()[:8]
    filename = f"site.{digest}.css"
    os.replace(tmp_out, out_dir / filename)
    return filename
```

### Tailwind Rules for Block Authors
- **No interpolated utility names**: never write `bg-{{color}}-500`. Use `select` options with full class names (`bg-emerald-600`, `bg-slate-900`).
- **Do not scan `content_json`**: prose words would bloat CSS.
- **Draft saves**: reuse the latest `site.<hash>.css` so draft clicks stay fast; rebuild Tailwind on publish, block-template save, or nav edit.
- **Migration rule**: never load Bootstrap and Tailwind on the same public page. Migrate public pages first; leave `/admin` on one consistent stylesheet.
- **Pruning**: delete unreferenced `site.*.css` files older than 24 hours.

---

## 5. Public Router & Private Downloads

### Nginx
```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/site/public;
    client_max_body_size 20M;

    location ~ ^/(admin|portal) {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Internal-only PDF delivery authorized by Flask
    location /_protected_docs/ {
        internal;
        alias /var/www/site/storage/documents/;
    }

    location /assets/  { expires 7d; try_files $uri =404; }
    location /uploads/ { expires 7d; try_files $uri =404; }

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
- `public/index.php` keeps the exact behavior from the previous plan: canonicalize trailing slashes (`301`), serve `/sitemap.xml`, check `dist/routes.json`, validate HMAC cookie `cms_preview` for `?preview=1`, set `ETag`/`Last-Modified`, and `readfile()`.
- Never store invoices, `.xlsx` files, or lab PDFs under `public/uploads/`. Flask checks `user.company_id` (and `status = 'released'` for `client_user`), then returns `X-Accel-Redirect: /_protected_docs/<rel_path>`.

---

## 6. Excel Blueprint Importer (`cms/app/importer.py`)

Store one versioned YAML/JSON file per instrument or bench layout in `cms/blueprints/`.

### Orientation 1: `row_records`
```yaml
name: hplc_empower_peaks
version: 1
orientation: row_records
sheet: 0
header_row: 1
decimal_separator: ","
columns:
  sample_code: SampleName
  analyte: Component
  value: Area
  unit: Units
```

### Orientation 2: `key_value_columns`
```yaml
name: bio_plate_summary
version: 1
orientation: key_value_columns
sheet: "Summary"
label_col: A
sample_code_row: 1
first_data_col: B
decimal_separator: "."
rows:
  concentration: "Conc (ng/mL)"
  recovery: "Recovery (%)"
```

### Import Rules
1. Save raw `.xlsx` under `storage/imports/` and record `file_sha256` + `blueprint_version`.
2. Parse non-numeric tokens (`<LOQ`, `BLQ`, `ND`) into `qualifier` + `value_raw` with `value_num = NULL`.
3. Write to `import_runs` with `status = 'staged'` and show unknown `sample_code`s, missing units, and duplicate `(sample_id, run_label, analyte)` warnings.
4. Commit to `analysis_results` only after explicit analyst confirmation.

---

## 7. A4 Templates, Editable Reports & WeasyPrint

1. Build A4 templates with the same block model (`target = 'print_a4'`): letterhead, sample metadata, results table, chromatogram image, interpretation, signature.
2. Style with `cms/styles/print.css` (`@page { size: A4; margin: 18mm 15mm; }`, explicit table borders, `break-inside: avoid` on blocks)—not Tailwind v4.
3. On report creation, freeze measured values into `analysis_reports.snapshot_json`.
4. Let analysts edit `narrative_html` (sanitized with `nh3`), not measured `analysis_results` rows. If a measurement is wrong, fix/re-import the data and create report `version + 1` (marking the prior version `superseded`).
5. On release, render PDF with WeasyPrint, store under `storage/documents/reports/`, save `pdf_sha256`, and set `status = 'released'`.

---

## 8. Customer Portal Guardrails

- Scope **every** SQL query for `client_user` with `WHERE company_id = %s` from the session.
- Show only `analysis_reports.status = 'released'`.
- Render trend and batch charts from `analysis_results` (`value_num IS NOT NULL`), displaying `qualifier` badges for `<LOQ`/`ND` points instead of plotting zeros.
- Link kit `production_batches.qc_sample_id` to internal QC runs without exposing internal-only runs in `/portal`.

---

## 9. Build Order

1. **Auth, `companies`, `X-Accel-Redirect`** (Days 1–3): role checks, `company_id` isolation, private document downloads.
2. **Excel importer + staging UI** (Days 4–7): `row_records` + `key_value_columns`, French decimal handling, `<LOQ`/`ND`.
3. **A4 blocks + WeasyPrint + narrative editor** (Days 8–12): replace Python -> Word -> PDF workflow.
4. **CMS + Tailwind v4 + `index.php`** (Days 13–18): schema, backfill, standalone `tailwindcss`, `build.lock`, nav/routes.
5. **Quotes, invoices, *avoirs*** (Days 19–23): sequential numbering, frozen snapshots, archived PDFs.
6. **Customer portal** (Days 24–27): released reports, invoices, charts from `analysis_results`.
7. **Kits & vials** (Days 28–31): orders, long-lead batches, vial serials, QC link.

---

## 10. Verification Checklist

- [ ] `/`, `/category1`, `/category1/category1_product1` stream from `dist/` with no `.html`/`.php`.
- [ ] Publish renders HTML before running `tailwindcss` and writes `site.<hash>.css`.
- [ ] No public page loads both Bootstrap and Tailwind.
- [ ] `client_user` from Company A gets `404`/`403` on Company B's report and PDF URL.
- [ ] Draft and staged imports never appear in `/portal`.
- [ ] `<LOQ` imports with `value_num = NULL` and does not plot as `0`.
- [ ] Issued invoice rejects edits and requires a `credit_note` (*avoir*).
- [ ] Archived PDFs match their stored `pdf_sha256`.
