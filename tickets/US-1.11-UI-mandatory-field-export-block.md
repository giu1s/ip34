# US-1.11-UI: Export Block & Missing Mandatory Field Display

**Project:** pdlc-ui
**Label:** `backlog::draft`

## User Story

**As a** customs declarant,

**I want** the CSV download to be blocked and every missing mandatory field to be listed as long as one of them has no value, while missing optional fields only trigger warnings,

**So that** I can fill in the gaps before exporting instead of delivering data to Scope that is too incomplete to be useful (see US-1.5).

## Description & Context

Currently every empty field is `missing` and blocks the export. The UI must distinguish between mandatory fields, which block the export, and all other fields, which only produce a non-blocking warning. The mandatory flag is read from the targets returned by the API. Mandatory fields: per line item Zolltarifnummer (8 digits), Ursprungsland, Gewicht Netto, Warenwert; per invoice Verfahrenscode (4000 or 4200, no default). Rabatt and Fracht- & Zusatzkosten are optional inputs (empty = 0). Rechnungsnummer, Rechnungsdatum, Warenbezeichnung and Währung only produce warnings. Relevant code: `extractedFieldValidation.ts`, `tableExtractionReview.ts`, `ReviewView.tsx` (`getReadyUploads`, `isCurrentReady`).

## Acceptance Criteria

- [ ] **Differentiated status**: `FieldStatus` gains `warning`. Empty mandatory fields stay `missing` (blocking); empty non-mandatory fields become `warning` (non-blocking). `invalid` behavior is unchanged.
- [ ] **Export gating**: Only missing mandatory fields and invalid values block the export. The export button is disabled with a tooltip showing the number of missing mandatory fields.
- [ ] **Missing field list**: Missing mandatory fields are listed with the affected line item in an error-styled panel, distinct from the amber warning panel for optional fields.
- [ ] **Jump to field**: Clicking an entry focuses the field for inline editing.
- [ ] **Live re-validation**: After an inline edit, validation re-runs and the export button is enabled as soon as all mandatory fields are filled.
- [ ] **Multi-file export**: Files with missing mandatory fields are excluded from the batch export and marked in the file list; the button shows only the count of exportable files.
- [ ] **Unit tests**: Tests cover the status split (missing vs. warning), export gating, and the multi-file case.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
