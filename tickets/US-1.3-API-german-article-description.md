# US-1.3-API: German Article Description Standardization Logic

## User Story

**As an** API consumer,

**I want** the parsing pipeline to detect, prioritize, and validate German-language article descriptions, flagging non-German descriptions that lack a German equivalent,

**So that** Column 14 (Bezeichnung) in the SCOPE CSV is populated exclusively with German terms compliant with customs language requirements.

## Description & Context

The API parsing pipeline must identify article descriptions from source invoices and determine their language. German descriptions ("Bezeichnung") are prioritized for Column 14. When only an English or other foreign-language description ("Description") is found without a corresponding German equivalent, the system must generate a warning for manual translation. Recognized proper nouns and common foreign technical terms (e.g., brand names, standard industry terms) are exempt from the German-only rule.

## Acceptance Criteria

- [ ] **Language detection**: The parsing service identifies whether extracted article descriptions are in German or another language.
- [ ] **German prioritization**: When both German and English descriptions exist for an item, the German description is selected for Column 14.
- [ ] **Missing German warning**: When a foreign-language description has no German equivalent, a structured warning is generated (`field: Bezeichnung`, `type: missing_translation`, `original_text`, `source_language`).
- [ ] **Proper noun exemption**: Recognized proper nouns and common foreign technical terms pass through without triggering translation warnings (configurable exemption list).
- [ ] **Column 14 output**: Column 14 in the CSV output contains only German text or exempted terms; no untranslated foreign descriptions are silently written.
- [ ] **Unit tests**: Tests cover German-only input, English-only input, bilingual input, and proper noun exemption scenarios.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
