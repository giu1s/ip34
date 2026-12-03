# US-1.11-API: Export Block for Missing Mandatory Fields

**Project:** pdlc-api
**Label:** `backlog::draft`

## User Story

**As an** API consumer,

**I want** the CSV export endpoint to reject requests in which at least one mandatory field has no value, while missing optional fields only produce warnings,

**So that** incomplete data that would have to be re-entered manually in Scope is never exported (see US-1.5).

## Description & Context

Validation currently runs only in the UI; the backend only rejects completely empty input, and in the UI every empty field is treated as mandatory. This ticket narrows the blocking behavior to the mandatory fields and enforces it in the API as well, so it cannot be bypassed by calling `POST /csv/download` directly. Mandatory fields are defined on the targets via a `mandatory` flag. Missing optional fields no longer block and only produce warnings (supersedes US-1.1-API for the mandatory fields).

**Mandatory fields (agreed with the business side):** per line item Zolltarifnummer (8 digits), Ursprungsland, Gewicht Netto and Warenwert; per invoice Verfahrenscode (4000 or 4200, no default). Rabatt and Fracht- & Zusatzkosten are entered by the user and count as `0` if empty, so they never block. Not mandatory (warning only): Rechnungsnummer, Rechnungsdatum, Warenbezeichnung, Währung. The calculated columns "Rabatt anteilig" and "Fracht- & Zusatzkosten anteilig" block only if they cannot be calculated. Preference is always 100 or 300 (US-1.4) and never blocks. A field counts as present if it is not null and not empty/whitespace after trimming; a numeric `0` counts as present.

Currency and procedure code are entered once per invoice and apply to every line item (per the export file structure). Open points: `0` for goods value and net weight; Währung is no longer mandatory, but the CHF conversion (US-1.9) needs it — to be clarified with the business side.

## Acceptance Criteria

- [ ] **Mandatory flag**: Targets carry a `mandatory` flag (migration + seed data); the flags are set for exactly the fields listed above and the flag is returned by the targets endpoint. Seed data is verified against this list.
- [ ] **Export block**: `POST /csv/download` returns `422` and generates no CSV if at least one mandatory field has no value.
- [ ] **Structured error**: The error body lists all missing mandatory fields (`field`, `line_item`, `rule: "required_for_export"`, `message`), not just the first.
- [ ] **Per line item**: Line-item fields are checked for every position; a single position with a missing value blocks the export.
- [ ] **Optional fields unchanged**: Missing optional fields do not block; the CSV is generated with empty strings for them.
- [ ] **Unit tests**: Tests cover fully populated data, each mandatory field missing individually, `0` for discount/freight (allowed), whitespace-only values (blocked), and only an optional field missing (not blocked).

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
