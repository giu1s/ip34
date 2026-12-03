# US-1.5-UI: Document Code & Origin Mapping Display

**Project:** pdlc-ui
**Label:** `backlog::draft`

## User Story

**As a** customs declarant,

**I want** to see the automatically derived document codes per line item based on preference and origin, with the ability to review the applied mapping rule and override if necessary,

**So that** I can verify regulatory document codes are correct before export.

## Description & Context

The UI must display the document code derived by the API for each line item alongside the origin country and preference code that produced it. The mapping logic should be transparent — users should be able to see which rule was applied (e.g., "CH + Pref 300 (Invoice) → N864"). Users must be able to select the declaration type (invoice statement vs. EUR1 certificate) and see the document code update accordingly. Universal codes (7HHF, EA numbers) should be manageable at both invoice and line-item levels.

## Acceptance Criteria

- [ ] **Document code display**: Each line item shows the derived document code alongside the origin country and preference code.
- [ ] **Mapping rule transparency**: A tooltip or detail view shows the applied mapping rule (e.g., "EU + Preference 300 (Invoice statement) → U091").
- [ ] **Declaration type selector**: A dropdown or radio button allows the user to select the declaration type (invoice statement / EUR1 certificate) per item or invoice-wide, with the document code updating dynamically.
- [ ] **Universal code management**: UI controls for adding/removing universal codes (7HHF, EA-NR.) at the invoice level or per line item.
- [ ] **No-code indicator**: Items where no document code applies (third country, no preference) clearly show "None" or equivalent, not a blank that could be confused with a missing value.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
