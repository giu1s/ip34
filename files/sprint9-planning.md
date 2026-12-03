Overall Objective
Implement the first customs rules (preference code, procedure code, currency, discount and freight calculation) and ship Beta 3.

Date: 20.10.2026 - 09.11.2026

🎯 Sprint Goal & Alignment
Release Goal (Beta 3): Handle edge cases and manual changes of data - customs rules per line item, manual correction in the review, session-level values before download.

Sprint Goal: Customs Rules (Preference, Procedure Code, Currency, Discount & Freight) and Beta 3 Release

Preference code (US-3.4): Determined per line item from a marker in the invoice. You define the marker in the template. Unclear markers are flagged and can be set manually.

Procedure code (US-3.6): You select it once per invoice before the download (4000, 4200). It is written to every line item.

Freight (US-3.7): Total freight and additional costs are distributed by item weight. There is no fallback to the goods value: if the template has no weight, the user enters the weight per line item in the review; without a weight the freight is not allocated and a warning is shown.

Discount (US-3.8): Percentage or amount, distributed by goods value and always applied before the freight.

Currency (US-3.9): Set the "Währung" label in the template. The currency is extracted once, you confirm it before the download, and it is written to every line item.

## Main User Stories from Backlog

Source: GitLab iteration 20.10. – 09.11.2026 (Sprint 9), including the pdlc-api issues. Story points are the weights set in GitLab. Only open tickets, status as of 20.10.2026.

| Title | User Story | Feature | Release | Ticket | SP |
|---|---|---|---|---|---|
| Preference Code Detection per Line Item (API) | As an API consumer, I want the parsing engine to determine the preference code of each line item from a marker character in the invoice, as configured in the template, So that the exported data can be imported directly into Scope with preference code 100 or 300. | Customs Rules | Beta 3 | #234 | 2 |
| Preference Marker Assignment & Code Review (UI) | As a declarant, I want to define in the template where the preference marker appears and which marker indicates preference, and to review the resulting preference codes per line item, So that unrecognized markers can be resolved manually. | Customs Rules | Beta 3 | #274 | 1 |
| Discount & Freight Cost Calculation (API) | As an API consumer, I want the service to apply the global discount first and then distribute freight and additional costs (by weight), So that item-level declaration values reflect price reductions and transport costs. | Declaration Values | Beta 3 | #240 | 2 |
| Scopes `input`, `calc_input` and `computed` with their Targets (API) | As an API consumer, I want every value that the user enters or the system calculates to exist as a target with its own scope, next to the targets that are mapped in the template, So that all tickets that need such a value can read from and write to the same target model, and the export has a column for each of them. | Declaration Values | Beta 3 | #282 | 2 |
| Form for Input Targets and Calculated Values (UI) | As a declarant, I want to enter the values that only I know (procedure code, discount, freight) in a form, and to see the values the system calculates from them next to the extracted data, So that I can check the complete declaration, including the calculated columns, before I download the CSV. | Declaration Values | Beta 3 | #283 | 2 |
| Delete a Line Item in the Validation Step (UI) | As a user, I want to delete a parsed (extracted) line item in the validation step, So that rows that do not belong in the declaration are not exported and I do not have to clean the CSV by hand. | Usability | Beta 3 | #281 | 1 |
| UI Refactoring: Layout, Field Sizes & Space Handling | As a declarant, I want a consistent and well-sized layout with scrolling and collapsible areas, So that I can find and review fields quickly even for invoices with many targets. | Usability (Coach Feedback #268) | Beta 3 | #277 | 2 |
| Confidence Value for Extracted Fields (API) | As a declarant, I want the parser to return a confidence value (in %) for every extracted field, So that I can check the uncertain ones first. | Usability | Beta 3 | #273 | 3 |
| Confidence Display for Extracted Fields (UI) | As a declarant, I want to see the confidence (in %) of every extracted field in the review, So that I can check the uncertain values first before downloading. | Usability | Final Release | #276 | 1 |
| Seed Target Validation Rules (API) | As a user, I want my extracted values validated, So that I know the quality of my extraction. | Validation Engine | Beta 3 | pdlc-api#61 | 3 |
| Extract Information Below the Table (API) | As a user, I want to define fields after the line item table, So that I can extract those values. | Template Parsing | Beta 3 | pdlc-api#45 | 3 |
| Run the UI E2E Tests when the Backend Changes (API/UI) | As a developer working on the backend, I want every pdlc-api pipeline to start the pdlc-ui E2E tests against the backend version it just built, So that a backend change that breaks the UI is noticed in the backend MR right away and not only with the next UI commit. | Testing / CI | Beta 3 | #280 | 1 |
| Webpage | Still the empty template, user story to be written. | Documentation | Beta 3 | #272 | 5 |

Total: 28 SP

👥 Sprint Assignments
Assignments as set in GitLab.

| Person | Role | Tickets | SP |
|---|---|---|---|
| Samuel Will | API lead | #234 (2) + #273 (3) + #274 (1) | 6 |
| Raphael Amhof | API | pdlc-api#45 (3) + pdlc-api#61 (3) | 6 |
| Marcel Ruch | UI | #240 (2) + #282 (2) + #283 (2) | 6 |
| Jérôme Viel | UI | #277 (2) + #276 (1) + #281 (1) + #280 (1) | 5 |
| Giulia Ferraina | SM/Orga | #272 (5) | 5 |

Total: 28 SP

🚨 Risks & Dependencies
Dependencies

| Dependency | Impacts |
|---|---|
| #234 Preference Code Detection (API) | #274 (UI) needs the structure of the parsed marker and the normalized code |
| #282 Scopes `input`, `calc_input`, `computed` (API) | #283 (UI) builds the form and the calculated columns from the targets of these scopes |
| #240 Calculation endpoint | #283 only displays the response of POST /v1/api/customs/calculate and has no own logic; #281 triggers the calculation again after a row is deleted |
| #273 Confidence Value (API) | #276 (UI) needs the confidence value from the API |

Risks

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Several tickets are assigned across the API/UI split (API #240 and #282 to a UI developer, UI #274 to an API developer) | Medium - knowledge gaps, slower delivery | Medium | Check at the planning meeting whether this is intentional and pair where needed. |
| pdlc-api#45 is labeled Risk::3-High (in mitigation, now backlog::ready, milestone Beta 3): no method for the position below a variable-height table is defined yet | High - 3 SP may grow, the approach is open | Medium | Raphi starts in week 1 with a spike on the relative anchor approach; if it does not work, split or move it. |
| Webpage #272 is still an empty template with 5 SP (backlog::draft) | Medium - scope unclear | High | Refine it in week 1 before it counts as committed. |
| #282, #283, #281 and #280 were added late; #283 depends on #282 and #240 | Medium - the UI work cannot finish before the API part is available | Medium | Do #282 first (Marcel, week 1) and mock the targets in the UI until it is merged. |
| Reduced team capacity (one member dropped out) | High - not everything fits into the sprint | Medium | Only the tickets of the iteration are committed |

Action Items from Retro
Sprint 8 Retrospective – date to be added

→ Retrospective Actions Tracker

Definition of Done
DoD - Definition of Done
