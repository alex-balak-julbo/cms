# Module 02 — Quotes, Invoices & Credit Notes

## 1. Purpose

Create quotes and invoices in `/admin/billing`, render A4 PDFs through Module 03, keep structured history in MySQL, and archive immutable PDFs in `storage/private/billing/`.

## 2. French B2B Rules to Build In

1. **Immutability**: once an invoice status becomes `issued`, block edits and deletes. Fix errors with a credit note (*avoir*) plus a new invoice.
2. **Gap-free numbering**: allocate numbers inside a DB transaction (`SELECT ... FOR UPDATE`), never from `MAX(id) + 1` or deleted drafts.
3. **Dual archive**: keep both `snapshot_json` (seller, buyer, lines, VAT, payment terms, notes) and the generated PDF (`stored_files.id` + SHA-256).
4. **Structured lines**: store unit price, quantity, discount, and VAT rate in integer cents / basis points so totals never drift from rounding.
5. **E-invoicing readiness**: keep SIREN/SIRET, buyer VAT number, operation category (`services` vs `goods`), and line-level tax breakdown clean so future structured export maps directly from DB rows.

## 3. Data Model

```sql
CREATE TABLE doc_sequences (
  doc_type ENUM('quote', 'invoice', 'credit_note') NOT NULL,
  fiscal_year SMALLINT UNSIGNED NOT NULL,
  last_number INT UNSIGNED NOT NULL DEFAULT 0,
  PRIMARY KEY (doc_type, fiscal_year)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE commercial_docs (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  doc_type ENUM('quote', 'invoice', 'credit_note') NOT NULL,
  doc_number VARCHAR(40) NULL UNIQUE,
  status ENUM('draft', 'sent', 'accepted', 'rejected', 'issued', 'paid', 'cancelled') NOT NULL DEFAULT 'draft',
  company_id INT UNSIGNED NOT NULL,
  source_doc_id INT UNSIGNED NULL,
  template_id INT UNSIGNED NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'EUR',
  issue_date DATE NULL,
  due_date DATE NULL,
  valid_until DATE NULL,
  total_ht_cents BIGINT NOT NULL DEFAULT 0,
  total_tva_cents BIGINT NOT NULL DEFAULT 0,
  total_ttc_cents BIGINT NOT NULL DEFAULT 0,
  snapshot_json JSON NULL,
  pdf_file_id INT UNSIGNED NULL,
  created_by INT UNSIGNED NOT NULL,
  issued_at TIMESTAMP NULL DEFAULT NULL,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT fk_cdoc_company FOREIGN KEY (company_id) REFERENCES companies(id),
  CONSTRAINT fk_cdoc_source FOREIGN KEY (source_doc_id) REFERENCES commercial_docs(id),
  CONSTRAINT fk_cdoc_pdf FOREIGN KEY (pdf_file_id) REFERENCES stored_files(id),
  CONSTRAINT fk_cdoc_user FOREIGN KEY (created_by) REFERENCES users(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE commercial_doc_lines (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  doc_id INT UNSIGNED NOT NULL,
  sort_order INT NOT NULL DEFAULT 0,
  item_kind ENUM('analysis_service', 'kit_product', 'custom') NOT NULL DEFAULT 'custom',
  ref_id INT UNSIGNED NULL,
  description VARCHAR(400) NOT NULL,
  quantity DECIMAL(12, 3) NOT NULL DEFAULT 1.000,
  unit_label VARCHAR(40) NOT NULL DEFAULT 'unit',
  unit_price_ht_cents BIGINT NOT NULL,
  vat_rate_bps SMALLINT UNSIGNED NOT NULL DEFAULT 2000,
  line_ht_cents BIGINT NOT NULL,
  line_tva_cents BIGINT NOT NULL,
  line_ttc_cents BIGINT NOT NULL,
  CONSTRAINT fk_cdline_doc FOREIGN KEY (doc_id) REFERENCES commercial_docs(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE payments (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  invoice_id INT UNSIGNED NOT NULL,
  amount_cents BIGINT NOT NULL,
  paid_at DATE NOT NULL,
  method ENUM('bank_transfer', 'card', 'cheque', 'other') NOT NULL DEFAULT 'bank_transfer',
  reference VARCHAR(120) NOT NULL DEFAULT '',
  recorded_by INT UNSIGNED NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_pay_invoice FOREIGN KEY (invoice_id) REFERENCES commercial_docs(id),
  CONSTRAINT fk_pay_user FOREIGN KEY (recorded_by) REFERENCES users(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 4. Numbering & Issuance Transaction

Format examples: `DEV-2026-0001`, `FAC-2026-0001`, `AVO-2026-0001`.

1. Open DB transaction.
2. Lock `doc_sequences` row for `(doc_type, fiscal_year)` with `FOR UPDATE` (insert `0` first if missing).
3. Increment `last_number` and format `doc_number`.
4. Recompute `total_ht_cents`, `total_tva_cents`, `total_ttc_cents` server-side.
5. Build `snapshot_json` (company SIREN/SIRET/VAT, seller legal footer, lines, bank IBAN/BIC).
6. Render A4 PDF via Module 03 from `snapshot_json` (never live `companies` rows).
7. Write PDF atomically to `storage/private/billing/<year>/<doc_number>.pdf`, insert `stored_files` with SHA-256, commit.

If PDF rendering fails before commit, the transaction rolls back so no number gap occurs.

## 5. Lifecycle Flows

- **Quote -> Invoice**: copy lines into a new `draft` invoice with `source_doc_id = quote.id`; mark quote `accepted`.
- **Analysis link**: allow attaching one or more `analysis_runs` IDs to a quote or invoice line (`item_kind = 'analysis_service'`) so finance sees unbilled runs.
- **Credit note (*avoir*)**: create `doc_type = 'credit_note'` with `source_doc_id = invoice.id` and negative or offsetting amounts; never overwrite the original PDF.
- **Payment tracking**: compute balance from `SUM(payments.amount_cents)` instead of trusting a manual field.

## 6. Guardrails & Acceptance Checks

- [ ] `PUT /admin/billing/docs/<id>` rejects edits once `doc_number IS NOT NULL`.
- [ ] Changing `companies.billing_address` does not alter previously issued invoice PDFs.
- [ ] Concurrent invoice issuance produces consecutive numbers with zero duplicates.
- [ ] `client_user` in `/portal` can download only issued docs matching their `company_id`.
