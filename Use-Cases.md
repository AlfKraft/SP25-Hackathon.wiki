# UC-1 Upload Participant Data

Primary Actor: Hackathon organizer

Scope: Hackathon team-formation web app

Level: User goal

Related FRs: FR-1, FR-2 (search after import), FR-9 (secure storage), FR-15 (integration if used)

Story:

The organizer opens Participants → Upload, selects a CSV/Excel file exported from the registration form, and starts the upload. The system validates headers and required fields, highlights any errors or warnings, and—if necessary—lets the organizer map unknown columns (e.g., MotivationToStartup → entrepreneurial_motivation). After confirmation, all valid rows are imported. A summary shows how many records were imported, updated, or skipped, and the data immediately becomes searchable and filterable.

**Iteration 1 Acceptance:**

Valid CSV/XLSX files import successfully with a summary of imported/updated/skipped records.

Header validation and required-field checks are performed.

Column-mapping is available for mismatched headers.

Imported records appear in Participants and can be searched and filtered.

Data is stored securely in line with FR-9 (e.g., at-rest encryption or equivalent protection).

# UC-2 Automatic Team Formation

Primary Actor: Hackathon organizer

Scope: Hackathon team-formation web app

Level: User goal

Related FRs: FR-4 (automatic grouping), FR-6 (ranked suggestions)

Story:

After participants are loaded, the organizer navigates to Team Formation → Generate. They configure key parameters (such as desired team size range and the weight given to motivation versus skills) and launch the matching process. The system analyzes the participant data and proposes draft teams, displaying each team’s motivation alignment and skills coverage along with ranking indicators. The organizer reviews these suggestions and saves a Draft Teams configuration to use as the base for any later manual adjustments.

**Iteration 1 Acceptance:**

Organizer can configure team-generation parameters

System produces draft teams with measurable motivation and skills coverage

Suggested teams are presented in a ranked, easy-to-compare view