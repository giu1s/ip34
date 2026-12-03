# Create/Update Full Product and Admin Documentation

**Project:** customs-support
**Label:** `backlog::draft`, `docs`

## User Story

**As a** customs declarant and as an administrator at CLAG,

**I want** complete, up-to-date product and admin documentation,

**So that** I can use, operate and maintain the application without the project team.

## Description & Context

The functional scope changed with the new "Fields and Naming" table (see US-2.4-API/UI): new standard attributes, preference tick box, procedure code 4000/4200, discount and freight defaults of 0. Existing documentation (architecture, deployment, testing strategy, security policy) must be checked against the current state and extended. Related: Handover planning (#271).

## Acceptance Criteria

- [ ] **Product documentation (user)**: Step-by-step guide for the full workflow: upload, template selection, extraction, review and inline editing, preference tick box, procedure code, discount and freight, export and download.
- [ ] **Fields reference**: Table of all fields (label, German name, scope, required/optional, source) generated from or matching the "Fields and Naming" table; explains which fields block the export and which only warn.
- [ ] **Template guide**: How to create, test, edit and delete templates, including anchor placement in the invoice and table parsing methods.
- [ ] **Admin documentation**: User and role management (SuperUser), customer management, deployment (CI/CD, environments, Docker), configuration and environment variables, backup, updates and dependency management.
- [ ] **Troubleshooting**: Common errors (export blocked, extraction failures, unreadable PDFs) with solutions.
- [ ] **Existing documentation reviewed**: Architecture, deployment, testing and security documents are checked and outdated parts corrected; README files of pdlc-api and pdlc-ui are up to date.
- [ ] **Format and location**: Docs-as-Code in the repository, published via GitLab Pages; language agreed with CLAG (see open points).
- [ ] **Review**: Reviewed by the team and confirmed by CLAG as understandable.

## Open Points

- Documentation language (German, English or both).
- Whether the documentation has to be finished before the handover date.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
