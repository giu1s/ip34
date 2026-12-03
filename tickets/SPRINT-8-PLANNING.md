# Sprint 8 Planning

Original planning baseline — 29. Sept. 2026

## Overall Objective

Build the validation & normalization pipeline, extend field coverage to all 27 SCOPE columns, and implement first customs rules.

**Date:** 29.09.2026 - 19.10.2026

---

## 🎯 Sprint Goal & Alignment

**Release Goal (Beta 2):** Enhance administrative controls and role permissions (superUser), and establish the customs data validation foundation.

**Sprint Goal:** Validation & Normalization Pipeline, Full Field Coverage, and First Customs Rules

---

## Main User Stories from Roadmap

| Title | User Story | Feature | Release | Ticket |
|---|---|---|---|---|
| Validation & Normalization Pipeline | As a declarant, I want extracted data to be automatically validated and normalized during both extraction and CSV export, So that customs-compliant values and warnings are available immediately without blocking the workflow. | Validation Engine | Beta 2 | [#251](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/251) |
| Extend DB Schema to All 27 SCOPE Fields | As a declarant, I want templates to cover all 27 SCOPE CSV fields, So that I can generate complete customs declarations without missing columns. | Full Field Coverage | Beta 2 | [#250](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/250) |
| Tariff Number Padding (6→8 digits) | As a declarant, I want 6-digit tariff numbers to be automatically padded to 8 digits, So that truncated entries are corrected before export. | Normalization Rule | Beta 2 | [#229](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/229) |
| Article Number Suppression | As a declarant, I want Column 12 to always be empty, So that unused fields don't contaminate the export. | Normalization Rule | Beta 2 | [#231](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/231) |
| Exchange Rate Handling | As a declarant, I want currency conversions to be handled systemically, So that multi-currency invoices are consistently translated to CHF. | Normalization Rule | Beta 2 | [#244](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/244) |
| Deletion Warning Confirmation Dialog | As a superuser, I want a confirmation warning before template deletion, So that I don't accidentally remove templates still in use. | Template Management | Beta 2 | [#102](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/102) |
| Save Template Navigation & Output Preview | As a declarant, I want to see parsed output after saving and jump to the productive workflow, So that I can verify and use the template immediately. | Template Workflow | Beta 2 | [#170](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/170) |
| Validation Warnings During Template Creation | As a declarant, I want to see mapping progress while creating a template, So that I can save partial progress and know what's left. | Template Workflow | Beta 2 | [#252](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/252) |
| Template Status Tracking & Lifecycle | As a declarant, I want to see template status (Draft/Ready/Faulty) and have it update automatically, So that I know which templates are production-ready. | Template Management | Beta 2 | [#267](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/267) |
| Non-Blocking Validation Warning Display | As a declarant, I want to see validation warnings in a collapsible panel without blocking CSV export, So that I'm informed of issues but can still proceed. | Validation UI | Beta 2 (pull-in from B3) | [#228](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/228) |
| Renovate for dependency updates | As a developer, I want automated dependency updates and Docker image pinning, So that the project stays secure and reproducible. | Infrastructure | Beta 2 | [#265](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/265) |
| Organize User Testing with CLAG | As a team, we want to conduct a user testing session with CLAG, So that we validate B2 features before moving to compliance rules. | Testing | Beta 2 | [#266](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/266) |
| Coach Feedback: Frontend & Agile | As a team, we want feedback from coach Silvan Zurbrügg on frontend, UI/UX and agile practices, So that we improve our approach for the remaining sprints. | Coaching | Beta 2 | [#268](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/268) |
| Coach Feedback: Backend & Requirements | As a team, we want feedback from coach Nitish Patkar on backend architecture and requirements engineering, So that we validate our technical decisions. | Coaching | Beta 2 | [#269](https://gitlab.fhnw.ch/ip34-fs26/customssupport/customs-support/-/issues/269) |

---

## 👥 Sprint Assignments

| Person | Role | Tickets | SP |
|---|---|---|---|
| **Samuel Will** | API lead | #251 (shared, 5) → #244 (3) + #269 (shared, 2) | ~8 |
| **Raphael Amhof** | API | #251 (shared, 5) + #250 (1) → #229 (1) + #231 (1) + #269 (shared, 2) | ~7 |
| **Marcel Ruch** | UI | #252 (2) + #267 (3) + #265 (3) + #268 (shared, 2) | ~9 |
| **Jérôme Viel** | UI | #102 (1) + #170 (2) + #228 (2) + #268 (shared, 2) | ~6 |
| **Giulia Ferraina** | SM/Orga | #266 (5) | 5 |

**Total: ~35 SP** (velocity ~50 SP — leaves buffer for unknowns and bug fixes)

---

## 📅 Suggested Timeline

**Week 1 (29.09 – 05.10) — Foundation**
- Samuel + Raphi: #251 Validation & Normalization Pipeline (blocker for all rules)
- Raphi: #250 DB Schema extension (independent, unblocks #252)
- Marcel: #267 Template Status Tracking
- Jérôme: #102 Deletion Warning Dialog + start #170

**Week 2 (06.10 – 12.10) — Rules + Template UI**
- Samuel: #244 Exchange Rate Handling (unblocked by #251)
- Raphi: #229 Tariff Padding + #231 Article Suppression (unblocked by #251)
- Marcel: #252 Template Creation Validation (unblocked by #250) + #265 Renovate
- Jérôme: #170 Save Template Navigation + #228 Validation Warning Panel

**Week 3 (13.10 – 19.10) — Polish + Coaching + Testing Prep**
- Samuel + Raphi: #269 Coach session with Nitish Patkar
- Marcel + Jérôme: #268 Coach session with Silvan Zurbrügg
- Giulia: #266 User Testing preparation and scheduling
- All: Integration testing, bug fixes, B2 release prep

---

## 🚨 Risks & Dependencies

### Dependencies

| Dependency | Impacts |
|---|---|
| #251 Validation Pipeline must be done first | #229, #231, #244 are rules that run through this pipeline — blocked until it's complete |
| #250 DB Schema extension | #252 (template creation validation) needs the 27-field list to show mapping progress |
| #228 Validation Warning UI | Depends on #251 being done — needs the warning data structure from the pipeline |

### Risks

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| #251 Pipeline takes longer than estimated (5 SP) | High — blocks 3 rule tickets in week 2 | Medium | Split across Samuel + Raphi to reduce risk. If delayed, UI team continues independently with #102, #170, #267. |
| Exchange rate integration with Scope unclear | Medium — #244 may need external coordination | Medium | Clarify Scope API/rate source in week 1, even if implementation is week 2. |
| Coach availability conflicts | Low — sessions may need to shift | Medium | Reach out to coaches in week 1 to book slots early. |
| User testing scheduling with CLAG | Medium — may slip past sprint | Medium | Start coordination immediately, aim for week 3 or first week of Sprint 9. |

---

## Action Items from Retro

Sprint 7 Retrospective – 28 September 2026

→ Retrospective Actions Tracker

---

## Definition of Done

https://fhnw-projecttrack.atlassian.net/wiki/x/GAA6V
