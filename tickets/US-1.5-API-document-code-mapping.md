# US-1.5-API: Dynamic Document Code & Origin Mapping Engine

**Project:** pdlc-api
**Label:** `backlog::draft`

## User Story

**As an** API consumer,

**I want** the service to automatically derive benefit types and document codes based on the combination of preference status (100/300) and origin country, using the verified mapping matrix,

**So that** accurate regulatory document codes are generated without manual lookups.

## Description & Context

The API must implement the verified document code mapping matrix that combines origin country/region classification with preference status to produce the correct regulatory document code. The mapping must distinguish between invoice-based and certificate-based (EUR1) preference declarations. The engine must also support universal codes like 7HHF and EA numbers (EA-NR. 0010) for line-item or invoice-wide inclusion.

## Acceptance Criteria

- [ ] **CH mapping**: CH origin + Preference 300 (invoice statement) → `N864`; CH origin + Preference 300 (EUR1 certificate) → `N954`; CH without preference (100) → no document code.
- [ ] **EU as origin value**: The origin country (Ursprungsland) of all EU member states is output as `EU` in the CSV (not as DE, FR, IT, etc.); the mapping uses the preference code from the declarant decision (US-1.4).
- [ ] **EU mapping**: EU-27 origin + Preference 300 (invoice statement) → `U091`; EU-27 origin + Preference 300 (EUR1 certificate) → `U090`; EU without preference (100) → no document code.
- [ ] **PEM Agreement mapping**: PEM Agreement countries + Preference 300 → `N864`.
- [ ] **Third country mapping**: Third countries → no document code regardless of preference.
- [ ] **Country classification service**: A configurable country/region classification registry (CH, EU-27 member list, PEM countries, third countries) is used to determine origin grouping.
- [ ] **Declaration type detection**: The engine distinguishes between invoice-based preference statements and EUR1 certificate-based declarations to select the correct code variant.
- [ ] **Universal code support**: Codes `7HHF` and EA numbers (`EA-NR. 0010`) can be included at the invoice level or per line item as required.
- [ ] **Unit tests**: Tests cover all matrix combinations (CH/EU/PEM/third × 100/300 × invoice/EUR1) and universal code inclusion.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
