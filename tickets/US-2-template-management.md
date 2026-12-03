# 2 — Template Management

### US-2.1: Template Creation with Visual Field Mapping

**As a** customs declarant,

**I want** to create reusable parsing templates by visually mapping fields on a sample invoice PDF to customs-relevant target attributes,

**So that** future invoices with the same layout can be automatically extracted without repeating the configuration.

**Acceptance Criteria:**

- I can create a new template, give it a name, and assign it to a customer.
- I can upload a sample PDF and see the system's detected text regions overlaid on the document.
- I can click on detected text regions or draw custom rectangles to define extraction zones.
- I can link each extraction zone to a target field (e.g., invoice number, tariff number, item description).
- I can define table/line-item extraction areas for repeating rows of customs positions.
- The template shows its status (Draft, Ready) so I know whether it is validated for productive use.
- I can save the template once all required fields are mapped, and it becomes available for productive extraction.

---

### US-2.2: Template Editing & Deletion

**As a** customs declarant (SuperUser),

**I want** to edit, review, and delete existing parsing templates with appropriate safety mechanisms,

**So that** I can maintain and correct templates over time without risk of accidental data loss.

**Acceptance Criteria:**

- When viewing the template list, I can select any existing template and modify its field mappings, parsing regions, or metadata.
- Changes to a template are saved explicitly — the system does not auto-save partial edits.
- I can delete a template that is no longer needed or was created incorrectly.
- Before a template is permanently deleted, the system displays a clear warning dialog stating the consequences and requiring explicit confirmation.
- After deletion, the template is no longer available in the template list or selectable in the productive workflow.
- Only users with SuperUser privileges can delete templates; standard users can view and use templates but cannot remove them.

---

### US-2.3: Template Testing & Productive Workflow Transition

**As a** customs declarant,

**I want** to test a template by previewing the parsed output before applying it to production, and seamlessly transition from template creation into the productive customs workflow,

**So that** I can verify extraction accuracy and immediately use a validated template without redundant re-selection steps.

**Acceptance Criteria:**

- During template testing, I can see a preview of the parsed output data in a structured format that matches the final CSV column layout.
- The preview allows me to compare the extracted data against the source PDF to spot mapping errors, missing fields, or incorrect values.
- Fields that could not be extracted or are empty are clearly highlighted in the preview.
- After saving a new or edited template, the system offers a direct option to use it immediately in the productive customs workflow.
- When choosing to use the template directly from the save confirmation, I do not need to re-select the customer or template — they are pre-filled automatically.
- When assigning attributes during template creation in draft mode, the template is immediately associated and ready for use without requiring a separate assignment step.

---

### US-2.4: Complete SCOPE Field Coverage in Templates

**As a** customs declarant,

**I want** to configure parsing templates that cover all 43 fields of the export file structure,

**So that** I can generate complete customs export files without missing columns or needing to manually add data outside the system.

**Acceptance Criteria:**

- All 43 columns of the export file structure are available as fields; each has a defined source (template mapping, manual input, calculation or fixed value), and only template-mapped fields are configured in the template.
- Each field indicates whether it is mandatory, optional, or conditional for the customs declaration.
- Fields not mapped in a template produce an empty value in the export without blocking the process.
- Existing templates remain functional after new fields are introduced.

---

### US-2.5: Configurable Table Parsing Method

**As a** customs declarant,

**I want** to select and configure the table parsing method used for extracting line-item data from invoices,

**So that** I can accurately extract customs-relevant positions regardless of differing PDF table layouts across suppliers.

**Acceptance Criteria:**

- The user can choose from available table parsing methods when configuring a template.
- Each parsing method can be configured with relevant parameters to match the specific table layout of the invoice.
- The selected parsing method is saved as part of the template and applied automatically during productive use.
- The user can test the selected method against a sample PDF and preview the extracted table data before saving.

---

### US-2.6: Template Version Control & Reversion

**As a** customs declarant,

**I want** the system to keep a version history of parsing templates and allow me to revert to a previous version,

**So that** I can recover from incorrect template changes without losing a known working configuration.

**Acceptance Criteria:**

- Each time a template is saved, the previous version is preserved in a version history.
- The user can view the list of previous versions for a template with timestamps and, where available, a summary of changes.
- The user can revert a template to any previous version from the version history.
- Reverting to a previous version does not delete newer versions from the history.
