# Organize Handover and Give CLAG Access

**Project:** customs-support
**Label:** `backlog::draft`

## User Story

**As a** project team,

**I want** to organize the handover and give CLAG access to the application, repositories and documentation,

**So that** CLAG, or the software partner it appoints, can take over operation and further development without delay.

## Description & Context

The handover has to happen quickly, and the software partner of CLAG may take time to start (see risk #271). Access, responsibilities and knowledge must therefore be prepared early. Depends on the documentation ticket for the content handed over.

## Acceptance Criteria

- [ ] **Handover plan**: Date, participants (team, CLAG, software partner), scope and agenda are defined and agreed with CLAG.
- [ ] **Application access**: CLAG users have accounts with the right roles (standard user, SuperUser) in the production environment; login is verified by CLAG.
- [ ] **Repository access**: CLAG or the software partner has access to pdlc-api, pdlc-ui and customs-support (issues, boards, CI/CD, container registry), with defined permission levels.
- [ ] **Environment and secrets**: Deployment on the CLAG environment, configuration, credentials and tokens are handed over in a secure way (no secrets in tickets or chats); tokens used by the team are rotated.
- [ ] **Documentation delivered**: Product and admin documentation (see documentation ticket), architecture, decision log, release and tagging conventions.
- [ ] **Knowledge transfer session**: At least one walkthrough of the application, template creation, deployment and troubleshooting; recording or notes are stored.
- [ ] **Open items list**: Known bugs, open tickets, risks and backlog (including future enhancements) are handed over and prioritized.
- [ ] **Acceptance**: CLAG confirms the handover in writing; the team's own access is reduced or removed as agreed.

## Open Points

- Who is the contact at CLAG and at the software partner.
- Hosting and ownership of the repositories after the handover.
- Support period after the handover.

## Definition of Done (DoD)

- [ ] Definition of Done fulfilled (see central DoD in project repository/wiki)
