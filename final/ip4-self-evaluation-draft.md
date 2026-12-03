# IP4 Self-Evaluation – Draft (follows the grading sheet areas)

No self-evaluation form was in the project files, so this follows the 9 areas of `IP34_Criteria&Grading-Sheet_2.1`. Paste into the real form. **Proposed grades are my suggestion from the evidence I could see; the team must agree on them.** Items marked [CHECK] need a team member to confirm.

| Area (weight) | Proposed | Justification and evidence |
|---|---|---|
| Agile product planning (2) | 5 | Roadmap with six releases, each with goal, features and metrics (ROADMAP.md). Sprint goals derive from release goals (e.g. Sprint 10: standard attributes, export block, handover → Final Release). Scope re-planned transparently after a team member left (SCOPE-EVALUATION.md). Weakness: Beta 2 scope slipped (e.g. US-1.1-API closed as not needed). |
| Sprint and release delivery (2) | 5 | Alpha 1 to Beta 3 shipped; Sprint 9 closed 13/13 tickets, 28/28 SP. Sprint 10: 12 of 18 tickets, 14 of 29 SP closed at the review, [CHECK final numbers on 30.11]. Cut features (German descriptions, global discounts) are documented with workarounds. |
| Customer satisfaction (1) | [CHECK] | Needs the CLAG survey / final feedback session result. Evidence: CLAG attended every sprint review, accepted the export block. |
| Customer collaboration (1) | 5 | Sprint review with CLAG (Patrick Cali, Fabian Rabe) every sprint; feedback changed the product (preference tick box replaced marker parsing; automatic document codes dropped, 19.10). Weakness: one open customer decision list (currency, discount, net weight) lingered into Sprint 10. |
| Code and design (2) | 4–5 | Separate API (FastAPI) and UI repos, DB-driven validation pipeline, typed boundary validation in the UI, accessibility fixes, dedicated review and cleanup tickets in Sprint 10 ([CHECK] pdlc-api#69 and pdlc-ui#105 still open at the review). |
| Robustness (1) | 5 | API line coverage 87%, UI statement coverage 84% (from `coverage.xml` and `coverage-final.json`), unit and integration tests in the API, regression tests for found bugs, UI E2E tests triggered on backend change. Note the sheet values meaningful tests over coverage: cite the edge-case tests (dropped table, mandatory field block). |
| Automation (1) | 5 | GitLab CI in both repos, automatic deploy on main merge, Renovate with safe automerge, security warnings fixed in the pipeline (Beta 2), standardized local tool versions. [CHECK] whether security scans run on every MR. |
| Work improvement and learning (2) | [CHECK] | Retrospective after each sprint with an action tracker (Sprint 9 retro linked in the planning). Name 2–3 actions that were actually implemented, e.g. E2E tests on backend change, Renovate stabilization. Weak spot to admit if true: actions not always followed up. |
| Pitch and demo (1) | – | Graded by the separate sheet. |
| Web page (1) | – | Graded by the separate sheet. |

## Short self-reflection text (edit to your own voice)

**What went well.** We delivered a working end-to-end product (PDF to SCOPE CSV) in six releases and kept CLAG involved in every sprint. When we lost a team member we cut scope by one rule: keep what has no manual workaround. Customer feedback changed our design twice (tick box, document codes) and we accepted the rework.

**What was hard.** Reduced capacity, customer decisions that arrived late, and the number of customs rules (discount before freight, mandatory fields, 27 SCOPE columns).

**What we would do differently.** Clarify open customer questions in the first week of a sprint, and start documentation and handover earlier than the last sprint.

**Personal part (each member).** [TODO] role, 1–2 contributions, one learning gain.
