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
Correct. Documentation is missing in the reviewed branch. A complete root-level README is now available.

---

### Acceptance Test Failures (AT-02, AT-04, AT-05, AT-06, AT-07, AT-08)
**Review finding:** Multiple core features failed or were non-functional.

**Response:**  
All listed failures stem from backend-dependent functionality that was not present in the reviewed branch. These use cases are fully implemented, tested, and integrated in the `develop` branch, including:
- CSV/XLSX validation and import
- Search and filtering logic
- Team generation engine
- Hackathon creation and validation

The `main` branch contained only UI at the time of the review.

---

### CI/CD Visibility
**Review finding:** CI/CD and testing not observed.

## 3. Peer Review Response

Below we address the points raised in the peer review and clarify the project state at the time of evaluation.

---

### Backend Implementation
**Review finding:** No backend code present.

**Response:**  
The backend is fully implemented and tested in the `develop` branch, including participant import, hackathon management, questionnaire lifecycle, and team generation.  
At the time of the review, the `main` branch intentionally contained only the project structure and was not yet merged with the completed backend implementation. The `main` branch was therefore not representative of the current functional state of the system.

---

### `.idea` Directory Committed
**Review finding:** `.idea` directory should not be committed.

**Response:**  
This is a valid observation. The `.idea` directory was committed unintentionally. This has since been addressed by updating the `.gitignore` configuration, and the directory will not be included in the final release.

---

### Missing README / Installation Documentation
**Review finding:** No root README or installation guide.

**Response:**  
At the time of the review, a root-level README was missing from the `main` branch. A complete README has since been added, describing prerequisites, setup steps, and how to run the application in a development environment.

---

### Acceptance Test Failures (AT-02, AT-04, AT-05, AT-06, AT-07, AT-08)
**Review finding:** Multiple core features failed or were non-functional.

**Response:**  
The reported failures are related to backend-dependent functionality that was not present in the reviewed branch. These features are fully implemented, integrated, and tested in the `develop` branch, including:
- CSV/XLSX validation and participant import
- Search and filtering functionality
- Automatic team generation
- Hackathon creation and validation flows

At the time of review, the `main` branch primarily exposed frontend components without backend connectivity.

---

### CI/CD Visibility
**Review finding:** CI/CD and testing were not observed.

**Response:**  
CI/CD pipelines and automated tests are configured and actively used on the `develop` branch. The pipelines were intentionally not enabled on `main` until the final merge to ensure stability of the release branch.

---

## 4. Resolution and Final Notes

- The peer review feedback was carefully analyzed.
- Documentation, repository hygiene issues, and branch clarity concerns have been addressed.
- All raised points are either resolved or explained by the project’s branching strategy.

The reviewers did not raise issues directly during development, and the peer review was received only a few hours before the response deadline. Nevertheless, all feedback has been addressed thoroughly in this response.

If required, the project can now be re-evaluated using the **updated `main` branch**, which reflects the completed implementation.


