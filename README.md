# Smarter You Records templates

Reusable starter collections for the Records feature in Smarter You. Each JSON defines a collection's fields, list title, and monthly report. Template files contain no entries.

## Try a template

Download an individual JSON file. In Smarter You, open **Records → More options → Import template**, choose the file, and review the preview before importing. You can edit the new collection and its report rules after import.

| Template | What to log | What the month shows |
| --- | --- | --- |
| [Accessibility Audits](templates/accessibility-audits.records.json) | One audit session for an interface | Sessions, areas audited, and newly logged issues |
| [Account Reconciliations](templates/account-reconciliations.records.json) | One reconciliation session and its outcome | Sessions, distinct accounts, and time logged |
| [Appliance Service](templates/appliance-service.records.json) | One service visit with costs in a single currency | Visits, distinct appliances, and separate parts and labour costs |
| [Client Work Log](templates/client-work-log.records.json) | One work session with a client and the time spent | Sessions, distinct clients, and time across all logged work |
| [Clinic Operations](templates/clinic-operations.records.json) | One administrative task, such as supplies, equipment, or training | Tasks logged, areas covered, and time logged |
| [Costume Fittings](templates/costume-fittings.records.json) | One costume fitting and its adjustments | Fittings, costumes, and fitting time |
| [Design Critiques](templates/design-critiques.records.json) | One critique of a design artifact | Critiques and distinct projects reviewed |
| [Equipment Checks](templates/equipment-checks.records.json) | One routine lab or workshop equipment check | Checks logged and distinct equipment names |
| [Event Setup Log](templates/event-setup-log.records.json) | One event preparation activity | Setup entries, distinct events, and time spent |
| [Field Observations](templates/field-observations.records.json) | One observation made during a field visit | Observations and distinct sites visited |
| [Garden Harvests](templates/garden-harvests.records.json) | One crop weighed at harvest | Harvest entries, distinct crops, and kilograms harvested |
| [Grant Applications](templates/grant-applications.records.json) | One submitted funding application in a single currency | Applications and total funding requested |
| [Invoice Register](templates/invoice-register.records.json) | One issued invoice in a single currency | Invoices issued and total amount invoiced |
| [Kiln Firings](templates/kiln-firings.records.json) | One firing of a kiln load | Firings, pieces fired, and firing time |
| [Language Practice](templates/language-practice.records.json) | One language practice activity | Sessions, distinct languages, and practice time |
| [Lesson Delivery](templates/lesson-delivery.records.json) | One lesson taught to a class or group | Lessons, distinct groups, and teaching time |
| [Museum Visits](templates/museum-visits.records.json) | One visit and a highlight worth remembering | Visits and distinct venues |
| [Parts Receipts](templates/parts-receipts.records.json) | One received part line with accepted and rejected units | Receipt lines and separate accepted and rejected totals |
| [Photo Shoots](templates/photo-shoots.records.json) | One photography session | Shoots, shooting time, and selected images |
| [Practice Sessions](templates/practice-sessions.records.json) | One focused practice session for a skill | Sessions, skills practiced, and practice time |
| [Professional Learning](templates/professional-learning.records.json) | One completed learning activity | Activities, logged learning time, and credits entered |
| [Project Decisions](templates/project-decisions.records.json) | One design or engineering decision, with a rationale | Decision entries and distinct projects |
| [Reading Sessions](templates/reading-sessions.records.json) | One reading session, with pages read during that session | Sessions, distinct titles, pages, and reading time |
| [Recipe Trials](templates/recipe-trials.records.json) | One trial of a dish and the changes to try next | Trials and distinct dishes tested |
| [Release Checks](templates/release-checks.records.json) | One software verification run, with its result | Checks logged and distinct releases |
| [Repair Jobs](templates/repair-jobs.records.json) | One repair job or service visit | Jobs logged, distinct assets, and labour time |
| [Restore Drills](templates/restore-drills.records.json) | One recovery exercise on a test dataset | Drills, distinct datasets, and observed recovery time |
| [Saved Links](templates/saved-links.records.json) | One resource worth revisiting | Links logged and categories used |
| [Spending Log](templates/spending-log.records.json) | One expense, using the same currency throughout the collection | Expenses logged and their total in that currency |
| [Teaching Labs](templates/teaching-labs.records.json) | One practical class with an attendance count | Classes, seat-attendances, and delivery time |
| [Test Sessions](templates/test-sessions.records.json) | One exploratory software testing session | Sessions, distinct areas, and test time |
| [Tool Loans](templates/tool-loans.records.json) | One tool lent to a borrower | Loans made and distinct tools lent |
| [Training Runs](templates/training-runs.records.json) | One completed run | Runs, kilometres, and time logged |
| [Tutoring Sessions](templates/tutoring-sessions.records.json) | One tutoring session and the topic to revisit | Sessions, distinct learner aliases, and teaching time |
| [Vehicle Mileage](templates/vehicle-mileage.records.json) | One completed journey | Journeys and kilometres logged |
| [Volunteer Shifts](templates/volunteer-shifts.records.json) | One shift for a program or organization | Shifts, distinct programs, and time logged |
| [Workshop Production](templates/workshop-production.records.json) | One completed batch of finished goods | Batches and finished units recorded |

Reports use each entry's built-in date. Counts include all entries in the selected month. Distinct counts work best when you enter each name consistently. Clinic Operations is for administrative work and should contain no patient details.

## Add a template

Build a collection in Records and use **Export template**. Put the exported JSON under `templates/` and add its name, author, version, and relative path to [manifest.json](manifest.json). Preview and import the file in the app before submitting it. Submit the definition only.

Text and number fields may include an optional `placeholder`, for example `"placeholder": "e.g. 24"`. The hint is shown while the field is empty. It is never saved as the answer and does not satisfy a required field.

Catalog entries can also include a short `summary` and a relative `cover` path to a JPEG, PNG or WebP image. The starter artwork is original AI-generated photography.

Fields can override their type icon with a stable name, for example `"icon": "book"`, `"icon": "location"`, or `"icon": "currency"`. To see the available symbols, edit a field and open its icon picker. Omit the key to use the field type’s default icon.

Community templates opens this repository's catalog on Android. While the repository is private, download an individual file while signed in to import it manually. A development build can preview an authenticated snapshot on the test device.
