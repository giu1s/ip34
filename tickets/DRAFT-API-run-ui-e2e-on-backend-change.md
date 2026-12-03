# Run the UI E2E tests when the backend changes

**Project:** pdlc-api
**Label:** `backlog::draft`

## User Story

**As a** backend developer,

**I want** the pdlc-api pipeline to run the pdlc-ui E2E tests against the backend version it just built,

**So that** I notice immediately if my backend change breaks the UI, instead of only with the next UI commit.

## Description

The pdlc-ui E2E tests currently only run when the UI changes. A backend change that breaks the UI is only noticed with the next UI commit.

After each backend build, the pdlc-api pipeline should start the pdlc-ui E2E tests against the backend version it just built. If those tests fail, the backend pipeline (and its MR) should fail too.

The UI side is already prepared: when pdlc-api starts the pdlc-ui pipeline, only the E2E tests run there.

## Acceptance Criteria

- [ ] A new job in pdlc-api runs after `build_dev` and starts the pdlc-ui pipeline on `main`.
- [ ] The pdlc-ui pipeline it starts runs the E2E tests against the backend image built from that commit.
- [ ] The pdlc-api pipeline fails if the UI E2E tests fail.
- [ ] GitLab permissions are set so pdlc-api is allowed to start the pdlc-ui pipeline.
