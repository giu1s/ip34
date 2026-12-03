# US-1.1-UI: Non-Blocking Validation Warning Display for CSV Export

## User Story

**As a** customs declarant,

**I want** to see clear, non-blocking warning notifications in the validation UI when mandatory or optional fields are missing, while the CSV export button remains active and clickable,

**So that** I am informed of data gaps without being prevented from generating and exporting the SCOPE CSV.

## Description & Context

The UI must consume the structured warning list returned by the API validation endpoint and render it as a visible but non-blocking notification panel (e.g., warning banner, collapsible alert list). The export/download action must remain fully enabled regardless of warning presence. Warnings should clearly indicate which fields are missing and their severity, allowing the user to make an informed decision about proceeding.

## Acceptance Criteria

- [ ] **Warning notification panel**: Missing field violations are displayed in a dedicated warning panel/section in the validation UI, styled distinctly from error states (e.g., amber/yellow, not red).
- [ ] **Export button always active**: The CSV export/download button is never disabled or hidden due to validation warnings; it remains fully clickable at all times.
- [ ] **Per-field warning detail**: Each warning entry shows the affected field name, a human-readable message, and severity level.
- [ ] **Dismissible/collapsible warnings**: The warning panel can be collapsed or dismissed by the user without affecting export functionality.
- [ ] **Empty state**: When no warnings exist, the warning panel is hidden or shows a success confirmation.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
