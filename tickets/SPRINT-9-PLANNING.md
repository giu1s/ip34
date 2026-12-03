# Sprint 9 Planning

Draft planning baseline — 19. Oct. 2026

## Overall Objective

Implement the first customs rules (preference code, procedure code, currency, discount and freight calculation) and ship Beta 3.

**Date:** 20.10.2026 - 09.11.2026

---

## 🎯 Sprint Goal & Alignment

**Release Goal (Beta 3):** Handle edge cases and manual changes of data — customs rules per line item, manual correction in the review, session-level values before download.

**Sprint Goal:** Customs Rules (Preference, Procedure Code, Currency, Discount & Freight) and Beta 3 Release

---

## Main User Stories from Backlog

Source: GitLab iteration 20.10. – 09.11.2026 (Sprint 9), including the pdlc-api issues. Story points are the weights set in GitLab.

| Title | User Story | Feature | Release | Ticket | SP |
|---|---|---|---|---|---|
| Preference Code Detection per Line Item (API) | As an API consumer, I want the parsing engine to determine the preference code of each line item from a marker character in the invoice, as configured in the template, So that the exported data can be imported directly into Scope with preference code 100 or 300. | Customs Rules | Beta 3 | [#234](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/234) | 2 |
| Preference Marker Assignment & Code Review (UI) | As a declarant, I want to define in the template where the preference marker appears and which marker indicates preference, and to review the resulting preference codes per line item, So that unrecognized markers can be resolved manually. | Customs Rules | Beta 3 | [#274](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/274) | 1 |
| Currency Extraction via Template Label (API) | As an API consumer, I want the template to allow setting a "Währung" label and the extraction to return the currency as a single value, So that the user can confirm it before download. | Customs Rules | Beta 3 | [#244](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/244) | 1 |
| Procedure Code & Currency Columns in CSV (API) | As an API consumer, I want the CSV download to add the procedure code (4000, 4200, 4010) and the confirmed currency as new columns on every line item, and to enforce Y044 when 4200 is selected, So that each position carries the correct procedure and currency in Scope. | Customs Rules | Beta 3 | [#238](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/238) | 3 |
| Procedure Code Selection & Currency Confirmation (UI) | As a declarant, I want to select the procedure code and confirm or correct the invoice currency before downloading the CSV, So that every line item is exported with the correct procedure code and currency. | Customs Rules | Beta 3 | [#239](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/239) | 3 |
| Discount & Freight Cost Calculation (API) | As an API consumer, I want the service to apply the global discount first and then distribute freight and additional costs (by weight), So that item-level declaration values reflect price reductions and transport costs. | Declaration Values | Beta 3 | [#240](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/240) | 3 |
| Discount & Freight Input with Calculation Breakdown (UI) | As a declarant, I want to enter discount, freight and additional costs before download and see how they are applied to each line item, So that I can verify the calculation before export. | Declaration Values | Beta 3 | [#241](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/241) | 2 |
| UI Refactoring: Layout, Field Sizes & Space Handling | As a declarant, I want a consistent and well-sized layout with scrolling and collapsible areas, So that I can find and review fields quickly even for invoices with many targets. | Usability (Coach Feedback #268) | Beta 3 | [#277](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/277) | 2 |
| Confidence Value for Extracted Fields (API) | As a declarant, I want the parser to return a confidence value (in %) for every extracted field, So that I can check the uncertain ones first. | Usability | Beta 3 (iteration) | [#273](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/273) | 3 |
| Seed Target Validation Rules (API) | As a user, I want my extracted values validated, So that I know the quality of my extraction. | Validation Engine | Beta 3 | [pdlc-api#61](https://gitlab.fhnw.ch/ip34-fs26/customssupport/pdlc-api/-/work_items/61) | 3 |
| Extract Information Below the Table (API) | As a user, I want to define fields after the line item table, So that I can extract those values. | Template Parsing | Beta 2 | [pdlc-api#45](https://gitlab.fhnw.ch/ip34-fs26/customssupport/pdlc-api/-/work_items/45) | 3 |
| Webpage | Still the empty template, user story to be written. | Documentation | Beta 3 | [#272](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/272) | 5 |

---

## 👥 Sprint Assignments

Assignments as set in GitLab.

| Person | Role | Tickets | SP |
|---|---|---|---|
| **Samuel Will** | API lead | #234 (2) + #273 (3) + pdlc-api#61 (3) | 8 |
| **Raphael Amhof** | API | #274 (1) + pdlc-api#45 (3) | 4 |
| **Marcel Ruch** | UI | #240 (3) + #241 (2) + #277 (2) | 7 |
| **Jérôme Viel** | UI | #244 (1) + #238 (3) + #239 (3) | 7 |
| **Giulia Ferraina** | SM/Orga | #272 (5) | 5 |

**Total: 31 SP** (25 SP in customs-support, 6 SP in pdlc-api). Real velocity from the GitLab iterations: Sprint 7 closed 32 SP, Sprint 8 closed 22 of 30 planned SP. 31 SP is at the limit of a velocity of ~30 SP and leaves almost no buffer for bug fixes.

---

## 📅 Suggested Timeline

**Week 1 (20.10 – 26.10) — Foundation**
- Samuel: #234 Preference Code Detection (blocker for #274), then pdlc-api#61 Seed Validation Rules
- Raphi: pdlc-api#45 Extract Information Below the Table (High risk, start early)
- Jérôme: #244 Currency Extraction (blocker for #238 and #239)
- Marcel: #240 Discount & Freight Calculation, API contract of `POST /v1/api/customs/calculate` early for #241
- Giulia: refine #272 Webpage (write user story and criteria)

**Week 2 (27.10 – 02.11) — Rules + UI**
- Samuel: #273 Confidence Value, finish pdlc-api#61
- Raphi: #274 Preference Marker UI (unblocked by #234), finish pdlc-api#45
- Jérôme: #238 Procedure Code & Currency in CSV, start #239
- Marcel: #241 Discount & Freight UI (unblocked by #240), start #277
- Giulia: #272 Webpage

**Week 3 (03.11 – 09.11) — Polish + Release**
- Jérôme: #239 Procedure Code Selection & Currency Confirmation (UI)
- Marcel: #277 UI Refactoring
- All: integration testing, bug fixes, Beta 3 release prep
- Giulia: #272 Webpage shared for review

---

## 🚨 Risks & Dependencies

### Dependencies

| Dependency | Impacts |
|---|---|
| #234 Preference Code Detection (API) | #274 (UI) needs the structure of the parsed marker and the normalized code |
| #244 Currency Extraction | #239 pre-selects the extracted currency, #238 writes the confirmed currency |
| #240 Calculation endpoint | #241 only displays the response of `POST /v1/api/customs/calculate` and has no own logic |
| #273 Confidence Value | #276 (planned in the next iteration) needs the confidence value from the API |

### Risks

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Many tickets are assigned across the API/UI split (e.g. API #238, #244 to a UI developer, API #240 to a UI developer, UI #274 to an API developer) | Medium — knowledge gaps, slower delivery | Medium | Check at the planning meeting whether this is intentional and pair where needed. |
| pdlc-api#45 is labeled Risk::3-High (in mitigation, still `backlog::draft`, milestone Beta 2): no method for the position below a variable-height table is defined yet | High — 3 SP may grow, the approach is open | Medium | Raphi starts in week 1 with a spike on the relative anchor approach; if it does not work, split or move it. |
| Webpage #272 is still an empty template with 5 SP | Medium — scope unclear | High | Refine it in week 1 before it counts as committed. |
| Reduced team capacity (one member dropped out) | High — not everything fits into the sprint | Medium | Only the tickets of the iteration are committed. |

---

## Open Points before the Planning Meeting

1. **Epic vs. milestone:** #240/#241 are in milestone Beta 3 (due 09.11.), but their epic "US-3: Declaration Value Calculations" (&34) runs 10.11. – 30.11. Confirm they belong to Beta 3.
2. **#273:** is in the Sprint 9 iteration but has no milestone. Confirm it belongs to Beta 3.
3. **pdlc-api#45:** is `backlog::draft` and in milestone Beta 2, but in the Sprint 9 iteration. Confirm it is ready and whether it belongs to Beta 3.
4. **Sprint 8 retro and review:** date and outcome to be added.

---

## Action Items from Retro

Sprint 8 Retrospective – date to be added

→ Retrospective Actions Tracker

---

## Definition of Done

https://fhnw-projecttrack.atlassian.net/wiki/x/GAA6V
