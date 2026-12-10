# Module 04 — Analysis Portal & Excel Blueprint Importer

## 1. Purpose

Replace manual spreadsheet-to-Word report assembly for HPLC and bio-analysis:
1. Upload `.xlsx` and parse it via a versioned blueprint.
2. Review parsed rows in staging before writing final results.
3. Instantiate an A4 draft report from Module 03.
4. Edit commentary in a rich-text editor without silently altering measured numbers.
5. Export and release the final PDF to `/portal`.

## 2. Data Model

```sql
CREATE TABLE analysis_runs (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  run_code VARCHAR(50) NOT NULL UNIQUE,
  company_id INT UNSIGNED NOT NULL,
  assay_type ENUM('hplc', 'bioassay', 'elisa', 'other') NOT NULL,
  method_ref VARCHAR(120) NOT NULL DEFAULT '',
  instrument VARCHAR(120) NOT NULL DEFAULT '',
  status ENUM('open', 'review', 'released') NOT NULL DEFAULT 'open',
  performed_at DATE NULL,
  released_at TIMESTAMP NULL DEFAULT NULL,
  released_by INT UNSIGNED NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_arun_company FOREIGN KEY (company_id) REFERENCES companies(id),
  CONSTRAINT fk_arun_releaser FOREIGN KEY (released_by) REFERENCES users(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE samples (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  run_id INT UNSIGNED NOT NULL,
  company_id INT UNSIGNED NOT NULL,
  sample_code VARCHAR(80) NOT NULL,
  client_ref VARCHAR(120) NOT NULL DEFAULT '',
  matrix VARCHAR(80) NOT NULL DEFAULT '',
  received_at DATE NULL,
  UNIQUE KEY uq_run_sample (run_id, sample_code),
  CONSTRAINT fk_sample_run FOREIGN KEY (run_id) REFERENCES analysis_runs(id),
  CONSTRAINT fk_sample_company FOREIGN KEY (company_id) REFERENCES companies(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE import_blueprints (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  slug VARCHAR(80) NOT NULL UNIQUE,
  name VARCHAR(140) NOT NULL,
  orientation ENUM('row_records', 'key_value_columns') NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  spec_yaml MEDIUMTEXT NOT NULL,
  is_active TINYINT(1) NOT NULL DEFAULT 1,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE import_batches (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  run_id INT UNSIGNED NOT NULL,
  blueprint_id INT UNSIGNED NOT NULL,
  blueprint_version INT UNSIGNED NOT NULL,
  raw_file_id INT UNSIGNED NOT NULL,
  status ENUM('staged', 'committed', 'rejected') NOT NULL DEFAULT 'staged',
  staged_rows_json JSON NOT NULL,
  warnings_json JSON NOT NULL,
  committed_by INT UNSIGNED NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_ibatch_run FOREIGN KEY (run_id) REFERENCES analysis_runs(id),
  CONSTRAINT fk_ibatch_bp FOREIGN KEY (blueprint_id) REFERENCES import_blueprints(id),
  CONSTRAINT fk_ibatch_file FOREIGN KEY (raw_file_id) REFERENCES stored_files(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE analysis_results (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  run_id INT UNSIGNED NOT NULL,
  sample_id INT UNSIGNED NOT NULL,
  import_batch_id INT UNSIGNED NULL,
  injection_no SMALLINT UNSIGNED NOT NULL DEFAULT 1,
  analyte VARCHAR(120) NOT NULL,
  metric VARCHAR(80) NOT NULL,
  value_num DECIMAL(18, 6) NULL,
  qualifier ENUM('none', 'lt_loq', 'blq', 'nd', 'gt_uloq') NOT NULL DEFAULT 'none',
  raw_value VARCHAR(60) NOT NULL,
  unit VARCHAR(40) NOT NULL DEFAULT '',
  retention_min DECIMAL(10, 4) NULL,
  dilution_factor DECIMAL(12, 4) NULL,
  KEY idx_ares_sample_analyte (sample_id, analyte),
  CONSTRAINT fk_ares_run FOREIGN KEY (run_id) REFERENCES analysis_runs(id),
  CONSTRAINT fk_ares_sample FOREIGN KEY (sample_id) REFERENCES samples(id),
  CONSTRAINT fk_ares_batch FOREIGN KEY (import_batch_id) REFERENCES import_batches(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE analysis_reports (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  run_id INT UNSIGNED NOT NULL,
  template_id INT UNSIGNED NOT NULL,
  version INT UNSIGNED NOT NULL DEFAULT 1,
  status ENUM('draft', 'in_review', 'released', 'superseded') NOT NULL DEFAULT 'draft',
  sections_json JSON NOT NULL,
  frozen_data_json JSON NULL,
  pdf_file_id INT UNSIGNED NULL,
  author_id INT UNSIGNED NOT NULL,
  reviewer_id INT UNSIGNED NULL,
  released_at TIMESTAMP NULL DEFAULT NULL,
  CONSTRAINT fk_arep_run FOREIGN KEY (run_id) REFERENCES analysis_runs(id),
  CONSTRAINT fk_arep_tpl FOREIGN KEY (template_id) REFERENCES print_templates(id),
  CONSTRAINT fk_arep_pdf FOREIGN KEY (pdf_file_id) REFERENCES stored_files(id),
  CONSTRAINT fk_arep_author FOREIGN KEY (author_id) REFERENCES users(id),
  CONSTRAINT fk_arep_reviewer FOREIGN KEY (reviewer_id) REFERENCES users(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 3. Excel Blueprint Formats

### A. `row_records` (headers on one row, samples below)

```yaml
orientation: row_records
sheet: Results
header_row: 4
data_start_row: 5
stop_when_empty: sample_code
decimal_separator: ","
fields:
  sample_code: { col: "Sample ID", required: true }
  analyte:     { col: "Compound", required: true }
  metric:      { col: "Conc", default: "concentration" }
  raw_value:   { col: "Result", required: true }
  unit:        { col: "Unit", default: "ug/mL" }
  retention_min: { col: "RT (min)" }
