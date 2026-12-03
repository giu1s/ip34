# US-1.6-UI: Customs Procedure Code Selection Interface

**Project:** pdlc-ui
**Label:** `backlog::draft`

## User Story

**As a** customs declarant,

**I want** to manually select the customs procedure code (4000 or 4200) per invoice session from a dropdown, with visual confirmation of automatically enforced sub-codes,

**So that** I can correctly categorize the import type and verify that mandatory supplementary codes like Y044 are applied.

## Description & Context

The UI must provide a procedure code selector at the invoice session level. When the user selects 4200, the UI should immediately show a confirmation that Y044 has been automatically added. The selector should clearly list available procedure codes with brief descriptions. The selection must persist for the session and be visible in the CSV preview.

## Acceptance Criteria

- [ ] **Procedure code dropdown**: A dropdown or select control at the invoice session level offers procedure codes `4000` and `4200` with brief descriptions (e.g., "4000 - Standard import", "4200 - VAT-exempt re-export").
- [ ] **Y044 confirmation**: When `4200` is selected, a visible confirmation tag/badge immediately appears indicating "Y044 automatically applied."
- [ ] **Session persistence**: The selected procedure code persists throughout the invoice session and is reflected in the CSV preview.
- [ ] **No default**: The dropdown has no default; the procedure code is required and the export stays blocked until 4000 or 4200 is selected.
- [ ] **Change warning**: Changing the procedure code mid-session displays a confirmation dialog noting that dependent document codes will be recalculated.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
