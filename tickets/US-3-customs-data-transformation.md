# 3 — Customs Data Transformation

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
