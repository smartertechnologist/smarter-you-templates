# Smarter You Records templates

Reusable starter collections for the Records feature in Smarter You. Each JSON defines a collection's fields, list title, and monthly report. Template files contain no entries.

## Try a template

Download an individual JSON file. In Smarter You, open **Records → More options → Import template**, choose the file, and review the preview before importing. You can edit the new collection and its report rules after import.

| Template | What to log | What the month shows |
| --- | --- | --- |
| [Client Work Log](templates/client-work-log.records.json) | One work session with a client and the time spent | Sessions, distinct clients, and time across all logged work |
| [Clinic Operations](templates/clinic-operations.records.json) | One administrative task, such as supplies, equipment, or training | Tasks logged, areas covered, and time logged |
| [Equipment Checks](templates/equipment-checks.records.json) | One routine lab or workshop equipment check | Checks logged and distinct equipment names |
| [Event Setup Log](templates/event-setup-log.records.json) | One event preparation activity | Setup entries, distinct events, and time spent |
| [Project Decisions](templates/project-decisions.records.json) | One design or engineering decision, with a rationale | Decision entries and distinct projects |
| [Reading Sessions](templates/reading-sessions.records.json) | One reading session, with pages read during that session | Sessions, distinct titles, pages, and reading time |
| [Release Checks](templates/release-checks.records.json) | One software verification run, with its result | Checks logged and distinct releases |
| [Saved Links](templates/saved-links.records.json) | One resource worth revisiting | Links logged and categories used |
| [Spending Log](templates/spending-log.records.json) | One expense, using the same currency throughout the collection | Expenses logged and their total in that currency |
| [Volunteer Shifts](templates/volunteer-shifts.records.json) | One shift for a program or organization | Shifts, distinct programs, and time logged |

Reports use each entry's built-in date. Counts include all entries in the selected month. Distinct counts work best when you enter each name consistently. Clinic Operations is for administrative work and should contain no patient details.

## Add a template

Build a collection in Records and use **Export template**. Put the exported JSON under `templates/` and add its name, author, version, and relative path to [manifest.json](manifest.json). Preview and import the file in the app before submitting it. Submit the definition only.

This private draft can be tested by downloading individual files while signed in. The in-app **Community templates** browser requires a publicly accessible GitHub Raw manifest URL.
