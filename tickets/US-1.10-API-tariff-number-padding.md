# US-1.10-API: Automated 6-Digit Tariff Number Padding to 8 Digits

## User Story

**As an** API consumer,

**I want** the normalization engine to detect 6-digit customs tariff numbers and automatically pad them with trailing zeros to produce valid 8-digit tariff numbers,

**So that** truncated tariff entries are corrected before CSV export without manual formatting.

## Description & Context

Some source documents provide customs tariff numbers in a truncated 6-digit format. The SCOPE CSV requires 8-digit tariff numbers. The API normalization engine must detect exactly 6-digit numeric tariff entries and append two trailing zeros ("00") to produce valid 8-digit values. Tariff numbers that are already 8 digits must pass through unmodified. Numbers with lengths other than 6 or 8 should generate a warning.

## Acceptance Criteria

- [ ] **6-digit detection**: The normalization engine identifies tariff numbers containing exactly 6 digits.
- [ ] **Trailing zero padding**: Detected 6-digit tariff numbers are padded with `00` to produce an 8-digit string (e.g., `850440` → `85044000`).
- [ ] **8-digit pass-through**: Tariff numbers already 8 digits long pass through the formatting pipeline unmodified.
- [ ] **Non-standard length warning**: Tariff numbers with lengths other than 6 or 8 digits generate a structured warning (`type: invalid_tariff_length`, `raw_value`, `digit_count`).
- [ ] **Numeric validation**: The normalization engine verifies that the tariff number consists of digits only; non-numeric characters generate a warning.
- [ ] **Unit tests**: Tests cover 6-digit padding, 8-digit pass-through, non-standard lengths (4, 7, 10 digits), and non-numeric input.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
