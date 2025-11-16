# Participant Data Management

# UC-1. Validate Upload File (Pre-Processing)
**Primary Actor:** Hackathon Organizer  
**Related FRs:** FR-1, FR-9, FR-15  
**Goal:** Validate CSV/XLSX participant data before import.

## Main Flow
1. Organizer selects a file.  
2. System validates file type, headers, and row format.  
3. System produces a **Validation Report** (valid/invalid rows, missing headers, top errors).

## Alternate Flows
- A1: Unsupported file → error `UPL_001_UNSUPPORTED_TYPE`.  
- A2: 0 valid rows → error `UPL_NO_VALID`; import disabled.

## Acceptance Criteria
- **AC-1.1** File types limited to .csv and .xlsx; others rejected with `UPL_001_UNSUPPORTED_TYPE`.  
- **AC-1.2** Validation report includes `totalRows`, `validRows`, `invalidRows`, `missingRequiredHeaders`, and `topErrors`.  
- **AC-1.3** If `validRows == 0`, `UPL_NO_VALID` appears in `topErrors`.  
- **AC-1.4** At least three error types (by frequency) are displayed.  
- **AC-1.5** Validation completes within 10 s for ≤ 5 000 rows.

---

# UC-2. Map Unrecognized Headers
**Primary Actor:** Organizer  
**Related FRs:** FR-1, FR-15  
**Goal:** Map unknown headers to expected system fields.

## Main Flow
1. System lists unmapped headers.  
2. Organizer links them manually or confirms auto-suggested matches.  
3. System re-runs validation with new mapping.

## Acceptance Criteria
- **AC-2.1** All unmapped headers displayed in mapping table.  
- **AC-2.2** Auto-suggested mapping shown when similarity ≥ 0.7.  
- **AC-2.3** Import button disabled until all required headers mapped.  
- **AC-2.4** Re-validation instantly updates `unmappedHeaders` and `missingRequiredHeaders`.

---

# UC-3. Import Valid Participant Data
**Primary Actor:** Organizer  
**Related FRs:** FR-1, FR-2, FR-9, FR-17  
**Goal:** Persist validated participant data and associate imported participants with a selected hackathon.

## Main Flow
1. Organizer confirms import and selects a target hackathon.  
2. System loads preview rows from cache.  
3. System validates each row; invalid rows are counted as skipped.  
4. System deduplicates valid rows by email (latest row wins).  
5. System checks for existing participants by email.  
6. System inserts new participants or updates existing ones.  
7. System links each inserted/updated participant to the selected hackathon.  
8. System saves all changes in a single transaction.  
9. System returns an Import Summary (inserted / updated / skipped / deduped).

## Alternate Flows
- **A1:** Database error → all changes rolled back; return `IMP_DB_FAIL`.  
- **A2:** Duplicate emails in the import → dedupe applied (latest wins).  
- **A3:** Hackathon not found → import aborted with `IMP_HACKATHON_NOT_FOUND`.

## Acceptance Criteria
- **AC-3.1** Summary lists inserted, updated, skipped, and deduped counts accurately.  
- **AC-3.2** `skipped.csv` download includes row number + error codes.  
- **AC-3.3** Entire import runs inside a transaction; any DB write error causes full rollback.  
- **AC-3.4** Import of 5 000 rows completes in ≤ 20 seconds.  
- **AC-3.5** Participant data is stored with at-rest encryption enabled.  
- **AC-3.6** All successfully imported participants appear in the hackathon’s participant list.  
- **AC-3.7** Linking participants to hackathon uses the join table without creating duplicates.  

---

# UC-4. Search and Filter Participants
**Primary Actor:** Organizer  
**Related FRs:** FR-2  
**Goal:** Locate participants efficiently.

## Main Flow
1. Organizer searches by name/email.  
2. Filters by motivation and skills.

## Acceptance Criteria
- **AC-4.1** Search latency ≤ 500 ms for 1 000 records.  
- **AC-4.2** Motivation filter supports Low/Medium/High.  
- **AC-4.3** Skill filter uses top 10 skills dynamically.  
- **AC-4.4** Combined search + filter works conjunctively.

---

# UC-5. Export or Erase Personal Data (GDPR)
**Actors:** Participant (request), Organizer/Admin (execute)  
**Related FRs:** FR-3, FR-9, FR-10, FR-11  
**Goal:** Fulfil GDPR right to access and erasure.

