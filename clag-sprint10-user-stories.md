# User Stories Sprint 10

## US-2.4: Complete SCOPE Field Coverage in Templates

**As a** customs declarant,

**I want** to configure parsing templates that cover all fields required for the SCOPE customs declaration,

**So that** I can generate complete customs export files without missing columns or needing to manually add data outside the system.

**Acceptance Criteria:**
- The following fields are available:
  - Rechnungsnummer, Rechnungsdatum, Empfänger Name, Empfänger Land, Währung
  - Warenbezeichnung, Menge
  - Zolltarifnummer (8 digits), Ursprungsland, Gewicht Netto, Warenwert
  - Verfahrenscode, Rabatt, Fracht- & Zusatzkosten
  - Präferenz (100 / 300)
- The CSV contains the calculated columns "Rabatt anteilig" and "Fracht- & Zusatzkosten anteilig".
- Each field indicates whether it is required or optional for the download.
---

## US-1.5: Export Block for Missing Mandatory Fields

**As a** customs declarant,

**I want** the system to block the SCOPE CSV download as long as one of the mandatory fields (tariff number, country of origin, preference, net weight, goods value, currency, discount, goods value after discount, freight & additional costs, total goods value, procedure code) has no value, while missing optional fields only trigger warnings,

**So that** I never export data that is too incomplete to be useful and would otherwise have to be re-entered manually in Scope.

**Acceptance Criteria:**

- The download is blocked if at least one mandatory field has no value for any line item. A value of 0 counts as filled.
- Entered by the user: the procedure code (4000 or 4200) has no default and must be selected. Discount and freight & additional costs count as 0 if nothing is entered and do not block the download.
- Calculated fields (discount per item, goods value after discount, freight per item, total goods value) block the download only if they cannot be calculated.
- The preference is set by the user with the tick box (see US-3.4) and always has the value 100 or 300, so it never blocks the download.
- The tariff number must have 8 digits (6 digits are padded automatically).
- The review lists every missing mandatory field together with the affected line item, and I can fix it directly there.
- As soon as all mandatory fields are filled, the download is available again without reloading the page.
- Missing optional fields generate non-blocking warnings and do not prevent the download.
- When downloading several files at once, incomplete files are marked and left out; complete files are still downloaded.
- The same rules apply if the download is requested without the user interface.
- All columns of the target SCOPE format are written to the export file, leaving unprovided optional fields blank.
---

## US-3.4: Flexible Preference Marker Parsing & Manual Validation

**As a** customs declarant,

**I want** the system to determine the preference code of each line item from a marker character in the invoice,

**So that** the exported data can be imported directly into Scope with preference code 100 or 300.

**Acceptance Criteria:**
- The system determines the preference code per line item (Warenposition) from a marker character in the invoice (e.g., *, a country code, or (CH)).
- Each line item in the preview has a "Präferenz" tick box. The default value is extracted form the marker character (marker → 300, no marker → 100)
- Ticked → the CSV contains 300 (preferential); not ticked → the CSV contains 100 (non-preferential).
- The tick boxes stay as it was set them when the user switches between files.
- The exported CSV contains the final value (100 or 300) in the preference column, so it can be imported into Scope as is.
- A marker on the invoice (for example *, a country code or (CH)) set the tick box; the decision is always reviewed by the user.

---

## Not Part of the Product

Automatic document codes (for example N864, U091) are not included, as agreed on 19.10.2026. You maintain the document codes in SCOPE after the CSV import.

