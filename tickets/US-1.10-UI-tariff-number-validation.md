# US-1.10-UI: Tariff Number Validation & Padding Indicator

## User Story

**As a** customs declarant,

**I want** to see which tariff numbers were automatically padded from 6 to 8 digits, and be warned about tariff numbers with non-standard lengths,

**So that** I can verify tariff number corrections and address invalid entries before export.

## Description & Context

The UI must visually indicate tariff numbers that were auto-corrected (padded from 6 to 8 digits) and flag those with non-standard lengths or non-numeric characters. Auto-padded values should show the original and corrected values. The user should be able to manually edit tariff numbers in the validation view.

## Acceptance Criteria

- [ ] **Auto-pad indicator**: Tariff numbers that were automatically padded from 6 to 8 digits are marked with a visual indicator (e.g., icon, badge) showing the transformation (e.g., "850440 → 85044000").
- [ ] **Non-standard length warning**: Tariff numbers with lengths other than 6 or 8 digits are highlighted with an error/warning indicator and the actual digit count.
- [ ] **Non-numeric warning**: Tariff numbers containing non-numeric characters are flagged with an error indicator.
- [ ] **Manual edit**: An editable field allows the user to manually correct any tariff number directly in the validation view.
- [ ] **Validation on edit**: When the user manually edits a tariff number, the same validation rules (length check, numeric check) are applied in real-time with immediate feedback.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
