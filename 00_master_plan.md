# Modular Platform — Master Architecture Plan

## 1. Platform Vision & Runtime Split

One **Flask + MySQL** modular monolith powers authoring, billing, HPLC/bio analysis, kit production, and the customer portal. Public marketing and catalog pages stay compiled to static HTML (`dist/`) with standalone **Tailwind v4** (`site.<hash>.css`) and served by **`public/index.php`** so anonymous traffic never touches `gunicorn` or MySQL.

| Module | Doc | URL prefix | Primary users | Storage / output |
| :--- | :--- | :--- | :--- | :--- |
| **Public CMS & Compiler** | `01_cms_public.md` | `/`, `/admin/cms` | `editor`, `developer` | MySQL + `dist/` + `site.<hash>.css` |
| **Quotes & Invoices** | `02_billing_documents.md` | `/admin/billing` | `admin`, `finance` | MySQL snapshots + private PDFs |
| **A4 Template Builder** | `03_a4_template_builder.md` | `/admin/templates` | `developer`, `admin` | MySQL A4 blocks + `print.css` + WeasyPrint |
| **Analysis & Excel Importer** | `04_analysis_importer.md` | `/admin/analysis` | `analyst`, `reviewer` | Raw `.xlsx` + staging + normalized results |
| **Kits, Batches & Vials** | *(covered below; ask for standalone doc)* | `/admin/kits` | `ops`, `admin` | Orders -> lots -> vials + QC run links |
| **Customer Portal** | *(covered below; ask for standalone doc)* | `/portal` | `client_user` | `company_id`-scoped reports, invoices, charts |

## 2. Shared Core Entities

