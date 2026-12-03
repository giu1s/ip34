# US-1.3-UI: German Article Description Validation & Translation Prompt

## User Story

**As a** customs declarant,

**I want** to see warnings when article descriptions lack a German translation, with the ability to manually enter or correct the German description inline,

**So that** I can ensure all descriptions in Column 14 meet customs language requirements before export.

## Description & Context

The UI must display translation warnings returned by the API for items missing German descriptions. The user should be able to view the original foreign-language description alongside an editable field for the German translation. Items with proper noun exemptions should be visually distinguished. The interface should guide the user through resolving all translation warnings before export, without blocking the export itself.

## Acceptance Criteria

- [ ] **Translation warning display**: Items missing a German description are highlighted with a warning indicator showing the original text and source language.
- [ ] **Inline German editing**: An editable text field is provided for each flagged item, allowing the user to type the German translation directly in the validation view.
- [ ] **Exemption indicator**: Items with proper noun or foreign term exemptions are visually marked (e.g., badge or icon) to indicate no translation is required.
- [ ] **Warning resolution tracking**: As the user provides German translations, the corresponding warnings are resolved and removed from the warning panel.
- [ ] **Bilingual preview**: In the data review, both the original description and the German description (Bezeichnung) are visible side-by-side for verification.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
