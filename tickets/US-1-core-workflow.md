# 1 — Core Workflow

### US-1.1: PDF Invoice Upload

**As a** customs declarant,

**I want** to upload one or more invoice PDFs into the system via drag-and-drop or file selection,

**So that** I can begin the data extraction process for customs declarations without manual data entry.

**Acceptance Criteria:**

- I can drag and drop PDF files onto the upload area or use a file picker to select them.
- I can upload multiple PDFs in a single session.
- Each uploaded file shows its name, size, and upload status (loading, complete, or failed).
- I can remove individual files from the upload list before proceeding.
- I receive clear visual feedback when a file uploads successfully.

---

### US-1.2: Automated Data Extraction from Invoice PDFs

**As a** customs declarant,

**I want** the system to automatically extract customs-relevant data from uploaded invoice PDFs using a previously configured template,

**So that** I do not have to manually read and transcribe invoice data for each customs declaration.

**Acceptance Criteria:**

- After selecting a customer, a template, and uploading one or more PDFs, I can trigger the automated extraction.
- The system extracts both single-value fields (e.g., invoice number, ship-to address) and repeating line-item data (e.g., customs positions with tariff numbers, quantities, and values).
- Extraction results are displayed immediately for review.
- If a field cannot be extracted, it is flagged rather than silently omitted.
- Each uploaded file is extracted independently, and I can navigate between files to review results.

---

### US-1.3: Data Review, Validation & Inline Editing

**As a** customs declarant,

**I want** to review the automatically extracted data side-by-side with the original PDF, correct any extraction errors inline, and see validation feedback before exporting,

**So that** I can ensure all customs declaration values are accurate and complete before submission.

**Acceptance Criteria:**

- I can view the extracted fields and line-item table alongside the original PDF for comparison.
- Each field shows a validation status: OK, Missing, or Invalid.
- I can edit any extracted value directly in the review interface to correct extraction errors.
- Validation re-runs in real time as I make corrections.
- A summary shows the total number of validation errors and whether the file is ready for export.
- For multi-file sessions, I can see the status of each file and navigate between them.

---

### US-1.4: SCOPE CSV Export & Download

**As a** customs declarant,

**I want** to download the validated extraction results as a SCOPE-compliant CSV file,

**So that** I can import the customs declaration data into the Scope system for further processing and submission.

**Acceptance Criteria:**

- I can download a CSV file for each validated invoice in the session.
- The CSV follows the export file structure with all 43 columns (invoice header, customer, consignor, recipient, shipping and line-item data).
- The download button shows how many files are ready for export.
- Files with missing mandatory fields (see US-1.6) or invalid values cannot be exported.
- Multiple files can be downloaded in a single action.
- The exported CSV file is named after the original invoice PDF for traceability.

---

### US-1.5: Non-Blocking Validation for Optional Fields

**As a** customs declarant,

**I want** the system to allow SCOPE CSV generation and export even when optional fields are missing, triggering warnings instead of a hard block,

**So that** I can perform preliminary customs clearances without operational halts caused by incomplete source files.

**Acceptance Criteria:**

- Missing optional field violations generate non-blocking warning notifications in the validation UI.
- The CSV export action remains active regardless of warnings for optional fields; only missing mandatory fields (see US-1.6) block the export.
- All 43 columns of the export file structure are written to the export file, leaving unprovided optional fields blank.

---

### US-1.6: Export Block for Missing Mandatory Fields

**As a** customs declarant,

**I want** the system to block the SCOPE CSV export as long as any mandatory field has no value,

**So that** I never export data that is too incomplete to be useful and would otherwise have to be re-entered manually in Scope.

**Acceptance Criteria:**

- The standard attributes are limited to the fields below; all other columns of the export file structure are not validated.
- **Mandatory from the document (every line item):** Zolltarifnummer (8 digits), Ursprungsland, Gewicht Netto, Warenwert. The export is blocked if at least one of them is empty for any line item.
- **Mandatory by user input (once per invoice, applies to every line item):** Verfahrenscode (selection between 4000 and 4200, no default), Rabatt and Fracht- & Zusatzkosten. An empty Rabatt or Fracht- & Zusatzkosten counts as 0 and never blocks; a value of 0 counts as filled.
- **Standard attributes, not mandatory (warning only):** Rechnungsnummer, Rechnungsdatum, Warenbezeichnung, Währung.
- **Calculated columns:** Rabatt anteilig and Fracht- & Zusatzkosten anteilig are derived automatically and block only if they cannot be calculated.
- **Präferenz** is set by the declarant via tick box (see US-3.4) and is therefore always filled (default 100).
- The validation UI lists every missing mandatory field (and the affected line item) so I can fix it inline.
- As soon as all mandatory fields are filled, the export becomes available again without reloading.
- When exporting multiple files, files with missing mandatory fields are excluded from the export and clearly marked; complete files can still be exported.
