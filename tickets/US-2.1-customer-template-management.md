# US-2.1: Template Management & Administration

## User Story

**As a** customs declarant (SuperUser),

**I want** to edit, review, and delete existing parsing templates with appropriate safety mechanisms,

**So that** I can maintain and correct templates over time without risk of accidental data loss.

## Acceptance Criteria

- When viewing the template list, I can select any existing template and modify its field mappings, parsing regions, or metadata.
- Changes to a template are saved explicitly — the system does not auto-save partial edits.
- I can delete a template that is no longer needed or was created incorrectly.
- Before a template is permanently deleted, the system displays a clear warning dialog stating the consequences and requiring explicit confirmation.
- After deletion, the template is no longer available in the template list or selectable in the productive workflow.
- Only users with SuperUser privileges can delete templates; standard users can view and use templates but cannot remove them.

---

_Implementation tickets: #102, #197_
