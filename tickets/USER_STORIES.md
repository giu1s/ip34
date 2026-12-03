# Customer User Stories

Comprehensive user stories covering the complete application workflow, customs data transformations, validation rules, template configurations, and verified customer decisions from the CLAG alignment and field requirement documents.

---

## 1 — Core Workflow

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
---

## 2 — Template Management

### US-2.1: Template Creation with Visual Field Mapping

**As a** customs declarant,

**I want** to create reusable parsing templates by visually mapping fields on a sample invoice PDF to customs-relevant target attributes,

**So that** future invoices with the same layout can be automatically extracted without repeating the configuration.

**Acceptance Criteria:**

- I can create a new template, give it a name, and assign it to a customer.
- I can upload a sample PDF and see the system's detected text regions overlaid on the document.
- I can click on detected text regions or draw custom rectangles to define extraction zones.
- I can link each extraction zone to a target field (e.g., invoice number, tariff number, item description).
- I can define table/line-item extraction areas for repeating rows of customs positions.
- The template shows its status (Draft, Ready) so I know whether it is validated for productive use.
- I can save the template once all required fields are mapped, and it becomes available for productive extraction.

---

### US-2.2: Template Editing & Deletion

**As a** customs declarant (SuperUser),

**I want** to edit, review, and delete existing parsing templates with appropriate safety mechanisms,

**So that** I can maintain and correct templates over time without risk of accidental data loss.

**Acceptance Criteria:**

- When viewing the template list, I can select any existing template and modify its field mappings, parsing regions, or metadata.
- Changes to a template are saved explicitly — the system does not auto-save partial edits.
- I can delete a template that is no longer needed or was created incorrectly.
- Before a template is permanently deleted, the system displays a clear warning dialog stating the consequences and requiring explicit confirmation.
- After deletion, the template is no longer available in the template list or selectable in the productive workflow.
- Only users with SuperUser privileges can delete templates; standard users can view and use templates but cannot remove them.

---

### US-2.3: Template Testing & Productive Workflow Transition

**As a** customs declarant,

**I want** to test a template by previewing the parsed output before applying it to production, and seamlessly transition from template creation into the productive customs workflow,

**So that** I can verify extraction accuracy and immediately use a validated template without redundant re-selection steps.

**Acceptance Criteria:**

- During template testing, I can see a preview of the parsed output data in a structured format that matches the final CSV column layout.
- The preview allows me to compare the extracted data against the source PDF to spot mapping errors, missing fields, or incorrect values.
- Fields that could not be extracted or are empty are clearly highlighted in the preview.
- After saving a new or edited template, the system offers a direct option to use it immediately in the productive customs workflow.
- When choosing to use the template directly from the save confirmation, I do not need to re-select the customer or template — they are pre-filled automatically.
- When assigning attributes during template creation in draft mode, the template is immediately associated and ready for use without requiring a separate assignment step.

---

### US-2.4: Complete SCOPE Field Coverage in Templates

**As a** customs declarant,

**I want** to configure parsing templates that cover all 43 fields of the export file structure,

**So that** I can generate complete customs export files without missing columns or needing to manually add data outside the system.

**Acceptance Criteria:**

- All 43 columns of the export file structure are available as fields; each has a defined source (template mapping, manual input, calculation or fixed value), and only template-mapped fields are configured in the template.
- Each field indicates whether it is mandatory, optional, or conditional for the customs declaration.
- Fields not mapped in a template produce an empty value in the export without blocking the process.
- Existing templates remain functional after new fields are introduced.

---

### US-2.5: Configurable Table Parsing Method

**As a** customs declarant,

**I want** to select and configure the table parsing method used for extracting line-item data from invoices,

**So that** I can accurately extract customs-relevant positions regardless of differing PDF table layouts across suppliers.

**Acceptance Criteria:**

- The user can choose from available table parsing methods when configuring a template.
- Each parsing method can be configured with relevant parameters to match the specific table layout of the invoice.
- The selected parsing method is saved as part of the template and applied automatically during productive use.
- The user can test the selected method against a sample PDF and preview the extracted table data before saving.

---

### US-2.6: Template Version Control & Reversion

**As a** customs declarant,

**I want** the system to keep a version history of parsing templates and allow me to revert to a previous version,

