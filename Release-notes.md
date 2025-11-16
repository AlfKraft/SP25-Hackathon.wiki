# Release Notes – Iteration 2 (v0.2.0)

## Backend – Added

### Backend Foundation
- Initialized backend application and project structure (29.09.2025).
- Added basic modules and initial architecture.

### Participant Import (Early Version)
- Implemented validation endpoint for CSV/XLSX files (#33).
- Implemented early participant import endpoint (#37, #39).
- Added basic header parsing and error reporting.

### Participant Retrieval
- Added "Get all participants" API endpoint (#40).

### Team Formation Foundations
- Added initial version of team generation logic (basic motivation/skill scaffolding).

## Backend – Modified
- CI/CD pipeline created and iterated on (#23, #24–#30).
- Minor improvements to repository layout.

## Backend – Fixed
- Fixed validation bugs in early import flow.
- Fixed CI/CD configuration errors.

## Backend – Known Issues
- Team generation logic incomplete.
- Import lacks transactional safety, deduplication, detailed error exports.
- Hackathon logic not fully integrated.
- No questionnaire functionality.
- No authentication or authorization.

---

## Frontend – Added

- First deployable frontend available at:  
  **https://sp-25-hackathon.vercel.app/**
- CSV file validation UI implemented.
- Summary screen showing valid/invalid rows.
- Ability to return and upload a new file after validation errors.

## Frontend – Known Issues
- Limited features implemented.
- No team generation UI yet.
- No questionnaire UI or hackathon management UI.

---

## Summary
Iteration 2 delivered the initial backend foundation, CSV validation and import basics, early CI/CD pipeline, and the first functional frontend version supporting CSV validation and re-upload.

# Release Notes – Iteration 3 (v0.3.0)

## Backend – Added

### Questionnaire System (FR-18, FR-19)
- Implemented questionnaire editing (BE-14).
- Added participant answer submission endpoint.
- Added server-side JSON validation and structure enforcement.
- Linked questionnaire storage to specific hackathon events.

### Participant Management (FR-1, FR-2, FR-10, FR-11)
- Completed participant list API.
- Finalized participant import including deduplication and overwrite logic.
- Added skipped-row export and error reporting.

### Team Formation & Matching (FR-4, FR-5, FR-6, FR-20)
- Implemented automatic team generation logic (version 1).
- Added motivation- and skill-based scoring.
- Added weight sliders and internal balancing logic.

### Hackathon Management (FR-17)
- Implemented hackathon creation, update, listing, and deletion.
- Added validation for dates, questionnaire JSON and status transitions.

## Backend – Modified
- Major refactor into feature-based package structure (BE-11).
- Performance improvements to validation and import.
- Enhanced team generation logic and scoring heuristics.
- Improved transactional integrity during import.

## Backend – Fixed
- Fixed header-mapping issues in import flow.
- Fixed duplicate email handling.
- Corrected package resolution issues after the refactor.
- Fixed multiple CI/CD pipeline failures.

## Backend – Known Issues
- Team generation v1 may still produce uneven team distributions.
- Questionnaire editor requires valid JSON (no FE-side reconstruction).
- No rate limiting for concurrent large uploads.
- Role-based access control not yet implemented.
- Export to external services (e.g., Slack) not yet implemented.

---

## Frontend – Added

### Team Generation UI
- Users can now generate teams of chosen size.
- The system creates visual representations of teams and their members.

### Manual Team Adjustment
- Drag and drop participants between teams to reassign them.
- UI updates team compositions live.

### Team Export
- Implemented export of teams and their members.
  *(Note: backend integration for external services is not yet complete.)*

### Automated E2E Tests
- Cypress E2E tests added.
- Tests cover CSV validation and team generation flows.

## Frontend – Modified
- Improved validation UI for CSV uploads.
- Added team visualization views.
- Enhanced UI responsiveness during generation and dragging.

## Frontend – Known Issues
- Questionnaire UI not yet implemented.
- Hackathon management UI incomplete.
- Some FE actions depend on backend features developed in Iteration 4.
- Team export limited to accessible formats (not Slack integration yet).

---

## Summary
Iteration 3 delivered significant backend features (questionnaire system, participant import finalization, hackathon configuration, automatic team generation, backend refactor, and CI/CD improvements) and major new frontend capabilities (team generation UI, drag-and-drop team adjustments, export functionality, and E2E tests). Some major features remain for the next iteration, especially around role-based access, participant-side views, external integrations, and audit logging.
