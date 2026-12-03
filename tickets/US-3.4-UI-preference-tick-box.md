# US-3.4-UI: Preference Tick Box Prefilled from the Detected Preference Code

**Project:** pdlc-ui
**Label:** `backlog::draft`, `UI`

## User Story

**As a** customs declarant,

**I want** to see per line item a tick box that is prefilled from the preference marker found on the invoice, and to change it myself,

**So that** the exported CSV contains the preference code (100 or 300) that I have checked and confirmed.

## Description & Context

The preference code is already detected from the marker (a marker means 300, no marker means 100; the marker is set in the template). The review shows this code only as a value. This ticket adds a "Präferenz" tick box per line item in the overview/preview: ticked = 300, not ticked = 100. The box starts with the detected code, and the declarant has the final decision. The UI sends the final value (`300` or `100`) of every line item to the CSV download. No API change is needed.

## Acceptance Criteria

- [ ] **Prefilled**: Each line item has a "Präferenz" tick box; it is ticked if the detected code is 300 and not ticked if it is 100.
- [ ] **Own decision**: The user can tick or untick the box per line item; the resulting code (`300` / `100`) is shown next to it.
- [ ] **Bulk action**: All line items can be ticked or unticked at once from the invoice-level controls.
- [ ] **Kept**: The state is kept while navigating between files.
- [ ] **Value sent to the download**: The request to the CSV download contains for every line item `300` (ticked) or `100` (not ticked), never empty.
- [ ] **Not blocking**: Either state is valid and never blocks the download.
- [ ] **Unit tests**: Tests cover the prefill from 300 and 100, toggling, bulk action and the values in the download request.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
