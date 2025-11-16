# Iteration 3 – Deliverables

## 1. Customer Feedback Summary
**Customer:**  
**Meeting date:**  
**Link to working version provided:**  

### What customer tested:
- 

### Feedback received:
- 

### Changes applied based on feedback:
- 

### Requirement updates from feedback:
- 

---

## 2. Application Functionality

### Core use cases implemented:
- [x] UC-1:  
- [x] UC-2:  
- [x] UC-3:  
- [ ] UC-4: 
- [ ] UC-5: 
- [x] UC-6: 
- [ ] UC-7: 
- [x] UC-8:
- [ ] UC-9: 
- [ ] UC-10: 
- [ ] UC-11: 
- [ ] UC-12:  
- [ ] UC-13: 
- [x] UC-14:
- [ ] UC-15:
- [x] UC-16
- [x] UC-17
- [x] UC-18
- [ ] UC-19

### Functionality status:
- Working features:
  -  
- Known bugs (must not block testing):
  - Issue #  
  - Issue #  

### Release notes match functionality:
- Yes / No  
(Explain if No)

### Accessibility & UX:
- Users can perform tasks without guidance: Yes/No  
- Notes:  

---

## 3. Continuous Integration (CI/CD)

### CI/CD Pipeline:
**Repository: https://github.com/AlfKraft/SP25-Hackathon**  
**Pipeline link: https://github.com/AlfKraft/SP25-Hackathon/blob/develop/.github/workflows/deploy-be.yml**  
**Deployed environment: Backend: http://ec2-13-60-173-183.eu-north-1.compute.amazonaws.com**  

### CI actions performed:
- [x] Build  
- [x] Tests executed  
- [x] Artifact / JAR generated  
- [x] Deployed to server  
- [x] Automated on push  

### Evidence (screenshots/links):
- https://vercel.com/alfreds-projects-39595e7a/~/deployments
- https://github.com/AlfKraft/SP25-Hackathon/actions

---

## 4. Testing

### 1. Hackathon Module
### Controller Tests
- AdminHackathonControllerTest  
- HackathonControllerTest  
- QuestionnaireAdminControllerTest  
- QuestionnaireControllerTest  

### Service Tests
- HackathonAdminServiceTest  
- HackathonServiceTest  
- QuestionnaireServiceTest  


### 2. Importing Module

### Controller Tests
- UploadControllerTest  

### Service Tests
- UploadServiceTest  

### E2E Tests (minimum 2 core use cases)
- Use Case 1:  
- Use Case 2:  
(E2E test report screenshot)

---

## 5. Requirements Documentation

### All requirements identified:
- Yes

### Final form confirmation:
- All requirements finalized? No  

---

## 6. Scope for Final Iteration (Iteration 4)

### Deliverables planned:
- Implement role-based access control (organizer, co-organizer, participant, admin).  
- Add audit logging for key operations (participant edits, deletions, team adjustments, questionnaire edits).  
- Complete frontend UI for questionnaire answering and questionnaire management.  
- Add participant-facing dashboard (event details, team assignment).  
- Add export improvements (clean CSV export, formatting consistency).  
- Implement milestone reminders (email or in-app notifications).  
- Improve team generation logic (edge cases, stability, balancing).  
- Add missing E2E tests covering new UI flows.  
- Address remaining NFRs: performance tuning for filtering, browser support, accessibility evaluation.  
- Prepare final documentation: release notes v0.4.0, meeting log, requirements updates. 

## 8. Project Management Proof

### Version Control:
- Frequent commits:
https://github.com/AlfKraft/SP25-Hackathon/commits/develop/
https://github.com/AlfKraft/SP25-Hackathon/commits/front
- Commits linked to issues: Yes 

### Requirements updated in wiki:
- Yes