**So that** I can recover from incorrect template changes without losing a known working configuration.

**Acceptance Criteria:**

- Each time a template is saved, the previous version is preserved in a version history.
- The user can view the list of previous versions for a template with timestamps and, where available, a summary of changes.
- The user can revert a template to any previous version from the version history.
- Reverting to a previous version does not delete newer versions from the history.

---

## 3 — Customs Data Transformation

### US-3.1: Automatic Customs Data Formatting & Compliance

**As a** customs declarant,

**I want** the system to automatically apply customs-specific formatting and compliance rules to extracted invoice data before export,

**So that** values like tariff numbers, preference codes, document codes, and currency conversions are consistently correct without requiring me to manually check and fix each field.

**Acceptance Criteria:**

- Extracted values are automatically formatted to meet customs requirements (e.g., tariff numbers padded to 8 digits, preference markers normalized to 100/300).
- Compliance rules are applied in the correct order (e.g., discounts before freight allocation).
- When the system cannot apply a rule automatically (e.g., unrecognized preference marker), it generates a warning for manual review instead of exporting incorrect data.
- All transformation rules agreed upon with CLAG are covered.
- The system can accommodate additional rules in the future as customs requirements evolve.

---

### US-3.2: External Article Number Suppression

**As a** customs declarant,

**I want** the system to not write the external article number to the export file,

**So that** unused customer-specific article mapping fields do not contaminate the customs data export.

**Acceptance Criteria:**

- The external article number is not part of the export file structure and is never written to the CSV.
- No data extraction or transformation attempts are forced onto the external article number during parsing.

---

### US-3.3: German Article Description Standardization

**As a** customs declarant,

**I want** item descriptions to prioritize or translate exclusively into German for customs declarations,

**So that** submissions comply with official customs language requirements.

**Acceptance Criteria:**

- The system checks for German article descriptions (Bezeichnung) alongside English descriptions (Description).
- Foreign-language descriptions missing a German equivalent prompt a warning for manual translation.
- Warenbezeichnung exclusively accepts German terms for customs processing, with exceptions restricted to recognized proper nouns or common foreign terms.

---

### US-3.4: Preference Decision by Tick Box

**As a** customs declarant,

**I want** to decide per line item in the overview/preview whether a preference applies, using a tick box,

**So that** the assessment, which depends on several factors, is made by the customs declarant and the correct preference code is written to the CSV.

**Acceptance Criteria:**

- Each line item in the overview/preview has a "Präferenz" tick box; it is not ticked by default.
- Tick box ticked (preference applies) → CSV value `300`.
- Tick box not ticked (no preference) → CSV value `100`.
- The system does not decide on preference automatically; markers on the invoice (*, country code, (CH)) are at most shown as a hint.
- The tick boxes can be set for all line items at once.
- The preference decision is never a blocking field, since the code is always 100 or 300.
---

### US-3.5: Dynamic Document Code & Origin Mapping

**As a** customs declarant,

**I want** benefit types and document codes to be automatically derived based on the combination of preference status and origin country,

**So that** accurate regulatory document codes are generated without manual code lookups.

**Acceptance Criteria:**

- Ursprungsland is output as `EU` for all EU member states (not as DE, FR, IT, etc.); `CH` and third countries keep their country code.
- The system applies the verified document code mapping matrix automatically:
  - CH + Preference 300 (Invoice statement) → N864
  - CH + Preference 300 (EUR1 certificate) → N954
  - CH without preference (100) → No document code
  - EU (27 states) + Preference 300 (Invoice statement) → U091
  - EU + Preference 300 (EUR1 certificate) → U090
  - EU without preference (100) → No document code
  - PEM Agreement + Preference 300 → N864
  - Third countries → No document code
- Code 7HHF and EA numbers (EA-NR. 0010) are supported for universal or line-item-specific inclusion where required.

---

### US-3.6: Customs Procedure Code Selection & Procedure 4200 Compliance

**As a** customs declarant,

**I want** to manually select the customs procedure code (4000 or 4200) with automated enforcement of mandatory sub-codes,

**So that** standard imports and VAT-exempt re-exports are correctly categorized.

**Acceptance Criteria:**

