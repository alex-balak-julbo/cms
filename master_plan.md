# Master Platform Plan — CMS, Billing, Analysis, Kits & Customer Portal

## 1. Platform Overview

One modular **Python (Flask) + MySQL** application with shared business records (`companies`, `users`, `products`, `audit_events`) and a thin **`public/index.php`** router serving compiled static HTML + **Tailwind v4** CSS for the public website.

### Module Map
| Module | URL prefix | Users | Primary output |
| :--- | :--- | :--- | :--- |
| Public website | `/`, `/category1`, `/category1/category1_product1` | Public | Compiled HTML + `site.<hash>.css` |
| CMS | `/admin/cms` | `editor`, `developer` | Compiled pages, nav, routes |
| Billing | `/admin/billing` | `finance`, `admin` | Quotes, invoices, *avoirs*, archived PDFs |
| Analysis | `/admin/analysis` | `analyst`, `reviewer` | Samples, `.xlsx` staging, A4 reports, PDFs |
| Kits & vials | `/admin/kits` | `ops`, `admin` | Kit orders, production lots, vial serials |
| Customer portal | `/portal` | `client_user` | Released reports, invoices, kit status, charts |

### Shared Rules Across Every Module
1. **Single tenant key for external access**: every `client_user` belongs to one `company_id`. Every `/portal` query filters by `session.company_id`.
2. **Public vs. private files**: public CMS images live in `public/uploads/`. Invoices, `.xlsx` files, and analysis PDFs live in `storage/` and stream via Nginx `X-Accel-Redirect` after Flask checks permissions.
3. **One block concept, two targets**: `target = 'web'` compiles with Tailwind v4; `target = 'print_a4'` renders with WeasyPrint and `print.css`.
4. **Snapshots over live templates**: issued invoices and released reports store frozen JSON + archived PDF + `sha256`. Later template edits never rewrite history.
5. **No `eval()`**: block templates use `{{field}}`, `{{product.*}}` / `{{category.*}}`, and `{{#items}}...{{/items}}`. Rich text is cleaned with `nh3`.

---

## 2. Directory Layout

```text
/var/www/site/
├── public/
│   ├── index.php                     # Clean-URL router over dist/routes.json
│   ├── assets/
│   │   ├── site.<hash>.css           # Compiled Tailwind v4 bundle
│   │   ├── css/custom.css            # Rare overrides (e.g. navbar edge cases)
│   │   ├── js/navbar.js              # Navbar behavior
│   │   └── blocks/                   # Hashed per-block JS
│   └── uploads/                      # Public CMS images only
├── dist/                             # Outside web root
│   ├── routes.json
│   ├── sitemap.xml
│   ├── 404.html
│   ├── pages/page-1.html
│   └── previews/page-1.draft.html
├── storage/                          # Outside web root
│   ├── locks/build.lock
│   ├── build/block_templates.html
│   ├── imports/                      # Raw .xlsx files
│   └── documents/
│       ├── billing/
│       └── reports/
└── cms/
    ├── wsgi.py
    ├── manage.py
    ├── styles/
    │   ├── input.css                 # Tailwind v4 entry
    │   └── print.css                 # WeasyPrint A4 stylesheet
    ├── blueprints/                   # Versioned Excel import specs
    └── app/
        ├── db.py
        ├── auth.py
        ├── audit.py
        ├── slugs.py
        ├── sanitize.py
        ├── renderer.py
        ├── tailwind.py
        ├── compiler.py
        ├── importer.py
        ├── pdf.py
        ├── routes_cms.py
        ├── routes_billing.py
        ├── routes_analysis.py
        ├── routes_kits.py
        └── routes_portal.py
```

---

## 3. Shared Core (Auth, Companies, Audit)