```

### B. `key_value_columns` (field names in column A, samples in columns B, C, D...)

```yaml
orientation: key_value_columns
sheet: Assay
label_col: A
data_start_col: B
stop_when_empty_label: Sample ID
decimal_separator: ","
rows:
  sample_code: "Sample ID"
  analyte:     "Target"
  raw_value:   "Measured Value"
  unit:        "Units"
  dilution_factor: "Dilution"
```

## 4. Parsing Rules

1. Load with `openpyxl.load_workbook(..., data_only=True, read_only=True)`.
2. Flag formula cells with `None` cached values during staging (never guess `0`).
3. Parse values cleanly:
   - `"<0.05"` or `"<LOQ"` -> `value_num = NULL`, `qualifier = 'lt_loq'`, `raw_value = "<0.05"`.
   - `"BLQ"` -> `qualifier = 'blq'`; `"ND"` -> `qualifier = 'nd'`.
   - `"12,45"` with `decimal_separator: ","` -> `Decimal("12.45")`.
4. Support re-injections via `injection_no` instead of overwriting prior injections.
5. Commit inside one transaction only after analyst confirmation.

## 5. Editable Reports Without Data Drift

- Analysts edit narrative blocks (`summary`, `deviations`, `conclusion`) in a rich-text editor sanitized with `nh3`.
- Results tables stay bound to `analysis_results` while `status IN ('draft', 'in_review')`.
- Any manual number correction edits `analysis_results` explicitly and writes an `audit_events` entry with old value, new value, and reason.
- Releasing a report freezes `frozen_data_json`, renders the A4 PDF via Module 03, saves it under `storage/private/reports/`, and marks prior released versions `superseded`.

## 6. Acceptance Checks

- [ ] Both `row_records` and `key_value_columns` blueprints stage identical normalized rows.
- [ ] French comma decimals (`1,234`) parse as `1.234`, not text or `1234`.
- [ ] `<LOQ` / `ND` rows display accurately in PDF tables without breaking numeric charts.
- [ ] Editing narrative text cannot alter measured peak areas or concentrations.
- [ ] Re-issuing a released report creates `version + 1` and preserves the previous PDF.
