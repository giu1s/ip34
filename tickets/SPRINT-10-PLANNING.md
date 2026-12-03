# Sprint 10 Planning

Planning baseline: 9. Nov. 2026. The scope and assignments below record the plan, not the completion state. Current implementation and dependencies are summarised in Agile Delivery Overview and GitLab. Customer decisions: meeting notes; improvement actions: Sprint 9 Retrospective.

## Overall Objective

Align the product with the agreed standard attributes, block the export for missing mandatory fields, finish the input form, and prepare documentation, cleanup, feedback and handover to CLAG.

**Date:** 10.11.2026 - 07.12.2026

---

## 🎯 Sprint Goal & Alignment

**Release Goal (Final Release):** A product that CLAG has confirmed and can operate: agreed fields, export block, documentation and handover.

**Sprint Goal:** Standard Attributes, Export Block, Cleanup and Handover Preparation

- **Fields (US-2.4):** Targets, mandatory flags and CSV columns follow the "Fields and Naming" table. EU member states are exported as `EU`.
- **Export block (US-1.5):** The download is blocked only for missing mandatory fields (tariff number with 8 digits, country of origin, net weight, goods value, procedure code; calculated values only if they cannot be calculated). Discount and freight count as 0 if empty. Other missing fields only warn.
- **Preference (US-3.4):** The declarant decides per line item with a tick box in the preview (ticked = 300, not ticked = 100). Replaces the marker parsing.
- **Quality and handover:** Review and cleanup, documentation, final feedback session with CLAG, handover and evaluation preparation.

---

## Main User Stories from Backlog

Source: GitLab iteration 10.11. – 07.12.2026 (Sprint 10), including the pdlc-api and pdlc-ui issues. Story points are the weights set in GitLab. Status as of 9.11.2026.

| Title | User Story | Feature | Release | Ticket | SP |
|---|---|---|---|---|---|
| Standard Attributes per Field Table (API) | As an API consumer, I want the targets, mandatory flags and CSV columns to match the field table, So that mapping, validation and export use exactly the agreed attributes. (US-2.4) | Declaration Values | Final Release | pdlc-api#68 | 2 |
| Export Block for Missing Mandatory Fields (API) | As an API consumer, I want the CSV download to be rejected when a mandatory field has no value, So that incomplete data is never exported. (US-1.5) | Validation Engine | Final Release | pdlc-api#66 | 2 |
| Export Block & Missing Field Display (UI) | As a declarant, I want the download blocked and every missing mandatory field listed, while optional fields only warn, So that I can fix gaps before exporting. (US-1.5) | Validation Engine | Final Release | pdlc-ui#98 | 1 |
| Preference Tick Box in Overview/Preview (UI) | As a declarant, I want to mark per line item with a tick box whether preference applies, So that the CSV contains 300 or 100 as decided by me. (US-3.4) | Customs Rules | Final Release | pdlc-ui#104 | 1 |
| Bug: Table Extractor Extracts Below the Table | As a declarant, I want only the real line items extracted, So that no rows below the table end up in the declaration. | Template Parsing | Final Release | #285 | 1 |
| Bug: Wrong PDF Zooming in Template Manager | As a declarant, I want the PDF to zoom correctly, So that I can map fields precisely. | Usability | — | pdlc-ui#101 | 1 |
| Review and Cleanup (API) | As a project team, I want to review and clean up the backend, So that CLAG receives a maintainable codebase. | Handover | Final Release | pdlc-api#69 | 3 |
| Review and Cleanup (UI) | As a project team, I want to review and clean up the frontend, So that CLAG receives a maintainable codebase. | Handover | Final Release | pdlc-ui#105 | 2 |
| Product and Admin Documentation | As a declarant and administrator at CLAG, I want complete documentation, So that I can use and operate the application without the project team. | Documentation | Final Release | #286 | 3 |
| Final Feedback Session with CLAG | As a project team, I want to collect final feedback from CLAG and address it on the fly, So that the handover starts with an application CLAG has confirmed. | Handover | Final Release | #288 | 3 |
| Handover and CLAG Access | As a project team, I want to organize the handover and give CLAG access, So that CLAG or its software partner can take over without delay. | Handover | Final Release | #287 | 2 |
| Prepare the Final Evaluation | As a project team, I want to prepare pitch, demo, reflection and Q&A, So that we can present the achieved value and answer questions. | Evaluation | Final Release | #289 | 3 |

**Total: 24 SP** (no carry-over: US-3.6, 3.7 and 3.8 with #240, #282 and #283 are closed in Sprint 9)

---

## 👥 Sprint Assignments

| Person | Role | Tickets | SP |
|---|---|---|---|
| **Samuel Will** | API lead | #285 (1) + part of #69 + part of #287 | 1 + shares |
| **Raphael Amhof** | API | pdlc-api#68 (2) + part of #69 + part of #286 | 2 + shares |
| **Marcel Ruch** | UI | pdlc-api#66 (2) + pdlc-ui#98 (1) + part of #286 + part of #287 | 3 + shares |
| **Jérôme Viel** | UI | pdlc-ui#104 (1) + pdlc-ui#101 (1) + pdlc-ui#105 (2) | 4 |
| **Giulia Ferraina** | SM/Orga | #288 (3) + #289 (3) | 6 |

Shared tickets: #69 (3 SP, Samuel and Raphael), #286 (3 SP, Marcel and Raphael), #287 (2 SP, Marcel and Samuel).

---

## 🚨 Risks & Dependencies

### Dependencies

| Dependency | Impacts |
|---|---|
| Standard attributes and mandatory flags (pdlc-api#68) | #66 (API) and #98 (UI) read the mandatory flag from the targets |
| Export block (API #66) | #98 (UI) shows the same rules |
| Final scope | #286 documentation and #69/#105 cleanup depend on the open customer answers |
| #286 documentation and #288 feedback session | #287 hands over the documentation and open items |

### Risks

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Open customer decisions: currency mandatory or warning, discount as amount only, net weight mandatory even if missing on the invoice | Medium - rework of #66, #98, #68 | Medium | Clarify with CLAG in week 1. |
| Tick box (pdlc-ui#104) has no API ticket: it assumes the CSV download accepts the preference value (300/100) sent by the UI as is | Medium - API change may be needed | Medium | Check in week 1; add an API ticket if the download does not accept it. |
| The marker MRs (API !60, UI !84) are still open and implement the old marker parsing | Medium - wasted effort, conflicting behaviour | High | Close or rework them as part of the tick box decision. |
| Marcel carries #66, #98 and shares of #286 and #287 | Medium - delays | Medium | Move shares of #286 and #287 to others if #66 or #98 slip. |
| Handover may be delayed by the software partner of CLAG (risk #271) | High | Medium | Agree on contacts and date in week 1. |

---

## Action Items from Retro

Sprint 9 Retrospective

→ Retrospective Actions Tracker

## Definition of Done

DoD - Definition of Done
