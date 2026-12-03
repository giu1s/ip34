# US-1.4-API: Preference Code from Declarant Decision (100 / 300)

**Project:** pdlc-api
**Label:** `backlog::draft`

## User Story

**As an** API consumer,

**I want** the preference code of each line item to be taken from the declarant's decision (preference yes/no) and written to the CSV as 300 or 100,

**So that** the assessment of preference, which depends on several factors, is made by the customs declarant and not guessed by the parser.

## Description & Context

Whether preference applies depends on several factors and is decided by the customs declarant in the overview/preview (tick box per line item, see US-1.4-UI). The API therefore no longer derives the preference code from markers on the invoice (`*`, `CH`, `(CH)`, header-level declarations). The line item carries a boolean (e.g. `preference`); the API maps it to the CSV value. Marker parsing, header-to-line propagation and the "unrecognized marker" / "missing origin statement" warnings are dropped from this ticket. The preference code remains the input for the document code mapping (US-1.5-API).

## Acceptance Criteria

- [ ] **Input**: Each line item accepts a preference flag (true/false); if the flag is missing it is treated as false.
- [ ] **Mapping**: Flag true → preference code `300`; flag false or missing → `100`. No other values are produced.
- [ ] **CSV output**: The preference code is written to the preference column of the SCOPE CSV as `300` or `100`.
- [ ] **Never blocking**: A missing flag does not block the export (see US-1.11-API).
- [ ] **No marker parsing**: The API does not derive the preference code from invoice markers.
- [ ] **Unit tests**: Tests cover flag true (300), flag false (100), flag missing (100), and the value written to the CSV.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