```sql
CREATE TABLE companies (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(190) NOT NULL,
  siren VARCHAR(9) NULL,
  siret VARCHAR(14) NULL,
  vat_number VARCHAR(32) NULL,
  billing_address TEXT NOT NULL,
  shipping_address TEXT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE users (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(190) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role ENUM('editor','developer','analyst','reviewer','finance','ops','admin','client_user') NOT NULL,
  company_id INT UNSIGNED NULL,
  is_active TINYINT(1) NOT NULL DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_users_company FOREIGN KEY (company_id) REFERENCES companies(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE audit_events (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  actor_user_id INT UNSIGNED NULL,
  entity_type VARCHAR(60) NOT NULL,
  entity_id INT UNSIGNED NOT NULL,
  action VARCHAR(60) NOT NULL,
  meta_json JSON NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  KEY idx_audit_entity (entity_type, entity_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Access Rules
- `admin` accesses internal modules; keep `developer` explicit for editing block HTML/CSS/JS.
- `client_user` must have `company_id IS NOT NULL`; reject login if missing.
- Every state-changing `POST`/`PUT`/`DELETE` verifies a session CSRF token.
- Log `audit_events` for: page publish, block code edit, invoice issue, *avoir* creation, Excel import commit, report release, batch QC release.

---

## 4. Module 1 — Public Website & Compiled CMS

### Scope
- Non-coders compose pages from blocks, edit header/footer menus, and rename slugs.
- Developers edit block templates (`html_template`, `css`, `js`, `schema_json`) with revision rollback.
- Existing `products` table stays in MySQL and feeds category grids and product headers.

### Tables
`pages`, `categories`, `routes`, `blocks`, `block_revisions`, `page_blocks`, `nav_items`, `media`, plus `ALTER TABLE products` adding `category_id`, `slug`, `page_id`, `is_active`.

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

### Compile Pipeline (Under `storage/locks/build.lock`)
1. Dump `blocks.html_template` (`target = 'web'`) to `storage/build/block_templates.html`.
2. Render affected pages with `__SITE_CSS__` placeholder.
3. Run standalone `tailwindcss -i styles/input.css -o public/assets/.site.tmp.css --minify`.
4. Hash to `public/assets/site.<sha1[:8]>.css`, swap with `os.replace()`.
5. Inject `/assets/site.<hash>.css`, atomically swap `dist/pages/page-*.html`.
6. Rebuild `dist/routes.json` and `dist/sitemap.xml`.

### Routing & Preview
- `public/index.php` canonicalizes trailing slashes (`301`), looks up `dist/routes.json`, sets `ETag`/`Last-Modified`, and calls `readfile()`.
- Draft `?preview=1` works only when `cms_preview` HMAC cookie matches `PREVIEW_HMAC_SECRET`.
- Renaming `/category1` cascades to `/category1/*` product routes, adds `301`s, collapses redirect chains (`old -> A -> B` becomes `old -> B`), and rebuilds the navbar.

---

## 5. Module 2 — Private Document Area (Quotes, Invoices, *Avoirs*)

### Workflow
1. Create `quote` (`status = 'draft'`) with lines linked optionally to a `product_id`, `sample_id`, or `kit_order_id`.
2. Issue quote -> assigns `DEV-2026-0001`, freezes `snapshot_json`, renders A4 PDF via WeasyPrint, stores `pdf_path` + `pdf_sha256`.
3. Convert accepted quote -> creates draft `invoice` with copied lines and `related_doc_id`.
4. Issue invoice -> assigns `FAC-2026-0001` inside a transaction (gap-free sequence), freezes seller/buyer details (name, address, SIREN/SIRET, VAT), totals HT/TVA/TTC, payment terms, and archives PDF.
5. Corrections after issue -> block edits; create `credit_note` (`AV-2026-0001`) referencing the invoice, then issue a new invoice.

### Tables
```sql
CREATE TABLE doc_sequences (
  seq_key VARCHAR(32) PRIMARY KEY,
  last_value INT UNSIGNED NOT NULL DEFAULT 0
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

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
  linked_type ENUM('none','product','sample','kit_order') NOT NULL DEFAULT 'none',
  linked_id INT UNSIGNED NULL,
  sort_order INT NOT NULL DEFAULT 0,
  CONSTRAINT fk_billing_lines_doc FOREIGN KEY (document_id) REFERENCES billing_documents(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### France B2B Note
Keep structured header and line fields clean (seller/buyer SIREN, VAT rates per line, totals, document links) so adding structured e-invoice export later does not require parsing PDFs.

---

## 6. Module 3 — A4 Template Builder

Replaces Python -> Word `.docx` -> PDF with HTML + CSS rendered by WeasyPrint.

### How It Works
- Developers manage `blocks` with `target = 'print_a4'` (letterhead, metadata grid, HPLC/bio results table, chromatogram image, narrative block, signature/footer).
- `document_templates` stores an ordered list of A4 block IDs and default layout settings (`quote`, `invoice`, `credit_note`, `analysis_report`).
- Styled by `cms/styles/print.css`, not Tailwind v4:
  - `@page { size: A4; margin: 18mm 15mm 20mm 15mm; }`
  - Running header/footer via `@top-left` / `@bottom-right` (`counter(page) " / " counter(pages)`).
  - `thead { display: table-header-group; }` for multi-page result tables.
  - `break-inside: avoid;` on summary cards and signature blocks.

```sql
CREATE TABLE document_templates (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  slug VARCHAR(80) NOT NULL UNIQUE,
  name VARCHAR(120) NOT NULL,
  doc_family ENUM('quote','invoice','credit_note','analysis_report') NOT NULL,
  layout_json JSON NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 7. Module 4 — Private Analysis Portal (HPLC & Bio)

### End-to-End Flow
1. **Sample intake**: register `samples` row linked to `company_id` (`sample_code`, `client_ref`, `matrix`, `received_at`).
2. **Excel upload & staging**: pick a blueprint, upload `.xlsx`, archive raw file + `file_sha256`, parse into `import_runs` (`status = 'staged'`).
3. **Review warnings**: flag unknown `sample_code`, unparseable cells, missing units, or duplicate `(sample_id, run_label, analyte)`.
4. **Commit**: insert normalized rows into `analysis_results` (preserving `run_label` so re-injections never overwrite earlier runs).
5. **Draft report**: pick a `document_templates` layout -> freeze measured rows into `analysis_reports.snapshot_json`.
6. **Rich-text editing**: analyst edits `narrative_html` (conclusions, deviations, context), sanitized with `nh3`. Measured values stay read-only; if a measurement is wrong, fix/re-import `analysis_results` and create `version + 1`.
7. **Release**: reviewer approves -> WeasyPrint builds PDF -> saved to `storage/documents/reports/` with `pdf_sha256` -> `status = 'released'` (prior version becomes `superseded`).

### Tables
```sql
CREATE TABLE samples (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  company_id INT UNSIGNED NOT NULL,
  sample_code VARCHAR(80) NOT NULL UNIQUE,
  client_ref VARCHAR(120) NOT NULL DEFAULT '',
  matrix VARCHAR(120) NOT NULL DEFAULT '',
  received_at DATETIME NULL,
  is_internal_qc TINYINT(1) NOT NULL DEFAULT 0,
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
  template_id INT UNSIGNED NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  status ENUM('draft','in_review','released','superseded') NOT NULL DEFAULT 'draft',
  snapshot_json JSON NOT NULL,
  narrative_html MEDIUMTEXT NOT NULL,
  pdf_path VARCHAR(255) NULL,
  pdf_sha256 CHAR(64) NULL,
  released_at DATETIME NULL,
  KEY idx_reports_company_status (company_id, status),
  CONSTRAINT fk_reports_company FOREIGN KEY (company_id) REFERENCES companies(id),
  CONSTRAINT fk_reports_sample FOREIGN KEY (sample_id) REFERENCES samples(id),
  CONSTRAINT fk_reports_template FOREIGN KEY (template_id) REFERENCES document_templates(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Excel Blueprint Spec (`cms/blueprints/*.yaml`)
- `orientation: row_records`: header row + one observation per row below.
- `orientation: key_value_columns`: field names in column A + samples/replicates across columns B, C, D….
- Required keys: `name`, `version`, `sheet`, `decimal_separator` (`,` or `.`), stop condition, and mapping to `sample_code`, `analyte`, `value`, `unit`.
- Value parser maps `<LOQ`, `BLQ`, `ND`, `>ULOQ` to `qualifier` + `value_raw` with `value_num = NULL`.

---

## 8. Module 5 — Kits, Long-Lead Batches & Vials

Separates what the client ordered from the biological batch that takes weeks to produce.

```sql
CREATE TABLE kit_orders (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  company_id INT UNSIGNED NOT NULL,
  order_ref VARCHAR(80) NOT NULL UNIQUE,
  status ENUM('ordered','queued','producing','qc_pending','ready','shipped','delivered') NOT NULL DEFAULT 'ordered',
  target_ship_date DATE NULL,
  carrier VARCHAR(80) NOT NULL DEFAULT '',
  tracking_number VARCHAR(120) NOT NULL DEFAULT '',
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
  notes TEXT NULL,
  CONSTRAINT fk_batches_order FOREIGN KEY (kit_order_id) REFERENCES kit_orders(id),
  CONSTRAINT fk_batches_qc_sample FOREIGN KEY (qc_sample_id) REFERENCES samples(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE vials (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  batch_id INT UNSIGNED NOT NULL,
  vial_code VARCHAR(80) NOT NULL UNIQUE,
  fill_label VARCHAR(120) NOT NULL DEFAULT '',
  volume_ul DECIMAL(10,2) NULL,
  storage_temp_c DECIMAL(5,1) NULL,
  expires_on DATE NULL,
  CONSTRAINT fk_vials_batch FOREIGN KEY (batch_id) REFERENCES production_batches(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Operational Rules
- A batch cannot move to `released` while its linked `qc_sample_id` lacks a released QC report (or explicit admin override logged in `audit_events`).
- Internal QC samples set `samples.is_internal_qc = 1` so raw internal QC runs stay hidden from `/portal`.

---

## 9. Module 6 — Customer Portal (`/portal`)

### Views
1. **Reports**: list `status = 'released'` reports for `session.company_id`, download PDF via `X-Accel-Redirect`.
2. **Data explorer**: filter by analyte, matrix, or date range; plot `value_num` from `analysis_results` and render `qualifier` markers (`<LOQ`, `ND`) instead of `0`. Export CSV.
3. **Invoices & quotes**: list issued documents and download archived PDFs.
4. **Kit orders**: show milestone status (`ordered` -> `delivered`), target ship date, tracking number, and shipped lot/vial summary (lot code, storage temp, expiry).

### Security Defaults
- Return `404` (not `403`) when a `client_user` requests another company's ID so IDs cannot be probed.
- Never allow `client_user` to trigger `dist/` rebuilds or access `/admin`.

---

## 10. Delivery Roadmap

| Phase | Days | Deliverable | Exit check |
| :--- | :--- | :--- | :--- |
| 1. Core | 1–3 | `companies`, `users`, `audit_events`, CSRF, `X-Accel-Redirect` | Cross-company file request returns `404` |
| 2. Importer | 4–7 | Blueprint parser (`row_records` + `key_value_columns`) + staging UI | French `,` decimals & `<LOQ` commit cleanly |
| 3. A4 & Reports | 8–12 | `print_a4` blocks, `print.css`, WeasyPrint, `nh3` narrative editor | Replaces Python -> Word -> PDF on 1 real assay |
| 4. CMS & Tailwind | 13–18 | Schema, backfill, `tailwindcss` CLI, `build.lock`, `public/index.php` | `/`, `/category1`, `/category1/category1_product1` live |
| 5. Billing | 19–23 | Quotes, invoices, *avoirs*, `doc_sequences`, PDF archiving | Issued invoice blocks edits; *avoir* links back |
| 6. Portal | 24–27 | `/portal` reports, invoices, analyte trend charts, CSV | Only `released` reports visible |
| 7. Kits & Vials | 28–31 | Orders, batches, vial serials, internal QC link | Batch release checks linked QC status |

---

## 11. Operational Guardrails

- **Backups**: nightly `mysqldump --single-transaction` + sync of `storage/documents/` and `storage/imports/` to off-server storage. Test a restore monthly.
- **Compliance wording**: keep chain-of-custody timestamps, raw `.xlsx` hashes, and report versions, but do not label the app GLP or ISO 17025 validated without formal SOPs, e-signatures, and validation testing.
- **Vue.js trigger**: add a Vue island only on `/admin/cms/page-builder` if nested repeaters or drag-and-drop become painful; keep server-side validation authoritative.
