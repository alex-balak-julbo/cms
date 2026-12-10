# Module 03 — A4 HTML/CSS Template Builder

## 1. Purpose

Replace Word `.docx` mail-merge templates with one A4 block + layout builder shared by quotes, invoices, credit notes, and HPLC/bio analysis reports.

## 2. Why Dedicated `print.css` Instead of Tailwind v4

Public web pages use Tailwind v4. A4 PDFs use **WeasyPrint** with a small, explicit `print.css`. WeasyPrint handles `@page`, running headers/footers, and table pagination reliably, whereas modern web utility features (newer color functions, complex flex/grid nesting) cause subtle print breaks.

## 3. Data Model

```sql
CREATE TABLE print_blocks (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  slug VARCHAR(80) NOT NULL UNIQUE,
  name VARCHAR(120) NOT NULL,
  domain ENUM('shared', 'billing', 'analysis') NOT NULL DEFAULT 'shared',
  schema_json JSON NOT NULL,
  html_template MEDIUMTEXT NOT NULL,
  css MEDIUMTEXT NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE print_templates (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  slug VARCHAR(80) NOT NULL UNIQUE,
  name VARCHAR(140) NOT NULL,
  domain ENUM('billing', 'analysis') NOT NULL,
  page_margins_mm VARCHAR(40) NOT NULL DEFAULT '18 15 20 15',
  header_html MEDIUMTEXT NOT NULL,
  footer_html MEDIUMTEXT NOT NULL,
  custom_css MEDIUMTEXT NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE print_template_blocks (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  template_id INT UNSIGNED NOT NULL,
  block_id INT UNSIGNED NOT NULL,
  defaults_json JSON NOT NULL,
  sort_order INT NOT NULL DEFAULT 0,
  is_visible TINYINT(1) NOT NULL DEFAULT 1,
  KEY idx_ptb_tpl_order (template_id, sort_order),
  CONSTRAINT fk_ptb_tpl FOREIGN KEY (template_id) REFERENCES print_templates(id) ON DELETE CASCADE,
  CONSTRAINT fk_ptb_block FOREIGN KEY (block_id) REFERENCES print_blocks(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 4. Base A4 CSS Rules

```css
@page {
  size: A4;
  margin: 18mm 15mm 20mm 15mm;
  @top-left    { content: element(doc-header); width: 100%; }
  @bottom-left { content: element(doc-footer); }
  @bottom-right {
    content: "Page " counter(page) " / " counter(pages);
    font-size: 8.5pt;
  }
}

.doc-header { position: running(doc-header); }
.doc-footer { position: running(doc-footer); }

thead { display: table-header-group; }
tr, .keep-together { break-inside: avoid; }
h2, h3 { break-after: avoid; }
.page-break { break-before: page; }
```

## 5. Starter Block Library

| Domain | Block | Data source |
| :--- | :--- | :--- |
| `shared` | Letterhead & logo | Company config |
| `shared` | Narrative section | Editable `richtext` (`nh3`) |
| `shared` | Signature & approval | Reviewer name, role, timestamp |
| `billing` | Client + legal metadata | `snapshot_json` |
| `billing` | Line-item & VAT table | `snapshot_json.lines` |
| `billing` | Payment / IBAN box | Seller config |
| `analysis` | Sample & method summary | `analysis_runs` + `samples` |
| `analysis` | HPLC / bio results table | `analysis_results` |
| `analysis` | Chromatogram / figure | Private image (`file://` local path) |

## 6. Authoring & Rendering Rules

1. **Page builder mode** (admin): pick blocks, reorder, set default section titles/boilerplate, preview with sample JSON.
2. **Block code mode** (`developer` only): edit `html_template` + `css`; bump `version` on save.
3. **No network fetches in WeasyPrint**: supply a custom `url_fetcher` that allows only whitelisted local asset directories and blocks `http://`, `https://`, and arbitrary `file://` paths (prevents SSRF and local file leaks).
4. **Placeholder syntax**: reuse `{{field}}` and `{{#rows}}...{{/rows}}` from Module 01; never `eval()`.
5. **Snapshot rule**: templates build new drafts; once issued/released, re-downloading returns the stored PDF rather than re-rendering against modified templates.

## 7. Acceptance Checks

- [ ] A 40-row HPLC table repeats `<thead>` cleanly on page 2 without split rows.
- [ ] Running footer displays accurate `Page X / Y`.
- [ ] Custom `url_fetcher` rejects `http://169.254.169.254/...` and `/etc/passwd`.
- [ ] Editing a template does not change archived invoices or released analysis reports.
