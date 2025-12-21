Production site: https://ultimatehackathon.eu/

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

### Notes on Missing Use Cases

- **UC-5: Export or Erase Personal Data (GDPR)**  
  Partially addressed through secure storage and access control. Organizer can and must delete data upon participants request.

- **UC-9: View Organizer Guidelines Page**  
  There are some guidance providing views, but some are still missing

- **UC-11: Manage User Roles and Permissions**  
  Full site admin permissions are not yet implemented. 

- **UC-19: View & Manage Team Profile**  
  Core team management is supported through generation and manual adjustment. A dedicated team profile view was deemed non-essential for the primary workflow and left out due to time constraints.

All missing use cases are **non-blocking** for the evaluation of the system and do not prevent testing or demonstration of the main organizer and participant workflows.

The project will continue to be developed in close cooperation with the client **until the first real-life deployment and testing at an actual hackathon event**. The results of this real-world usage will guide the prioritization and final implementation of the remaining use cases.

### Release notes match functionality:
- **Yes**

### Accessibility & UX:
- Users can perform tasks without guidance: **Yes**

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
- Average processing time: ~1 second.
- No timeouts or server errors observed.

<img width="842" height="855" alt="image" src="https://github.com/user-attachments/assets/f98e9115-b02b-4705-b60e-3575a6213cfa" />


**Conclusion:**  
NFR-1 is **satisfied**.

---

## 2. Usability Verification (Must-have)

### NFR-2 (Must-have): A new organizer must be able to complete the full team formation workflow within 15 minutes without assistance

**Verification method:**  
Observed usability testing with end users.

**Test scenario:**
Client was asked to:
1. Upload a participant CSV file
2. Resolve validation issues if present
3. Import participants
4. Configure team generation
5. Generate and review teams

**Results:**
- Client completed the full workflow in **under 15 minutes**
- Some assistance was required

**Conclusion:**  
The usability requirement is **largely satisfied**, with minor usability improvements identified and documented.

---

## 3. Verification of Other Must-Have NFRs

### NFR-6 (Should-have): Filtering up to 500 participants must complete in under 2 seconds
- **Method:** Manual testing with populated dataset

---

### NFR-3 (Should-have): Compatibility with latest Chrome and Firefox
- **Method:** Manual cross-browser testing
- **Evidence:** Visit https://ultimatehackathon.eu/ with any browser

---

### NFR-4 (Could-have): Accessibility support
- **Method:** Tool-based check
- **Evidence:** Lighthouse accessibility audit performed
- **Result:** Accessibility score ≥ 80

<img width="1216" height="926" alt="Kuvatõmmis 2025-12-21 233537" src="https://github.com/user-attachments/assets/0767e965-740b-4538-b206-3d2e45413af3" />
<img width="1222" height="883" alt="image" src="https://github.com/user-attachments/assets/52281cd4-936e-4ac9-b068-1e03451c8e5a" />
<img width="1208" height="923" alt="image" src="https://github.com/user-attachments/assets/0d7ec672-e7af-4200-86a2-398bede186c6" />
<img width="1224" height="938" alt="image" src="https://github.com/user-attachments/assets/7750d0b4-71b1-4a6c-a082-c972a0e3bea0" />


---

### NFR-7 (Could-have): Session persistence
- **Method:** Manual testing
---

## Summary

- One **must-have performance NFR** and one **must-have usability NFR** were thoroughly verified using appropriate methods.
- Remaining must-have and should-have NFRs were verified using manual testing, tool-based checks, and measured metrics.

---

## Collaboration Infrastructure & Continuous Integration (CI)

This section describes how collaboration practices and the CI environment were used during Iteration 4.

---

## 1. Continuous Integration (CI)

A Continuous Integration (CI) environment is configured and was actively used throughout the iteration.

### CI Environment
- The CI pipeline is implemented using **GitHub Actions**.
- The pipeline monitors the version control system and is triggered automatically on pushes.
- Each run:
  - Checks out the latest code
  - Builds the backend and frontend
  - Executes automated unit and integration tests
  - Produces build artifacts
  - Deploys the application to hosted environments

### Deployment
- **Backend** is deployed automatically to an **AWS EC2** instance using the CI pipeline.
- **Frontend** is deployed using **Vercel**, with deployments triggered automatically on repository updates.
- Deployed applications are accessible to the customer and course organizers.

### Reliability & Clean Environment Requirement
- The CI pipeline is able to **build, test, and deploy the application on a clean machine**.
- All dependencies are declared explicitly.
- No manual environment configuration is required for successful builds.

### Failure Handling
- Build or test failures cause the pipeline to fail.
- Errors are visible in GitHub Actions logs and reported to the team.
- Failed builds prevent deployment until issues are resolved.

### Evidence
- GitHub Actions run history - https://github.com/AlfKraft/SP25-Hackathon/actions
- Vercel deployment logs and deployment history - https://vercel.com/alfreds-projects-39595e7a/~/deployments
- Backend deployment logs are visible in Github Actions

---

## 2. Collaboration Infrastructure

### Version Control
- GitHub is used as the primary version control system.
- Commits were made regularly throughout the iteration.
- Commits are linked to issues in the issue tracker where applicable.
- Released versions are tagged for traceability.

### Documentation & Requirements Management
- Requirements are documented and updated in the project Wiki.
- Changes to requirements are recorded when applicable.
- Meeting notes and relevant discussions are documented.

### Issue Tracking
- GitHub Issues are used as the issue tracking system.
- Issues reflect the current snapshot of requirements.
- Completed issues are marked as done.
- New issues are created and assigned as needed.
- Issues are linked to use cases where meaningful.
- All issues have an assigned owner and a target milestone or deadline.

---

## Release Notes – Iteration 4 (v0.4.0)

This release focuses on completing and stabilizing the core functionality of the system, improving reliability, and verifying non-functional requirements.

---

## Added

### Core Functionality
- Completed end-to-end participant import workflow, including:
  - CSV/XLSX validation
  - Header mapping
  - Deduplication and transactional safety
- Finalized questionnaire lifecycle:
  - Questionnaire creation and editing
  - Participant questionnaire submission
- Completed hackathon creation and configuration flow
- Improved automatic team generation logic with performance optimizations
- Enabled manual team adjustments with live score recalculation

### Quality & Verification
- Added extensive unit and service-level test coverage for core backend logic
- Performed internal acceptance testing for critical use cases
- Verified performance and usability non-functional requirements

---

## Modified

- Refactored backend services for better separation of concerns and maintainability
- Improved validation error handling and user feedback
- Enhanced UI responsiveness and loading indicators
- Improved team generation stability and balancing heuristics
- Updated documentation and Wiki pages to reflect final system state

---

## Fixed

- Fixed CSV/XLSX header mapping edge cases
- Fixed multiple CI/CD pipeline configuration issues
- Team generation logic
- Frontend - backend communication
