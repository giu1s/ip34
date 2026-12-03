# US-3.11-UI: Summary of All Goods Values with Discount and Freight Applied

**Project:** pdlc-ui
**Label:** `backlog::draft`, `UI`

## User Story

**As a** customs declarant,

**I want** to see in the review the sum of the goods values (Warenwert) of all line items, with the discount and the freight & additional costs already applied,

**So that** I can check the total value of the declaration before I download the CSV.

## Description & Context

The review shows the values per line item, but no total. The summary shows the sum of "Warenwert nach Rabatt und Fracht" of all line items, i.e. every line item's goods value after the discount was subtracted and the freight & additional costs were added. This is the value that ends up in the CSV, so the declarant can compare it with the invoice total. The per-item values come from the calculation that is already used for "Rabatt anteilig", "Fracht- & Zusatzkosten anteilig" and "Warenwert nach Rabatt und Fracht". If the response does not contain the total, the UI sums the line items; a separate API ticket is then not needed.

## Acceptance Criteria

- [ ] **Total visible**: The review shows one total: the sum of "Warenwert nach Rabatt und Fracht" of all line items, in the invoice currency.
- [ ] **Basis shown**: Next to the total, the sum of the original goods values, the discount and the freight & additional costs are shown as small supporting lines, so the total can be followed.
- [ ] **All line items included**: Every line item of the file is included; items without a value are highlighted and named.
- [ ] **Matches the line items**: The total equals the sum of the per-item column; a deviation is shown as a warning.
- [ ] **Live**: The total updates immediately after every edit of a value, of the discount or of the freight.
- [ ] **No input = 0**: An empty discount or freight counts as 0.
- [ ] **Per file**: With several files, the summary belongs to the selected file.
- [ ] **Unit tests**: Tests cover the total with and without discount and freight, items with missing values and the update after an edit.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
