# US-2.4-API: Align Target Fields with the New "Fields and Naming" Table

**Project:** pdlc-api
**Label:** `backlog::draft`

## User Story

**As an** API consumer,

**I want** the targets (data fields) to match the new "Fields and Naming" table,

**So that** the template mapping, validation and CSV export use exactly the agreed standard attributes.

## Description & Context

The business side reduced and changed the standard attributes. Targets, seed data and the `required`/`mandatory` flags must be aligned. Dependent tickets: US-1.4, US-1.6, US-1.7, US-1.8, US-1.11 (API and UI). Existing templates must keep working. The UI loads the targets from this API, so label, flag and scope changes reach the UI without a separate UI ticket (pdlc-ui#103 was dropped for this reason); only the input forms are covered by pdlc-ui#283 and the US-1.x UI tickets.

## Acceptance Criteria

- [ ] **Remove fields**: `table_item_article_number` (Artikelnummer), `table_item_unit_weight` (Gewicht pro Stück), `table_item_unit_price_currency` (Einzelpreis), `preference` (Präferenzvermerk Kopf), `table_item_preference` (Präferenzvermerk Position) and `preference_code` are no longer targets. Existing templates that map them still load; the mappings are ignored.
- [ ] **Rename / redescribe**: `table_item_description` → "Warenbezeichnung"; `table_item_total_weight` → "Gewicht Netto"; `freight_cost_total` → "Fracht- & Zusatzkosten"; `table_item_freight` → "Fracht- & Zusatzkosten anteilig"; `table_item_customs_tariff` description "8 digits (6 digits are padded to 8)".
- [ ] **New targets**: `table_item_preference_code` (scope `input`, per line item, 300 if ticked / 100 default), `preference_proof` (Präferenznachweis, scope `input`, handling still open) and `table_item_discount` (Rabatt anteilig, scope `computed`, `discount × item value / total item values`).
- [ ] **Required flags**: `mandatory` is true exactly for `table_item_origin_country`, `table_item_customs_tariff`, `table_item_total_weight`, `table_item_total_price_currency` and `customs_procedure_code`. `currency` is no longer mandatory. `discount` and `freight_cost_total` are inputs with empty = 0 and never block. `table_item_price_adjusted` blocks only if it cannot be calculated.
- [ ] **Origin country**: All EU member states are exported as `EU` in `table_item_origin_country`.
- [ ] **Migration + seed data**: Alembic migration and seed data reflect the table; the targets endpoint returns the new list and flags.
- [ ] **CSV columns**: CSV export columns follow the new field list, including "Rabatt anteilig" and "Fracht- & Zusatzkosten anteilig".
- [ ] **Old templates in the UI**: A template that still references removed fields can be opened and edited in the template editor and the review view without errors; the removed mappings are hidden.
- [ ] **Unit tests**: Tests cover the seeded targets and flags against the table, EU origin export, and loading of an existing template that still references removed fields.

## Open Points

- How `preference_proof` (invoice declaration vs. EUR.1) is captured.
- Whether `currency` stays optional, since the CHF conversion (US-1.9) needs it.
- Renaming the labels `table_item_total_weight` / `table_item_total_price_currency` would affect seed data and templates; currently kept.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