- The system offers the procedure codes 4000 and 4200 for selection once per invoice session, accommodating mixed usage per customer (e.g., Belimed invoices using both 4000 and 4200).
- The Verfahrenscode is required: the export is blocked until one of the two codes is selected.
- Selecting procedure code 4200 automatically enforces the mandatory document code Y044 (replacing legacy Y004).
---

### US-3.7: Proportional Freight Cost Allocation by Weight

**As a** customs declarant,

**I want** total freight and additional costs to be distributed across line items proportionally based on item weight,

**So that** item-level declaration values reflect accurate weight-based transportation distribution rules.

**Acceptance Criteria:**

- The user inputs the total aggregated Fracht- & Zusatzkosten per invoice session; without an input the value is 0.
- Freight allocation per position is calculated dynamically using the proportion of individual item weight (Gewicht Netto) against total shipment weight.
- The result is output in the CSV as the column "Fracht- & Zusatzkosten anteilig", rounded to 2 decimal places, and factored into the final line-item declaration value.
---

### US-3.8: Global Discount Handling & Order of Operations

**As a** customs declarant,

**I want** to enter an invoice-level discount that is applied to goods values before freight cost distribution occurs,

**So that** price reductions and transportation allocations follow the correct mathematical sequence.

**Acceptance Criteria:**

- The user inputs the Rabatt per invoice session; without an input the value is 0.
- The discount is distributed across the line items proportionally to the goods value (Rabatt anteilig = Rabatt × Warenwert der Position / Summe aller Warenwerte) and output in the CSV as the column "Rabatt anteilig".
- The processing pipeline strictly enforces order of operations: price reductions via discounts are calculated first, followed sequentially by proportional freight cost allocation on the net goods value.
---

### US-3.9: Systemic Exchange Rate Handling

**As a** customs declarant,

**I want** foreign currency conversions to rely on systemic exchange rate logic within Scope,

**So that** multi-currency invoice prices (such as implicit EUR-to-CHF rates around 0.92) are consistently translated.

**Acceptance Criteria:**

- Exchange rates and foreign currency calculations are retrieved or processed systemically in the background via Scope infrastructure.
- Both invoice currency values and corresponding CHF values are output to their respective SCOPE CSV columns (Columns 24 through 27).

---

### US-3.10: Automated 6-Digit Tariff Number Padding

**As a** customs declarant,

**I want** incoming 6-digit customs tariff numbers to be automatically padded with zeros to meet the 8-digit compliance requirement,

**So that** truncated tariff entries are corrected before export without manual formatting work.

**Acceptance Criteria:**

- The validation and normalization engine detects any incoming customs tariff numbers containing precisely 6 digits.
- Trailing zeros are appended automatically to expand the string into a valid 8-digit numeric format.
- Tariff numbers already reaching 8 digits pass through the formatting pipeline without modification.

---

## 4 — Administration

### US-4.1: Customer Management

**As a** customs declarant,

**I want** to create and manage customer profiles in the system,

**So that** I can associate parsing templates and invoices with specific importers or consignees.

**Acceptance Criteria:**

- I can create a new customer with a name.
- I can view a list of all customers.
- I can select a customer to see which templates are configured for them.
- Each customer can have multiple templates assigned to them.

---

### US-4.2: User Authentication & Access Control

**As a** customs declarant,

**I want** to log into the system with my credentials and have access to features based on my role,

**So that** only authorized users can manage templates and access customs declaration data.

**Acceptance Criteria:**

- I can log in with a username and password.
- After login, I can access protected features like the Template Manager.
- If my session expires, I am redirected to the login page with a clear notification.
- I can log out at any time from the navigation bar.
- SuperUsers have additional permissions (e.g., deleting templates) that standard users do not.

---

## 5 — Future Enhancements

### US-5.1: Flexible Export Output Methods

**As a** customs declarant,

**I want** to select and configure different output methods for the processed customs data beyond a single CSV file,

**So that** I can integrate the system with varying downstream processes and tools used across different customs workflows.

**Acceptance Criteria:**

- The system supports at least one additional export format or delivery method beyond the standard SCOPE CSV download.
- The user can select the desired output method per export session.
- Each output method produces data that is consistent and equivalent in content to the standard CSV export.
- Output method configuration is saved and reusable across sessions.