## Main Flow (Export)
1. Participant requests data copy.  
2. System generates JSON + CSV with all fields.

## Main Flow (Erasure)
1. Participant requests deletion.  
2. Admin confirms; system deletes records and logs action.

## Acceptance Criteria
- **AC-5.1** Export produced within 1 business day of request.  
- **AC-5.2** Export includes field list and source batch ID.  
- **AC-5.3** Deletion creates audit log (email hash, timestamp, admin ID).  
- **AC-5.4** PII columns stored encrypted (AES-256 or DB TDE).  
- **AC-5.5** Deleted data no longer searchable or exportable.

---

# Team Formation & Matching

# UC-6. Configure and Generate Teams (Automatic Formation)
**Primary Actor:** Organizer  
**Related FRs:** FR-4, FR-6  
**Goal:** Automatically create balanced teams.

## Main Flow
1. Organizer sets team size range (min/max) and weight slider (0–100).  
2. System analyzes participants and proposes draft teams.  
3. Organizer reviews TeamScore, Motivation %, Skills %.  
4. Organizer saves snapshot for comparison.

## Alternate Flows
- A1: Too few participants → warning + disable Generate.  
- A2: Missing target skills → system auto-detects top 5 skills.

## Acceptance Criteria
- **AC-6.1** Slider 0–100 (step 5) affects score calculation live.  
- **AC-6.2** TeamScore = `round(100*(W*M+(1-W)*S))`.  
- **AC-6.3** Each team shows TeamScore, Motivation %, Skills %, Size.  
- **AC-6.4** ≥ 80 % of teams contain ≥ 1 High-motivation member (if available).  
- **AC-6.5** Generation ≤ 5 s for 60-participant dataset.  
- **AC-6.6** Scores color-coded (red 0–39, amber 40–69, green 70–100).

---

# UC-7. Manually Adjust Teams (Visual Interface)
**Primary Actor:** Organizer  
**Related FRs:** FR-5  
**Goal:** Fine-tune teams manually.

## Main Flow
1. Organizer drags participants between teams.  
2. System recalculates TeamScore in real time.  
3. Organizer saves revised snapshot.

## Acceptance Criteria
- **AC-7.1** Drag-and-drop UI supports reassignment between teams.  
- **AC-7.2** Scores update within 1 s of move.  
- **AC-7.3** Undo/redo stack ≥ 5 steps (optional Iteration 2).  
- **AC-7.4** Snapshots versioned and timestamped.

---

# UC-8. View and Compare Team Suggestions
**Primary Actor:** Organizer  
**Related FRs:** FR-6  
**Goal:** Evaluate alternative team drafts.

## Main Flow
1. System lists saved draft snapshots with scores.  
2. Organizer selects two or more drafts to compare.

## Acceptance Criteria
- **AC-8.1** Each draft displays TeamScore range (min/avg/max).  
- **AC-8.2** Comparison view shows differences in Motivation and Skills coverage.  
- **AC-8.3** Snapshots retrievable by ID and timestamp.  
- **AC-8.4** View loads ≤ 2 s for ≤ 10 snapshots.

---

# User Guidance & Support

# UC-9. View Organizer Guidelines Page
**Primary Actor:** Organizer  
**Related FRs:** FR-7  
**Goal:** Access best-practice guides inside the app.

## Acceptance Criteria
- **AC-9.1** Guidelines menu visible from dashboard.  
- **AC-9.2** Content organized into sections (e.g., Pre-Event, During, Post).  
- **AC-9.3** Responsive design verified on mobile and desktop.

---

# UC-10. Receive Automatic Milestone Reminders
**Primary Actor:** Organizer  
**Related FRs:** FR-8  
**Goal:** Stay on schedule with event milestones.

## Acceptance Criteria
- **AC-10.1** Organizer can define key dates (start, team freeze, demo day).  
- **AC-10.2** System sends email or dashboard alerts at configurable intervals.  
- **AC-10.3** Notification history logged per user.

---

# Security, Access & Integration

# UC-11. Manage User Roles and Permissions
**Primary Actor:** Admin / Organizer  
**Related FRs:** FR-13  
**Goal:** Enforce role-based access.

## Acceptance Criteria
- **AC-11.1** Roles = Organizer, Co-Organizer, Participant, Admin.  
- **AC-11.2** Unauthorized users receive HTTP 403.  
- **AC-11.3** Role permissions configurable via admin panel.  
- **AC-11.4** Changes audited with timestamp and actor ID.

