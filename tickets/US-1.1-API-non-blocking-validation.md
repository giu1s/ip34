# US-1.1-API: Non-Blocking Validation Engine for CSV Export

## User Story

**As an** API consumer,

**I want** the validation endpoint to execute all field-level validation rules and return structured warning payloads without rejecting the CSV generation request,

**So that** the export operation is never blocked due to missing optional or mandatory fields.

## Description & Context

The validation pipeline must evaluate all 27 SCOPE CSV columns against their field requirement rules (mandatory, optional, conditional). When violations are detected, the API must collect them as typed warning objects (field name, violation type, severity) and attach them to the response — but must never return an HTTP error or prevent the CSV payload from being generated. The CSV generation endpoint must remain idempotent and always produce a complete 27-column output file, leaving unprovided optional fields as empty strings.

## Acceptance Criteria

- [ ] **Warning collection**: The validation service collects all field violations into a structured list (`field`, `rule`, `severity: warning`, `message`) and returns them alongside the CSV payload in the API response.
- [ ] **No hard-block on missing fields**: The CSV generation endpoint never returns a 4xx/5xx status code solely due to missing optional or mandatory field data; it always produces a 200 response with the CSV content.
- [ ] **Full 27-column output**: The generated CSV always contains exactly 27 columns matching the SCOPE format specification, with unprovided optional fields written as empty strings.
- [ ] **Validation rule registry**: All field validation rules (mandatory, optional, conditional) are codified in a centralized rule registry or configuration that the validation engine consults.
- [ ] **Unit tests**: Validation engine unit tests cover scenarios for fully populated data, partially missing data, and entirely empty data — all producing valid CSV output plus appropriate warnings.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
