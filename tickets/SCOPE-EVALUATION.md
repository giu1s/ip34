# Scope Evaluation

One team member dropped out mid-project. With less capacity, we can't deliver everything originally planned for the remaining releases (Beta 2, Beta 3, Final). This document lays out which tickets stay in which release and which ones get postponed to post-MVP — based on whether there's a manual workaround or not.

Last updated: 2026-09-28

---

## Beta 2 — 19.10.2026

| Tickets | Topic | What it does | Why B2 |
|---|---|---|---|
| #251 | Validation & Normalization Pipeline | DB-driven rules engine that validates and normalizes extracted data during extraction and CSV export | Foundation — every rule in B3 and Final runs through this |
| #250 | DB Schema for all 27 SCOPE fields | Extends the database so templates can map all 27 CSV columns instead of ~10 | Without it, CSV export is incomplete |
| #229 | Tariff Number Padding (6→8 digits) | Auto-pads short tariff codes to the required 8-digit format | Low effort, first rule that proves the pipeline works |
| #231 | Article Number Suppression | Clears Column 12 (external article number) — not used in SCOPE | One line of logic, prevents garbage data in export |
| #244 | Exchange Rate Handling | Converts foreign currencies (EUR, USD, etc.) to CHF automatically | Multi-currency invoices are common, manual conversion is tedious |
| #102 | Deletion Warning Dialog | "Are you sure?" prompt before deleting a template | Prevents accidental deletions, low effort |
| #170 | Save Template Navigation & Preview | After saving a template, shows the parsed output so users can verify it works | Can slip if tight — nice to have |
| #252 | Validation Warnings in Template Creation | Shows mapping progress ("12/27 fields mapped"), allows saving incomplete templates as DRAFT | Helps users see what's missing |
| #267 | Template Status Tracking | Displays template status (Draft / Ready / Faulty) in the template list | Users need to know which templates are production-ready |
| #228 | Validation Warning Display | Collapsible warning panel on the review page showing pipeline-level issues | Pulled from B3 — no point building validation if nobody sees the output |

If we run out of time, #170 can slip. Nice to have.

---

## Beta 3 — 09.11.2026

Compliance rules where there's no manual workaround.

| Tickets | Topic | What it does | Why B3 |
|---|---|---|---|
| #234 | Preference Marker Parsing | Reads supplier invoices and determines if goods have preferential customs status (code 100 or 300) | Drives duty rates and required documents — biggest manual time sink today |
| #235 | Preference Marker Override UI | Dropdown to select/override preference code per line item, with bulk override option | Users need to correct parsing errors — text field won't work. **Add to GitLab milestone.** |
| #236 | Document Code Mapping | Automatically assigns the correct document codes based on origin country (CH/EU/PEM matrix) | Wrong code = rejected customs declaration |
| #238 | Procedure Code & Y044 | When customs procedure 4200 is selected, auto-adds the legally required Y044 document code | Legal compliance — simple logic but mandatory |
| #239 | Procedure Code Selector UI | Dropdown on the upload page to choose the customs procedure type (e.g. 4000, 4200) | Currently no way to select this in the app |

Scope might shift after CLAG user testing (#266).

---

## Final — 30.11.2026

| Tickets | Topic | What it does | Why Final |
|---|---|---|---|
| #240 | Freight Cost Allocation | Splits total freight costs across line items proportionally by weight | Every multi-item invoice needs this, doing it by hand is slow and error-prone |
| #241 | Freight Cost Input UI | Input fields for total freight + weight, shows how costs are distributed | Only makes sense together with #240 |

Plus documentation and handover.

---

## What we cut

| Tickets | Topic | What it would do | Why it can wait |
|---|---|---|---|
| #232, #233 | German Descriptions | Auto-detect non-German article descriptions and prompt for translation | Users already know which descriptions need German — they type corrections in the review page |
| #242, #243 | Global Discounts | Apply invoice-level discounts to line items with correct order of operations | Most complex feature on the list. Users can calculate discounted prices before uploading. |
| #85 | Export Connectors | Additional export formats beyond CSV (e.g. direct system integration) | CSV export covers current needs |
| #101 | Template Versioning | Track changes to templates and allow reverting to earlier versions | Templates rarely change once they work |
| #147 | Table Parsing Config | Let users pick between different table extraction methods in the UI | Current parser handles most invoice layouts |

Already moved off milestones on GitLab.

Short version: everything we cut has a workaround people already use. Everything we kept doesn't.

---

## To do

- [ ] Add #235 to B3 milestone on GitLab
- [ ] Revisit B3 scope after CLAG user testing

## Changes

| When | What | Why |
|---|---|---|
| 22.09 | First version | Scope reduction after team change |
| 26.09 | Synced with GitLab | Deferrals already done, #228 moved to B2, #235 missing from B3 |
| TBD | B3 update | After user testing with CLAG |
