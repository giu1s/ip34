# US-1.9-API: Systemic Exchange Rate Handling

## User Story

**As an** API consumer,

**I want** the service to retrieve or process exchange rates systemically via Scope infrastructure for foreign currency conversions, and output both invoice currency and CHF values to the correct SCOPE CSV columns,

**So that** multi-currency invoice prices are consistently and accurately translated.

## Description & Context

Invoices may arrive in currencies other than CHF (e.g., EUR, USD). The API must handle currency conversion using systemic exchange rate logic provided by or compatible with the Scope platform. Both the original invoice currency values and the converted CHF equivalents must be written to their respective SCOPE CSV columns (Columns 24–27). No separate UI ticket is needed — the frontend simply displays the rate and converted values returned by the API.

## Acceptance Criteria

- [ ] **Systemic rate retrieval**: Exchange rates are retrieved or processed via Scope infrastructure or a compatible rate source — not hardcoded.
- [ ] **Multi-currency support**: The system handles conversions for common invoice currencies (EUR, USD, GBP, and others) to CHF.
- [ ] **Dual-value output**: Both the original invoice currency value and the CHF converted value are written to Columns 24–27 in the SCOPE CSV.
- [ ] **Rate application**: The exchange rate is applied consistently to all monetary values within an invoice session.
- [ ] **Missing rate handling**: If no exchange rate is available for a given currency, the system generates a warning and leaves the CHF value blank rather than failing.
- [ ] **Rate display data**: The API response includes the applied exchange rate and currency identifier for frontend display.
- [ ] **Unit tests**: Tests cover EUR→CHF conversion, same-currency pass-through (CHF→CHF), missing rate scenarios, and correct column placement.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
