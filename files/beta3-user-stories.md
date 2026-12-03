# Beta 3 Release (B3): User Stories

## US-3.4: Flexible Preference Marker Parsing & Manual Validation

**As a** customs declarant,

**I want** the system to determine the preference code of each line item from a marker character in the invoice,

**So that** the exported data can be imported directly into Scope with preference code 100 or 300.

**Acceptance Criteria:**

- The system determines the preference code per line item (Warenposition) from a marker character in the invoice (e.g., `*`, a country code, or `(CH)`).
- During template selection, the user assigns the field where the marker appears and specifies which marker character indicates preference.
- The system normalizes the marker directly to the Scope values:
  - No marker → 100 (non-preferential)
  - Specified marker present → 300 (preferential)
- Each line item shows its resulting preference code (100 or 300) in the data review.
- The exported CSV contains the final value (100 or 300) in the preference column, so it can be imported into Scope as is.
- Non-empty values that do not match the specified marker (e.g., DIV, unknown) trigger a warning showing the raw value and require manual review during validation.
- The user can set the preference code of a line item to 100 or 300 manually, which resolves the warning.

---

## US-3.6: Customs Procedure Code Selection

**As a** customs declarant,

**I want** to manually select the active customs procedure code (4000 or 4200),

**So that** standard imports and VAT-exempt re-exports are correctly categorized.

**Acceptance Criteria:**

- Before download, the user selects the procedure code (4000 or 4200) once per invoice session. This accommodates mixed usage per customer (e.g., Belimed invoices using both 4000 and 4200).
- The procedure code is a user selection only; it is not extracted from the PDF.
- The system writes the selected procedure code as a new column to each line item (Warenposition) in the exported CSV.

---

## US-3.7: Proportional Freight Cost Allocation by Weight

**As a** customs declarant,

**I want** total freight and additional costs to be distributed across line items proportionally based on item weight,

**So that** item-level declaration values reflect accurate weight-based transportation distribution rules.

**Acceptance Criteria:**

- Before download, the user can enter the total freight and additional costs for the invoice session.
- The system allocates the costs to each line item proportionally to item weight against total shipment weight.
- If weight is not available, the system allocates the costs proportionally to the goods value (EUR) of each line item instead. The fallback applies to the whole invoice, so weight and value bases are never mixed.
- The freight is allocated on the net goods value, i.e. after the discount (US-3.8).
- Resulting position freight values are rounded to 2 decimal places, any rounding remainder is assigned so that the values add up to the total, and the freight is factored into the final line-item declaration value.

---

## US-3.8: Flexible Global Discount Handling & Order of Operations

**As a** customs declarant,

**I want** the system to apply invoice-level global discounts to goods values before freight is distributed,

**So that** price reductions and transportation allocations follow the correct mathematical sequence.

**Acceptance Criteria:**

- Before download, the user can enter the global discount for the invoice session (invoice-wide percentage or amount).
- The system always allocates the discount across line items proportionally to goods value (EUR), never by weight.
- The processing strictly enforces the order of operations: discounts are applied first, then freight allocation (US-3.7) runs on the net goods value.
- The calculation works for any combination of discount and freight (discount only, freight only, both, neither). The order discount → freight always applies, regardless of the order in which the user enters the values.

---

## US-3.9: Currency per Line Item

**As a** customs declarant,

**I want** to set the "Währung" label in the template so that the invoice currency is extracted from the PDF and included on every line item in the export,

**So that** each position carries the correct currency when imported into Scope.

**Acceptance Criteria:**

- The template allows setting a "Währung" label on the position of the currency in the PDF (optional, at most once per template).
- The extraction returns the currency (e.g., EUR, CHF, USD) as one single value for the invoice, not as a value per line item.
- Before download, the extracted currency is shown to the user, who must confirm it or correct it.
- The confirmed currency is written as a new column to each line item (Warenposition) in the exported CSV.
- If the label is not set in the template or no currency can be extracted, the system shows a warning and the user must select the currency manually before download.
