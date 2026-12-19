# T-Lab timeline

Month-by-month timeline of Tyrrell Lab members, with papers, grants and milestones.

Live page: https://tyrrelllab.github.io/lab-timeline/

## Editing

All the data is in `people.json`, one person per line. Edit it right on GitHub (pencil icon) and commit; the page updates in a minute or two.

- `spans`: time in the lab, `{"role", "start": "YYYY-MM", "end": "YYYY-MM" or null for current}`. A person can have several (rotation, then PhD).
- `items`: accomplishments, `{"date": "YYYY-MM" or null, "kind": "paper" | "preprint" | "funding" | "milestone" | "award", "title", "detail", "url"}`.
- `approx: true` marks dates that are estimates and still need checking.
- Roles: Principal Investigator, Staff Scientist, Postdoc, PhD Student, MSc Student, Technician, Rotation Student, Undergraduate, High School.