---

# UC-12. Import Participant Data from External Tools
**Primary Actor:** Organizer  
**Related FRs:** FR-15  
**Goal:** Integrate registration forms (Google Forms, Typeform).

## Acceptance Criteria
- **AC-12.1** OAuth connection established for external API.  
- **AC-12.2** Preview shows fetched rows and mapped fields before import.  
- **AC-12.3** Import follows same validation rules as UC-1 – UC-3.

---

# UC-13. Export Final Teams to Communication Tools
**Primary Actor:** Organizer  
**Related FRs:** FR-16  
**Goal:** Push team info to Slack or email lists.

## Acceptance Criteria
- **AC-13.1** Organizer selects target service (Slack, Email, CSV).  
- **AC-13.2** System sends team details successfully and returns status per team.  
- **AC-13.3** Failures logged with error code and timestamp.

---

# UC-14. Access Responsive Web Interface
**Primary Actor:** Organizer / Participant  
**Related FRs:** FR-12, FR-14  
**Goal:** Provide cross-device usability and participant dashboard.

## Acceptance Criteria
- **AC-14.1** UI renders correctly on ≥ 3 breakpoints (≥ 1024, 768, 480 px).  
- **AC-14.2** Participants can view assigned team and event details.  
- **AC-14.3** Accessibility meets WCAG AA (contrast ≥ 4.5:1).  
- **AC-14.4** Navigation completes common task flows within ≤ 3 clicks.

---

# UC-15. Edit Participant Record
**Primary Actor:** Organizer  
**Related FRs:** FR-2, FR-9  
**Goal:** Update participant details to keep records accurate.

## Main Flow
1. Organizer opens a participant’s detail view.  
2. Organizer edits allowed fields (name, skills, motivation, contact info).  
3. System validates inputs (e.g., email format, skill tags).  
4. Organizer saves changes; system persists and confirms update.

## Alternate Flows
- **A1:** Validation error → field-level message shown.  
- **A2:** Concurrency conflict → `EDIT_CONFLICT` prompt to reload latest version.

## Acceptance Criteria
- **AC-15.1** Editable fields limited to non-derived attributes (no primary key changes).  
- **AC-15.2** Email uniqueness enforced across dataset.  
- **AC-15.3** Changes logged with user ID, timestamp, and diff summary.  
- **AC-15.4** Updates visible in search within ≤ 1 s after save.  
- **AC-15.5** Unauthorized roles receive HTTP 403.

---

# Hackathon managment

# UC-16. Create & Configure Hackathon
**Primary Actor:** Organizer  
**Related FRs:** FR-1, FR-2, FR-4, FR-5, FR-6, FR-7, FR-8, FR-12, FR-14, FR-15, FR-16, FR-17  
**Goal:** Create a new hackathon event with dates, configuration, and questionnaire so that participants and teams can be correctly scoped to the event.

## Main Flow
1. Organizer opens the "Create Hackathon" form.  
2. Organizer enters event details (name, description, location, start date, end date).  
3. Organizer configures options (requireApproval, allowTeamCreation, bannerUrl).  
4. Organizer optionally defines a questionnaire (questions, types, options).  
5. Organizer submits the form.  
6. System validates all fields, dates, and the questionnaire JSON structure.  
7. System creates a Hackathon with status **DRAFT**, generates a unique slug, and stores timestamps.  
8. System returns Hackathon details (id, slug, status, configuration).

## Alternate Flows
- **A1:** Validation error (dates, structure, missing fields) → system returns field-level messages; no DB changes executed.  
- **A2:** Slug collision due to similar event name → system automatically applies a numeric suffix (`-2`, `-3`, etc.).  
- **A3:** Database insert failure → system rolls back transaction and returns `HAC_DB_FAIL`.

## Acceptance Criteria
- **AC-16.1** Hackathon is stored with fields: name, slug, description, location, dates, status, options, questionnaire (jsonb).  
- **AC-16.2** Status initializes as **DRAFT**; invalid transitions (e.g., FINISHED with future endDate) are rejected.  
- **AC-16.3** Questionnaire must be either `null` or a valid JSON object containing a `questions[]` array; invalid structures produce validation errors.  
- **AC-16.4** API exposes endpoints to create, update, list, get-by-id, get-by-slug, and delete hackathons.  
- **AC-16.5** Unit tests cover valid create/update flows, date validation errors, questionnaire validation errors, and invalid status transitions.



