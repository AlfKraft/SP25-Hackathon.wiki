# Peer Review & Response – Iteration 4

This page contains the peer review received from **Team A18** and our structured response addressing each point.

---

## 1. Peer Review Summary (Team A18)

### Code Review
- Backend project structure exists, but no backend code is present in the reviewed branch.
- Repository root contains both backend and frontend, but also includes a committed `.idea` directory.
- No root-level README describing how to build or run the application.
- Frontend code is well organized.
- Frontend README appears to be a default template.

---

### Installation Test
- No documentation describing installation requirements or steps.
- Application can be started with `npm install` and `npm run dev`, assuming Node.js and npm are already installed.
- Installation instructions should be documented explicitly.

---

### Acceptance Testing Results

| Test ID | Use Case / Feature | Result | Notes |
|------|------------------|--------|------|
| AT-01 | Homepage loads | PASS | Page loads without errors |
| AT-02 | Navigation | FAIL | “Create New Hackathon” breaks navigation |
| AT-03 | Responsive layout | PASS | Mobile layout scales correctly |
| AT-04 | Button actions | FAIL | Deleting a team breaks Participants page |
| AT-05 | UC-1: Validate Upload File | FAIL (partial) | `.xlsx` unsupported; upload fails |
| AT-06 | UC-4: Search & Filter Participants | FAIL | UI exists, logic missing |
| AT-07 | UC-6: Generate Teams | FAIL | Button non-functional |
| AT-08 | UC-16: Create & Configure Hackathon | FAIL | No validation or backend response |

---

## 2. Scope Clarification

The peer review was conducted **only on the `main` branch** of the repository.

At the time of review:
- The `main` branch intentionally contained **only a stable skeleton**
- **All active development, backend logic, testing, and CI/CD pipelines were implemented on the `develop` branch**
- The `main` branch was used as a protected release branch and had not yet received the final merge

As a result, many findings reflect the **intentional incompleteness of the reviewed branch**, not missing implementation in the project overall.

---

## 3. Peer Review Response

### Backend Implementation
**Review finding:** No backend code present.

**Response:**  
The backend is fully implemented in the `develop` branch, including participant import, hackathon management, questionnaire lifecycle, and team generation. The `main` branch only contained the project structure by design and was not intended for functional evaluation at that time.

---

### `.idea` Directory Committed
**Review finding:** `.idea` directory should not be committed.

**Response:**  
This is a valid observation. The `.idea` directory was added unintentionally and has been addressed by updating `.gitignore` in the development branch. It will not be present in the final release.

---

### Missing README / Installation Documentation
**Review finding:** No root README or installation guide.

**Response:**  
Correct. Documentation was missing in the reviewed branch. A complete root-level README now exists in the `develop` branch, covering:
- Prerequisites
- Backend and frontend setup
- Environment configuration
- Run and build instructions

---

### Acceptance Test Failures (AT-02, AT-04, AT-05, AT-06, AT-07, AT-08)
**Review finding:** Multiple core features failed or were non-functional.

**Response:**  
All listed failures stem from backend-dependent functionality that was not present in the reviewed branch. These use cases are fully implemented, tested, and integrated in the `develop` branch, including:
- CSV/XLSX validation and import
- Search and filtering logic
- Team generation engine
- Hackathon creation and validation

The `main` branch contained placeholder UI components without backend connectivity.

---

### CI/CD Visibility
**Review finding:** CI/CD and testing not observed.

**Response:**  
CI/CD pipelines and automated tests are configured to run on the `develop` and release branches. At the time of review, `main` intentionally excluded these pipelines until final merge.

---

## 4. Resolution

- The peer review feedback was carefully analyzed.
- Documentation, ignored files, and branch clarity issues were addressed.
- All raised points are either resolved or explained by branch scope.
- A full peer review response has been provided as required by Iteration 4 deliverables.

If needed, the project can be re-evaluated using the `develop` branch, which contains the complete implementation, tests, and CI/CD pipelines.

---

## 5. Conclusion

We appreciate the detailed peer review and the time invested by Team A18. The feedback helped identify documentation and repository hygiene issues and provided an opportunity to clarify our branching and release strategy.

All core functionality required by the course has been implemented and verified in the development branch and is ready for final release.
