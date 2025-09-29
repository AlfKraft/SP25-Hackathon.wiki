# Use Cases

## UC-1 Upload Participant Data

**Actor**: Hackathon organizer

**Scope**: Hackathon team-formation web app

**Level**: User goal

**Related FRs**: FR-1, FR-2 (search visibility after import), FR-9 (secure storage), FR-15 (if integration used)

**Story:**

The organizer navigates to Participants → Upload, selects a CSV/Excel exported from registration, and uploads it. The system validates headers and required fields, shows any errors/warnings, and (if needed) lets the organizer map columns (e.g., “MotivationToStartup” → entrepreneurial_motivation). After confirmation, valid rows are imported; a summary shows imported/updated/skipped counts. The organizer can immediately search and filter the list to spot-check entries.

**Iteration 1 Acceptance (DoD) – concise:**

Valid CSV/XLSX imports with a summary (imported/updated/skipped).

Basic header validation and required-field checks.

Field mapping for unknown/mismatched headers.

Imported data appears in Participants with search + filter.

Data stored per FR-9 (at-rest encryption or secured store configured).

## UC-2 Automatic Team Formation

**Actor**: Hackathon organizer

**Scope**: Hackathon team-formation web app

**Level**: User goal

**Related FRs**: FR-4 (auto group), FR-6 (ranked suggestions)

**Story:**

With participants loaded, the organizer opens Team Formation → Generate. They set parameters (target team size/range, motivation vs. skills weight) and run matching. The system scores and proposes team sets, showing each team’s motivation alignment and skills coverage. The organizer reviews and saves a Draft Teams configuration as the starting point for later refinement.

**Iteration 1 Acceptance (DoD) – concise:**

Parameter form (team size, basic weights).

Matching run produces a set of teams with visible motivation score and skills coverage.

Ranked/annotated suggestions view (at least one ranking dimension visible).

Save “Draft Teams” (persisted and reloadable).