# UC-17. Create or Edit Questionnaire
**Primary Actor:** Organizer  
**Related FRs:** FR-18, FR-17  
**Goal:** Allow the organizer to create, configure, and edit the questionnaire used for participant data collection.

## Main Flow
1. Organizer opens Questionnaire Editor for a selected hackathon.
2. Organizer adds, removes, or edits questions (text, multiple-choice, scale, dropdown).
3. Organizer sets required/optional flags.
4. Organizer saves changes.
5. System validates the JSON structure and updates the questionnaire.

## Alternate Flows
- A1: Invalid question structure → field-level errors.
- A2: Questionnaire locked due to event state → return `QNR_LOCKED`.
- A3: Concurrent edit → `EDIT_CONFLICT`.

## Acceptance Criteria
- **AC-17.1** Questionnaire stored as valid JSON (`questions[]`, types, options).
- **AC-17.2** Editor prevents saving invalid structures.
- **AC-17.3** Save operation versioned (timestamp + editor ID).
- **AC-17.4** Questionnaire can only be edited when hackathon status = DRAFT.
- **AC-17.5** All changes logged in audit trail.

---

# UC-18. Submit Questionnaire Answers
**Primary Actor:** Participant  
**Related FRs:** FR-19  
**Goal:** Participant fills and submits their questionnaire, enabling the system to use their data for matching.

## Main Flow
1. Participant opens the questionnaire for their hackathon.
2. Participant fills out all required fields.
3. Participant submits the form.
4. System validates inputs.
5. System stores answers linked to participant + hackathon.

## Alternate Flows
- A1: Required field missing → inline validation.
- A2: Questionnaire not yet published → `QNR_NOT_AVAILABLE`.
- A3: Participant tries to resubmit → system shows existing answers.

## Acceptance Criteria
- **AC-18.1** Submission validates required questions.
- **AC-18.2** User can save draft + submit final.
- **AC-18.3** Data stored under participant + hackathon.
- **AC-18.4** System prevents multiple final submissions.
- **AC-18.5** Submission appears in organizer’s participant detail page.

---

# UC-19. View & Manage Team Profile
**Primary Actor:** Organizer  
**Related FRs:** FR-20, FR-4, FR-5, FR-6  
**Goal:** Organizer reviews detailed team information and refines team composition manually.

## Main Flow
1. Organizer opens a team profile.
2. System displays:
   - Member list
   - Skills summary
   - Motivation summary
   - TeamScore (Skills %, Motivation %, Total)
3. Organizer optionally reassigns participants.
4. System updates TeamScore live.
5. Organizer saves changes as a snapshot.

## Alternate Flows
- A1: Team not found → `TEAM_NOT_FOUND`.
- A2: Invalid reassignment → blocked with message.
- A3: Concurrent update → reload prompt.

## Acceptance Criteria
- **AC-19.1** Team profile shows member list + aggregates (skill counts, motivation dist).
- **AC-19.2** Movement between teams updates scores within 1 second.
- **AC-19.3** Snapshot saved with ID, timestamp, and comparison metadata.
- **AC-19.4** Unauthorized user → 403.
- **AC-19.5** All changes appear in audit logs.

---

# UC-20. View Audit Trail
**Primary Actor:** Admin / Organizer  
**Related FRs:** FR-21, FR-9, FR-3, FR-11  
**Goal:** View logs of key operations (participant edits, deletions, team changes).

## Main Flow
1. User opens the Audit Log page.
2. System displays entries with:
   - actorId
   - timestamp
   - entity type (participant, team, questionnaire, hackathon)
   - action (UPDATE, DELETE, CREATE)
   - diff summary or payload summary
3. User filters by operation type/date/entity.

## Alternate Flows
- A1: No permission → 403.
- A2: Log retrieval failure → `LOG_FETCH_FAIL`.

## Acceptance Criteria
- **AC-20.1** Logs stored with timestamp precision ≤ 1 second.
- **AC-20.2** Each entry includes actor ID and hashed participant email when relevant.
- **AC-20.3** Filters: actor, entity, date range, type.
- **AC-20.4** Export available as CSV.
- **AC-20.5** Sensitive data masked in logs (email → hash).

---
