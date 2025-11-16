# 1. Performance & Scalability

NFR-1 (Must-have) – Uploading and processing a 500-row CSV must complete within 10 seconds.  
Measurement: The hosted solution processes a 500-row file and displays confirmation in <10s.

NFR-5 (Should-have) – The system handles up to 3 concurrent organizers uploading 500-row CSV files, with processing time not exceeding 20 seconds.  
Measurement: Load test with 3 parallel uploads averages <20s processing time.

NFR-6 (Should-have) – Filtering up to 500 participants must complete in under 2 seconds.  
Measurement: Dynamic filtering response time <2s in UI for 500 participants.

# 2. Usability & User Experience

NFR-2 (Must-have) – A new organizer must be able to complete the full team formation workflow within 15 minutes without assistance.  
Measurement: 2/3 untrained testers complete upload → configuration → draft teams in <15 minutes.

NFR-4 (Could-have) – The interface must remain usable for organizers with visual impairments, supporting screen readers.  
Measurement: Lighthouse accessibility score ≥80.

NFR-7 (Could-have) – User login session must remain active after 30 minutes of inactivity.  
Measurement: User resumes activity after 30 minutes without re-authentication.

# 3. Compatibility & Cross-Browser Support

NFR-3 (Should-have) – The web app must work on latest stable Chrome and Firefox releases.  
Measurement: Automated Cypress tests for UC-1 and UC-2 pass on Chrome & Firefox.