Build these once in `app/core/`. Never duplicate companies, users, or file storage per module.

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
  company_id INT UNSIGNED NULL,
  email VARCHAR(190) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role ENUM('editor', 'developer', 'finance', 'analyst', 'reviewer', 'ops', 'admin', 'client_user') NOT NULL,
  is_active TINYINT(1) NOT NULL DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_users_company FOREIGN KEY (company_id) REFERENCES companies(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE stored_files (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  company_id INT UNSIGNED NULL,
  kind ENUM('xlsx_raw', 'invoice_pdf', 'quote_pdf', 'credit_note_pdf', 'report_pdf', 'chromatogram', 'other') NOT NULL,
  storage_path VARCHAR(255) NOT NULL UNIQUE,
  original_name VARCHAR(255) NOT NULL,
  mime_type VARCHAR(100) NOT NULL,
  size_bytes BIGINT UNSIGNED NOT NULL,
  sha256 CHAR(64) NOT NULL,
  uploaded_by INT UNSIGNED NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_files_company FOREIGN KEY (company_id) REFERENCES companies(id),
  CONSTRAINT fk_files_user FOREIGN KEY (uploaded_by) REFERENCES users(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE audit_events (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  actor_id INT UNSIGNED NULL,
  entity_type VARCHAR(60) NOT NULL,
  entity_id INT UNSIGNED NOT NULL,
  action VARCHAR(60) NOT NULL,
  meta_json JSON NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  KEY idx_audit_entity (entity_type, entity_id),
  CONSTRAINT fk_audit_actor FOREIGN KEY (actor_id) REFERENCES users(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Invariant Rules
1. `role = 'client_user'` requires `company_id IS NOT NULL`; internal staff keep `company_id IS NULL`.
2. Private files live in `/var/www/site/storage/private/` and are never symlinked under `public/`.
3. Serve private files from Flask with `X-Accel-Redirect: /_protected/<storage_path>` after checking role and `company_id`.
4. Every mutable document (quote, invoice, report) freezes a snapshot before release so later template or catalog edits never rewrite history.

## 3. Repository Layout

```text
/var/www/site/
├── public/
│   ├── index.php                  # Clean-URL router over dist/routes.json
│   ├── assets/
│   │   ├── site.<hash>.css        # Compiled Tailwind v4 bundle
│   │   ├── css/custom.css         # Navbar & legacy overrides
│   │   └── js/navbar.js
│   └── uploads/                   # Public CMS images only
├── dist/                          # Outside web root
│   ├── routes.json
│   ├── sitemap.xml
│   ├── 404.html
│   ├── pages/page-*.html
│   └── previews/page-*.draft.html
├── storage/
│   ├── private/
│   │   ├── xlsx/
│   │   ├── billing/
│   │   ├── reports/
│   │   └── plots/
│   └── locks/
│       └── build.lock
└── cms/
    ├── wsgi.py
    ├── manage.py
    ├── styles/input.css           # Tailwind v4 entry
    └── app/
        ├── core/                  # auth, db, files, audit
        ├── cms_mod/               # 01_cms_public.md
        ├── billing/               # 02_billing_documents.md
        ├── a4_templates/          # 03_a4_template_builder.md
        ├── analysis/              # 04_analysis_importer.md
        ├── kits/                  # Kits, batches, vials
        └── portal/                # External /portal
```

## 4. Nginx Routing & Private File Guard

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/site/public;
    client_max_body_size 25M;

    location /_protected/ {
        internal;
        alias /var/www/site/storage/private/;
    }

    location /admin {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /portal {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /assets/  { expires 7d; try_files $uri =404; }
    location /uploads/ { expires 7d; try_files $uri =404; }
    location /         { try_files $uri /index.php?$query_string; }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass unix:/run/php/php-fpm.sock;
    }
}
```

## 5. Cross-Module Event Flows

| Trigger | Action |
| :--- | :--- |
| Quote accepted | Copy lines into draft invoice; keep quote locked |
| Invoice issued | Assign sequential number, freeze JSON snapshot, render A4 PDF, compute SHA-256 |
| Invoice correction | Create credit note (*avoir*) + replacement invoice; never mutate issued invoice |
| `.xlsx` uploaded | Hash raw file -> stage parsed rows -> human review -> commit `analysis_results` |
| Report released | Lock measured values, render final A4 PDF, expose in `/portal` for `company_id` |
| Product updated | Recompile product page + category page + Tailwind bundle under `build.lock` |
| Kit batch QC run | Link `kit_batches.qc_analysis_run_id` -> reuse Analysis module internally |

## 6. Modules 5 & 6 Summary (Kits & Customer Portal)

### Kits, Batches & Vials (`/admin/kits`)
Long-lead biologics behave like work orders, not stock counts:
- `kit_orders`: `id`, `company_id`, `product_id`, `quantity`, `status` (`ordered`, `queued`, `producing`, `qc_pending`, `ready`, `shipped`, `delivered`), `target_ship_date`.
- `kit_batches`: `id`, `lot_code` (unique), `product_id`, `qc_analysis_run_id` (nullable), `manufactured_at`, `expires_at`, `status`.
- `vials`: `id`, `batch_id`, `order_id` (nullable), `serial_code` (unique), `volume_ul`, `concentration`, `storage_temp_c`.

### Customer Portal (`/portal`)
- Every query filters `WHERE company_id = %s` from the authenticated user record, never from query params.
- Reports appear only when `status = 'released'`.
- Invoices and *avoirs* appear only once issued.
- Trend charts query `analysis_results.value_num` (skipping rows where `qualifier` is `<LOQ`, `BLQ`, or `ND`, while flagging them in tooltips).
- Kit view shows order stage, assigned lot codes, expiry dates, and tracking number—never internal batch notes.

## 7. Phased Rollout

1. **Core**: `companies`, `users`, `stored_files`, `audit_events`, `/_protected/` downloads.
2. **A4 Template Builder (`03`)**: shared print block engine + WeasyPrint pipeline.
3. **Analysis & Excel Importer (`04`)**: blueprints, staging, narrative editor, PDF release.
4. **CMS & Compiled Public Site (`01`)**: blocks, Tailwind v4, `dist/routes.json`, `public/index.php`.
5. **Quotes & Invoices (`02`)**: sequential numbers, snapshots, *avoirs*, PDF archive.
6. **Customer Portal**: `/portal` reports, invoices, interactive charts.
7. **Kits, Batches & Vials**: production tracking + internal QC link.

## 8. Operations & Backups

- Run daily `mysqldump --single-transaction` + encrypted sync of `/var/www/site/storage/private/` and `/var/www/site/public/uploads/`.
- Test restoring both MySQL and `storage/private/` quarterly; verify PDF SHA-256 hashes match `stored_files.sha256`.
- `dist/` is disposable—regenerate it anytime with `python manage.py rebuild-all`.
