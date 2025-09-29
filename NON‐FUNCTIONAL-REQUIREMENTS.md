# Participant Data Management

NFR-1 (Must-have) – As a hackathon organizer, I want to upload a participant database with up to 500 participants and have it processed within 10 seconds, so that the system can process registrations without manual re-entry.
Measurement: Uploading a 500-row CSV-file, the hosted solution completes processing and displays a confirmation in less than 10 seconds.

NFR-2 (Must-have) - As a hackathon organiser, I want to complete the entire team formation process (upload, team parameter setting, draft teams saved) in under 15 minutes, without any outside help.
Measurement: 2 out of 3 test users, who have not interacted with the system before complete the team formation process in under 15 minutes.

NFR-3 (Should-have) - As a hackathon organiser, I want the web app to function on the latest stable releases of Chrome and Firefox, so that I can use my preffered browser.
Measurement: Automated cypress tests for UC-1 and UC-2 pass on both Chrome and Firefox.

NFR-4 (Could-have) - As a hackathon organiser with visual impairments, I want the interface to still be usable, so that I can navigate it using screen readers.
Measurement: Lighthouse gives a accessibility score of at least 80.

NFR-5 (Should-have) - As a platform administrator, I want the system to handle up to 3 concurrent hackathon organisers uploading participant data simultaneously without having the system slow down more than 100%.
Measurement: Load testing with 3 concurrent users, a 500 line CSV-file is processed in an average of less than 20 seconds.

NFR-6 (Should-have) - As a hackathon organiser, I want filtering of hackathon participants to feel snappy and fast.
Measurement: Filtering up to 500 participants takes less than 2 seconds.

NFR-7 (Could-have) - As a hackathon organiser, I want my login session to remain active for at least 30 minutes of inactivity, so that I don't lose my work if I step away temporarily.
Measurement: Leaving the page open for 30 minutes and then continuing use works.

Initial architecture:

Frontend: React
Backend: Spring
