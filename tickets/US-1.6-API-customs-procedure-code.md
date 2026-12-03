# US-1.6-API: Customs Procedure Code Selection & 4200 Compliance Enforcement

**Project:** pdlc-api
**Label:** `backlog::draft`

## User Story

**As an** API consumer,

**I want** the service to accept a manually selected customs procedure code (4000, 4200) per invoice session and automatically enforce mandatory sub-codes when procedure 4200 is selected,

**So that** standard imports and VAT-exempt re-exports are correctly categorized with all required supplementary codes.

## Description & Context

The procedure code is a per-session parameter set by the user. When procedure code 4200 is selected, the API must automatically inject the mandatory document code Y044 (which replaces the legacy Y004 code). The system must support mixed procedure code usage per customer — e.g., one customer may use 4000 for some invoices and 4200 for others. Only 4000 and 4200 are offered; the procedure code is required (no default) and the export is blocked until one is selected (see US-1.11).

## Acceptance Criteria

- [ ] **Procedure code acceptance**: The API accepts procedure codes `4000` and `4200` as valid input per invoice session.
- [ ] **Y044 auto-injection**: When procedure code `4200` is selected, the system automatically appends document code `Y044` to the document code list for the session.
- [ ] **Legacy Y004 exclusion**: The legacy code `Y004` is never generated; `Y044` is used exclusively for 4200 compliance.
- [ ] **Mixed usage support**: Different invoice sessions for the same customer can use different procedure codes without conflict.
- [ ] **Procedure code in CSV**: The selected procedure code is written to the correct column in the SCOPE CSV output.
- [ ] **Unit tests**: Tests cover each procedure code selection, Y044 auto-injection for 4200, and verification that Y004 is never emitted.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
