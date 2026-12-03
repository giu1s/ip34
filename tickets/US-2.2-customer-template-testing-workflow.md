# US-2.2: Template Testing & Productive Workflow Transition

## User Story

**As a** customs declarant,

**I want** to test a template by previewing the parsed output before applying it to production, and seamlessly transition from template creation into the productive customs workflow,

**So that** I can verify extraction accuracy and immediately use a validated template without redundant re-selection steps.

## Acceptance Criteria

- During template testing, I can see a preview of the parsed output data in a structured format that matches the final CSV column layout.
- The preview allows me to compare the extracted data against the source PDF to spot mapping errors, missing fields, or incorrect values.
- Fields that could not be extracted or are empty are clearly highlighted in the preview.
- After saving a new or edited template, the system offers a direct option to use it immediately in the productive customs workflow.
- When choosing to use the template directly from the save confirmation, I do not need to re-select the customer or template — they are pre-filled automatically.
- When assigning attributes during template creation in draft mode, the template is immediately associated and ready for use without requiring a separate assignment step.

---

_Implementation tickets: #109, #170, #220_
