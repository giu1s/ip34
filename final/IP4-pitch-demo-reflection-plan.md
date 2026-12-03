# IP4 Evaluation – Pitch, Demo, Reflection (draft)

Draft built from ROADMAP.md, SCOPE-EVALUATION.md, Sprint 9/10 docs and ticket #289. Items marked **[TODO]** need real data from the team. Nothing marked TODO has been invented.

Timing: Pitch 4 min · Demo 4 min · Reflection 12 min · Q&A 10 min (per #289)

---

## 1. Pitch (4 min, 4 slides, paraphrase, don't read)

| Min | Slide | Content |
|---|---|---|
| 0:00–0:45 | **1. Background & vision** (the one required slide) | CLAG declarants key invoice data into SCOPE by hand. Vision: upload a supplier PDF, review the extracted data, download a SCOPE-ready CSV. Customs Support = PDF → template-based extraction → validation/customs rules → CSV. |
| 0:45–2:00 | **2. Value for CLAG** | Manual re-typing and error-prone calculations replaced by: reusable templates per supplier, automatic tariff padding (6→8), exchange rate to CHF, discount-then-freight allocation by weight, preference tick box (100/300), procedure code (4000/4200), export block for missing mandatory fields. Everything cut has a manual workaround; everything kept does not (SCOPE-EVALUATION). |
| 2:00–3:00 | **3. How we used agile** | Releases Alpha 1 → Alpha 2 → Beta 1 → Beta 2 → Beta 3 → Final, each with a goal and metrics. 2–4 week sprints with a review and demo to CLAG (Patrick Cali, Fabian Rabe) every sprint. Backlog re-scoped after a team member dropped out (value vs. workaround). Customer decisions changed scope on purpose: preference marker parsing → tick box; automatic document codes → out (19.10.2026). Sprint 9: 13/13 tickets, 28/28 SP. |
| 3:00–4:00 | **4. Satisfaction results** | **[TODO]** Customer (CLAG) survey from #289 and the final feedback session (#288). CLAG did not fill in the user-testing form, so use direct feedback from sprint reviews and the final session instead of form results. Show 2–3 points plus one quote. Include how feedback changed the product. |

Open question for the satisfaction slide: was the CLAG survey run yet? If not, run it before the dry run.

---

## 2. Demo (4 min, must tie back to the value slide)

Use one real CLAG invoice that has discount, freight, a preference item and a foreign currency. Story: "one invoice, from PDF to SCOPE".

| Min | Step | Value it proves |
|---|---|---|
| 0:00–0:30 | Template list (status Draft/Ready), pick supplier template | Reuse: map once, parse every invoice |
| 0:30–1:15 | Upload PDF → extraction with confidence % per field | Less typing, trust signal |
| 1:15–2:15 | Review: fix a value inline, preference tick box (300/100), pick procedure code 4200, enter discount + freight; show calculated columns (discount first, then freight by weight) | Correct customs logic without Excel |
| 2:15–3:00 | Remove a mandatory value → export blocked, missing field listed per line item → fix → download enabled | Never export unusable data |
| 3:00–3:30 | Download CSV (all SCOPE columns) → show it importing into SCOPE (screenshot is OK) | End-to-end value |
| 3:30–4:00 | **After handover** (see below) | |

**After handover (what might be built next)**, from the Post-MVP backlog:
- Export connectors / direct SCOPE integration (#85)
- Automatic template detection from PDF content (#87)
- Template versioning and revert (#101)
- Table parsing method selector in the UI (#147)
- Cut for capacity, with workarounds today: German description detection (#232/233), global discount handling (#242/243), automatic document codes (maintained in SCOPE)

**Fallback if the live demo fails [required by #289]:** screen recording of the full flow plus the CSV on the slide. Record it after the final feedback session. Check the CLAG environment 30 min before.

Suggested split: one narrator, one driver, to avoid hand-over pauses within 4 minutes.

---

## 3. Reflection (12 min)

Suggested split: ~3 min per block, 4 speakers. Fill in personal examples.

1. **What we are proud of** (3 min)
   - Shipped 6 releases on schedule; Sprint 9 had zero carry-over (13/13 tickets).
   - A product CLAG confirmed and can operate (**[TODO]** quote or sign-off result).
   - CI/CD with E2E UI tests triggered by backend changes; template/validation engine that later rules plugged into.

2. **Challenges we mastered, and how** (4 min)
   - **Team member dropped out mid-project** → scope evaluation by "is there a manual workaround?", transparent cut list, communicated to CLAG.
   - **Changing customer decisions** (preference parsing → tick box, document codes dropped) → short feedback loops via sprint reviews; accepted rework of open MRs instead of defending the old design.
   - **Complex rules** (discount before freight, SCOPE's 27 columns, mandatory vs. optional) → DB-driven validation pipeline in Beta 2 so later rules were small additions.
   - **[TODO]** one technical challenge each (PDF table extraction below the table, template save race conditions, flaky tests …).

3. **Most valuable learning gains** (3 min) – **[TODO]** one per person, from the retrospectives (Sprint 9 retro action items).

4. **Team take-away & proudest moment** (2 min) – one sentence the team agrees on. Candidate: *"Cutting scope early, together with the customer, beat promising everything."* **[TODO]** confirm with the team.

---

## 4. Likely Q&A topics (everyone must understand the code, per #289)

- Why template-based extraction instead of ML/LLM? Trade-offs, accuracy, determinism.
- Architecture: FastAPI + SQLite backend, React UI, validation pipeline, CI/CD, deployment on CLAG infrastructure.
- Order of operations: discount before freight; freight allocated by weight; exchange rate handling.
- Why a tick box instead of marker parsing? Why were document codes dropped?
- How is the export block enforced, also without the UI?
- Testing strategy and coverage; security warnings in the pipeline.
- Handover: docs, access, open items list, who maintains it.

---

## 5. Checklist before the event (from #289)

- [ ] Date/time, speaker and demo roles assigned
- [ ] Read the assessment criteria PDF (IP34 Pitch-Demo Assessment criteria_HS25_v2.2) and map each criterion to a slide or demo step
- [ ] CLAG survey run, results summarised
- [ ] Final feedback session (#288) done; CSV imported in SCOPE successfully
- [ ] Release tagged and deployed; web page, docs, backlog, retros, decision log reachable
- [ ] Demo fallback recording
- [ ] Full timed dry run with a coach
- [ ] Self-assessment submitted on time

---

## 6. What the criteria in `final/` say (added after reading them)

**Pitch & Demo rubric** (IP34-FS26 docx, 1–6 scale, 8 min total timebox)

| Aspect | Weight | A "6" means | What to do |
|---|---|---|---|
| Content | 30% | Scope and depth fulfilled and 100% relevant; compelling evidence of value | Every demo step must map to a value claim in the pitch; show numbers, not adjectives |
| Organization | 20% | Logical, clear, pitch and demo effectively linked | Open the demo by recalling the pitch's value; close with "after handover" |
| Delivery & Engagement | 20% | Strong eye contact, varied volume/pace, gestures | Don't read slides; rehearse so the driver and narrator don't pause |
| Visualisation | 10% | Creative, consistently supports the spoken message | One idea per slide; screenshots over bullets |
| Rhetorical quality | 20% | Accurate, audience-appropriate language; practised flow and length | Timed dry run; avoid internal jargon (US-1.5, #240) in front of the audience |

Note the IP4 wording: demo uses **user-centric storytelling** (one declarant, one invoice), which the demo flow above already follows.

**Overall grading sheet** (IP34_Criteria&Grading-Sheet_2.1, 14 weight points, pass needs 80% of the yellow-highlighted criteria; the sheet has a Q&A questions/answers column per area). The Q&A will probe these areas, so be ready with artefacts:

| Area | Weight | Evidence to have open |
|---|---|---|
| Agile product planning | 2 | ROADMAP.md, sprint goals tied to release goals |
| Sprint & release delivery | 2 | Sprint 9 review (13/13 tickets), Final release tag, deployment |
| Customer satisfaction / collaboration | 1 + 1 | Sprint review feedback, #266/#288 results, how feedback changed scope |
| Code and design | 2 | Cleanup MRs (pdlc-api#69, pdlc-ui#105), architecture, SOLID/DRY examples |
| Robustness | 1 | Test strategy; the rubric rewards meaningful tests over coverage %: 40–60% is "4", edge cases and failure paths push toward 5–6 (see `pdlc-ui/coverage`) |
| Automation | 1 | CI/CD pipeline, E2E tests on backend change, security scans |
| Work improvement / learning | 2 | Retrospectives with follow-up on action items (strongest link to the reflection block) |
| Pitch & demo / Web page | 1 + 1 | This plan; web page rubric below |

**Web page rubric** (`IP 34 Webpage Assessment Criteria`): purpose and target audience, content (inspires next steps with FHNW), organization, visuals, language, and implementation (images hosted on the FHNW server, alt attributes that make sense, correct sizes/formats, predefined headings, no custom styles, `picture` element for a 6). Check these before the deadline; it is a separate 1-weight item.

Could not read the PDFs' full detail on this machine (no poppler); the grading sheet was read from the .xlsx and the web page rubric through PDFKit, so descriptors for the 4/5 levels are truncated in places. Open the files for the exact wording.
