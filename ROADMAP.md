# Release Roadmap

## Alpha 1 Release

**13.04.2026 (End of Sprint 1)** — _Shipped_

### Goal

Establish base web architecture, local setup, and core PDF upload functionality.

### Features

- Drag UI for PDF Invoice Upload
- Base FastAPI Backend & SQLite Schema

### Metrics

- Application runs locally and passes unit tests
- 100% successful reception of uploaded sample PDF invoices

---

## Alpha 2 Release

**01.06.2026 (End of Sprint 3)** — _Shipped_

### Goal

Validate the end-to-end architecture and establish continuous deployment to extract basic data from sample PDF invoices.

### Features

- Automated Deployment via CI/CD Pipeline (dev and prod)
- Rule-based Invoice Data Extraction Engine for Static Fields
- Create and manage custom parsing templates

### Metrics

- Application deployed & accessible
- Usability session with CLAG completed with 0 blocking UI errors
- CI/CD pipeline triggers automated build & deploy on main merge

---

## Beta 1 Release

**31.08.2026 (Sprint 5 / Block)** — _Shipped_

### Goal

Transition deployment toward pre-production and enable users to inspect and refine extracted PDF data and export SCOPE-compliant CSV files.

### Features

- Review and Edit existing Parsing Template
- Advanced Parsing Error Feedback View and Edit Option
- Standardized SCOPE CSV Export
- Production Deployment on CLAG Infrastructure
- Rule-based Invoice Data Extraction Engine for Table Data

### Metrics

- Templates can be tested if they work, edited and reviewed
- Parsed data can be edited afterwards
- 100% of standard sample PDFs parsed to valid CSV

---

## Beta 2 Release

**19.10.2026 (End of Sprint 7)**

### Goal

Enhance administrative controls and role permissions (superUser), and establish the customs data validation foundation.

### Features

**Authentication & Admin**
- Authentication
- SuperUser Role
- Template Edit/Deletion Rights (#102, #103, #197)
- Template verification with sample PDFs (#108, #109)
- Save template button behaviour (#170)
- Immediate Template Assignment upon Attribute Selection (#220)

**Customs Data Validation & Normalization** (Epic &25)
- Non-blocking validation engine — warnings instead of hard blocks (US-1.1-API, #229¹)
- Tariff number auto-padding 6 → 8 digits (US-1.10-API, #229)
- External article number suppression (US-1.2-API, #231)
- Systemic exchange rate handling (US-1.9-API, #244)

**Infrastructure & Docs**
- Align deployment documentation (#203)
- Fix all security warnings in pipeline (#214)

¹ _US-1.1-API was closed as not needed separately; validation logic is covered by the CSV export pipeline._

### Metrics

- Role-based API authentication verified
- SuperUser can delete a Template
- Feedback from Users available
- CSV export produces valid 27-column SCOPE output with warnings
- 6-digit tariff numbers auto-padded to 8 digits

---

## Beta 3 Release

**09.11.2026 (End of Sprint 8)**

### Goal

Implement customs transformation logic — preference markers, document codes, procedure codes, and German description compliance.

### Features

**Customs Transformation & Compliance Logic** (Epic &26)
- Preference marker parsing & normalization from diverse supplier formats (US-1.4, #234/#235)
- Document code & origin mapping engine — CH/EU/PEM matrix (US-1.5, #236/#237)
- Customs procedure code & Y044 compliance for procedure 4200 (US-1.6, #238/#239)
- German article description standardization with translation warnings (US-1.3, #232/#233)
- Validation warning UI — non-blocking warning display (US-1.1-UI, #228)

**Documentation**
- Sales Webpage draft

### Metrics

- Preference markers from 3+ supplier formats normalized to 100/300
- Document codes auto-derived for CH/EU/PEM matrix
- Procedure 4200 auto-injects Y044
- Webpage draft shared on MS Teams

---

## Final Release

**30.11.2026 (End of Sprint 9 / IP34)**

### Goal

Hand over a production-ready, fully containerized system with complete documentation to CLAG.

### Features

**Declaration Value Calculations** (Epic &27)
- Freight cost allocation by weight — proportional distribution across line items (US-1.7, #240/#241)
- Global discount handling & order of operations — discounts before freight (US-1.8, #242/#243)

**Documentation & Handover**
- Full Product & Admin Documentation
- Published Webpage

### Metrics

- 100% test-pass rate across unit and integration tests
- Formal sign-off and handover approval by CLAG contacts
- End-to-end: PDF → validated → freight/discount → SCOPE CSV

---

## Post-MVP (Deferred)

| # | Title | Priority |
|---|---|---|
| #85 | Define and Configure Flexible Output Methods (Export Connectors) | Low, Nice to have |
| #87 | Automated Template Detection Based on Ingested PDF Content | Low, Risk |
| #101 | Implement Template Version Control and Reversion Mechanism | Low, Nice to have |
| #147 | Select and Configure Table Parsing Method in UI | TBD |

---

## Epics

| Epic | Title | Release |
|---|---|---|
| &25 | [Customs Data Validation & Normalization](https://gitlab.fhnw.ch/groups/ip34-fs26/customssupport/-/epics/25) | Beta 2 |
| &26 | [Customs Transformation & Compliance Logic](https://gitlab.fhnw.ch/groups/ip34-fs26/customssupport/-/epics/26) | Beta 3 |
| &27 | [Declaration Value Calculations](https://gitlab.fhnw.ch/groups/ip34-fs26/customssupport/-/epics/27) | Final |
