# US-1.2-API: External Article Number Column Suppression

## User Story

**As an** API consumer,

**I want** Column 12 ("External Art.-no.") to always be output as an empty string in the CSV generation logic, with no data extraction or transformation attempted for this column,

**So that** unused customer-specific article mapping fields do not contaminate the customs data export.

## Description & Context

Column 12 in the SCOPE CSV format is designated as entirely unused per verified customer decisions. The API must ensure that no parser, transformer, or mapping logic attempts to populate this column. The column must still exist in the output (to maintain the 27-column structure) but must always contain an empty value. No separate UI ticket is needed — the field is simply absent from any editable view.

## Acceptance Criteria

- [ ] **Column 12 always empty**: The CSV generation service writes an empty string for Column 12 ("External Art.-no.") on every row, regardless of input data.
- [ ] **No extraction logic**: No data extraction, transformation, or mapping pipeline targets Column 12 during invoice/PDF parsing.
- [ ] **Column position preserved**: Column 12 remains in its correct ordinal position within the 27-column SCOPE CSV structure.
- [ ] **UI exclusion**: Column 12 is excluded from any editable data entry view in the frontend (no manual input possible).
- [ ] **Unit tests**: Tests verify that Column 12 is always empty in generated CSV output across various input scenarios.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
