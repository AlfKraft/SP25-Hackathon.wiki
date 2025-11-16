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