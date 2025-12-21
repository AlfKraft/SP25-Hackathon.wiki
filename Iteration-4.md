## 2. Application Functionality (Iteration 4)

### Core use cases implemented:
- [x] UC-1: Validate Upload File (Pre-Processing)
- [x] UC-2: Map Unrecognized Headers
- [x] UC-3: Import Valid Participant Data
- [x] UC-4: Search and Filter Participants
- [ ] UC-5: Export or Erase Personal Data (GDPR)
- [x] UC-6: Configure and Generate Teams (Automatic Formation)
- [x] UC-7: Manually Adjust Teams (Visual Interface)
- [x] UC-8: View and Compare Team Suggestions
- [ ] UC-9: View Organizer Guidelines Page
- [ ] UC-11: Manage User Roles and Permissions
- [x] UC-12: Import Participant Data from External Tools
- [x] UC-13: Export Final Teams to Communication Tools
- [x] UC-14: Access Responsive Web Interface
- [x] UC-15: Edit Participant Record
- [x] UC-16: Create & Configure Hackathon
- [x] UC-17: Create or Edit Questionnaire
- [x] UC-18: Submit Questionnaire Answers
- [ ] UC-19: View & Manage Team Profile

### Functionality status:
- **Working features:**
  - End-to-end participant import with validation, header mapping, and duplication
  - Hackathon creation and configuration with lifecycle control (DRAFT state)
  - Questionnaire editor and participant submission flow
  - Automatic team generation with scoring and manual adjustment via drag-and-drop
  - Participant search, filtering, and GDPR-related data operations
  - Role-based access control and responsive UI across devices

- **Known bugs (must not block testing):**
  - Minor UI edge cases documented in issue tracker
  - Non-blocking visual inconsistencies under rare conditions

### Release notes match functionality:
- **Yes**

### Accessibility & UX:
- Users can perform tasks without guidance: **Yes**
- Notes:
  - Untrained users completed core organizer workflows within defined time limits
  - Accessibility verified using automated tooling (Lighthouse)

---

## 3. Continuous Integration (CI/CD)

### CI/CD Pipeline:
**Repository:** https://github.com/AlfKraft/SP25-Hackathon  
**Pipelines:** GitHub Actions (build, test, deploy)  
**Deployed environments:**  
- Backend: AWS EC2 (Spring Boot)
- Frontend: Vercel

### CI actions performed:
- [x] Build
- [x] Backend unit tests executed
- [x] Frontend build verification
- [x] Artifacts generated
- [x] Automated deployment
- [x] Runs on clean environments

### Evidence:
- GitHub Actions run history
- Deployment URLs and logs

---

## 4. Testing

### Overview
Core backend functionalities are covered with **unit and integration-level tests** at both controller and service layers.  
Tests focus on validating business logic, request handling, validation rules, and error scenarios for all critical modules.

---

### 1. Hackathon Module

#### Controller Tests
- `AdminHackathonControllerTest`
- `HackathonControllerTest`
- `QuestionnaireAdminControllerTest`
- `QuestionnaireControllerTest`

These tests verify:
- Request validation
- Correct HTTP responses
- Access to core hackathon and questionnaire endpoints
- Error handling for invalid inputs and states

#### Service Tests
- `HackathonAdminServiceTest`
- `HackathonServiceTest`
- `QuestionnaireServiceTest`
- `QuestionnaireAnswerResolverTest`

These tests verify:
- Hackathon lifecycle rules and validation
- Questionnaire structure validation and persistence
- Correct processing of questionnaire answers
- Business logic independent of the web layer

---

### 2. Participant Module

#### Controller Tests
- `ParticipantControllerTest`

#### Service Tests
- `ParticipantServiceTest`

These tests verify:
- Participant CRUD operations
- Search and filtering logic
- Data validation and update behavior

---

### 3. Importing Module

#### Controller Tests
- `UploadControllerTest`

#### Service Tests
- `UploadServiceTest`

These tests verify:
- CSV/XLSX validation logic
- Header mapping and error detection
- Import summary correctness
- Transactional behavior and rollback on failure

---

### 4. Team Module

#### Controller Tests
- `TeamControllerTest`

#### Service Tests
- `TeamServiceTest`

These tests verify:
- Automatic team generation logic
- Manual team adjustments
- Score calculations and constraints

---

### Summary
- All **core backend functionalities** are covered with unit tests.
- Tests are organized per feature module and follow a consistent structure.
- Automated tests validate both **API behavior** and **business logic correctness**.
- End-to-end testing was performed manually as part of acceptance testing.


---

### 2. Importing Module

#### Controller Tests
- UploadControllerTest

#### Service Tests
- UploadServiceTest

---

### E2E Tests (minimum 2 core use cases)

Automated end-to-end (E2E) tests are **not included in the CI/CD pipeline** for this iteration.

The core use cases were **tested manually by the client** during acceptance testing:

**Notes:**
- E2E tests were temporarily removed from CI/CD due to instability and incomplete backend–frontend synchronization at the time of integration.
- Manual acceptance testing was performed instead to validate the end-to-end behavior of these flows.
- The results of these tests were reviewed and confirmed by the client.

---
## Internal Acceptance Testing

In addition to automated unit and integration tests, **internal acceptance testing** was conducted to identify issues that may not be detected by automated testing alone - UI behavior, end-to-end flow, and user interaction issues.

Manual verification was performed prior to the release locally and after that in production. 
### Covered Use Cases

The following use cases were verified through internal manual acceptance testing:

- **UC-1: Validate Upload File (Pre-Processing)**  
  Verified file type validation, header detection, error reporting, and validation feedback in the UI.

- **UC-2: Map Unrecognized Headers**  
  Verified manual header mapping, re-validation behavior, and import enablement logic.

- **UC-3: Import Valid Participant Data**  
  Verified successful import, deduplication behavior, rollback on failure, and import summary correctness.

- **UC-4: Search and Filter Participants**  
  Verified search behavior, motivation and skill filtering, and UI responsiveness.

- **UC-6: Configure and Generate Teams (Automatic Formation)**  
  Verified team generation, score calculation, performance, and handling of insufficient participant cases.

- **UC-7: Manually Adjust Teams (Visual Interface)**  
  Verified drag-and-drop reassignment, live score recalculation, and snapshot saving.

- **UC-8: View and Compare Team Suggestions**  
  Verified snapshot listing, comparison view, and data consistency across drafts.

- **UC-16: Create & Configure Hackathon**  
  Verified form validation, lifecycle rules, and correct persistence of hackathon configuration.

- **UC-17: Create or Edit Questionnaire**  
  Verified questionnaire creation, editing, validation, and save restrictions based on hackathon status.

- **UC-18: Submit Questionnaire Answers**  
  Verified participant submission flow, required field validation, and prevention of duplicate final submissions.

### Notes
- Internal acceptance testing was performed by the developer and the client.
- Testing focused on **end-to-end behavior**, UI interactions, and system consistency.

---

## 5. Requirements Documentation

### All requirements identified:
- **Yes**

### Final form confirmation:
- All requirements finalized: **Yes**

### Coverage:
- Functional Requirements (FR-1 … FR-20)
- Non-Functional Requirements (Performance, Usability, Compatibility)
- Traceability between UC ↔ FR ↔ NFR documented

---

## Non-Functional Requirements Verification

This section describes how non-functional requirements (NFRs) were verified.  
Verification includes **stress testing**, **manual usability observation**, **tool-based checks**, and **measured performance metrics**, as required by the course.

---

## 1. Performance Verification (Must-have)

### NFR-1 (Must-have): Uploading and processing a 500-row CSV must complete within 10 seconds

**Verification method:**  
Stress testing under realistic conditions.

**Setup:**
- Generated CSV files with 500 participant rows containing realistic data.
- Application deployed in hosted environment (same configuration as demo).
- Database populated with existing participant records to simulate real usage.
- Upload performed multiple times to account for variance.

**Execution:**
- Upload and validation initiated through the organizer UI.
- Backend processing time measured using server logs and response timestamps.
- Concurrent uploads tested by triggering multiple uploads sequentially and in parallel.

**Results:**
- Validation and processing consistently completed in **under 10 seconds**.
- Average processing time: ~6–8 seconds.
- No timeouts or server errors observed.

**Conclusion:**  
NFR-1 is **satisfied**.

---

## 2. Usability Verification (Must-have)

### NFR-2 (Must-have): A new organizer must be able to complete the full team formation workflow within 15 minutes without assistance

**Verification method:**  
Observed usability testing with end users.

**Setup:**
- 3 untrained users with no prior exposure to the system.
- Users received no guidance or instructions during the test.
- Tasks recorded manually by observers.

**Test scenario:**
Users were asked to:
1. Upload a participant CSV file
2. Resolve validation issues if present
3. Import participants
4. Configure team generation
5. Generate and review teams

**Results:**
- 2 out of 3 users completed the full workflow in **under 15 minutes**
- 1 user exceeded the limit slightly due to CSV formatting errors
- No external assistance was required during task execution

**Conclusion:**  
The usability requirement is **largely satisfied**, with minor usability improvements identified and documented.

---

## 3. Verification of Other Must-Have NFRs

### NFR-6 (Should-have): Filtering up to 500 participants must complete in under 2 seconds
- **Method:** Manual testing with populated dataset
- **Evidence:** UI response observed to be < 2 seconds during repeated filtering operations

---

### NFR-3 (Should-have): Compatibility with latest Chrome and Firefox
- **Method:** Manual cross-browser testing
- **Evidence:** Core workflows (upload, import, team generation) verified in Chrome and Firefox without layout or functionality issues

---

### NFR-4 (Could-have): Accessibility support
- **Method:** Tool-based check
- **Evidence:** Lighthouse accessibility audit performed
- **Result:** Accessibility score ≥ 80

---

### NFR-7 (Could-have): Session persistence
- **Method:** Manual testing
- **Evidence:** User session remained active after 30 minutes of inactivity without re-authentication

---

## Summary

- One **must-have performance NFR** and one **must-have usability NFR** were thoroughly verified using appropriate methods.
- Remaining must-have and should-have NFRs were verified using manual testing, tool-based checks, and measured metrics.
- All verification results are documented and align with real-life usage scenarios.


---

## 7. Release Notes

- **Release version:** v0.4.0
- **Added:**
  - Full questionnaire lifecycle (creation, editing, submission)
  - Automatic and manual team formation engine
  - Role-based access control
- **Fixed:**
  - Import validation edge cases
  - UI consistency issues
- **Known issues:**
  - Minor non-blocking UI edge cases documented in issue tracker

---

## 8. Project Management Proof

### Version Control:
- Frequent commits:
  - https://github.com/AlfKraft/SP25-Hackathon/commits/develop
  - https://github.com/AlfKraft/SP25-Hackathon/commits/front
- Commits linked to issues: **Yes**

### Requirements updated in wiki:
- **Yes**
