# Professor Data

This folder stores everything produced by the research pipeline.

## File naming convention

| Type | Filename | Produced by |
|------|----------|-------------|
| Faculty list | `[department]-faculty.md` | professor-scraper skill |
| Professor profile | `[firstname-lastname]-profile.md` | professor-researcher skill |
| Email draft | `[firstname-lastname]-email-draft.md` | email-drafter skill |

## Examples
- `neuroscience-faculty.md` — all UIC Neuroscience professors
- `bme-faculty.md` — all UIC BME professors
- `jane-smith-profile.md` — deep research profile on Dr. Jane Smith
- `jane-smith-email-draft.md` — outreach email draft for Dr. Jane Smith

## Workflow order
1. Run `professor-scraper` → creates faculty list
2. Run `professor-researcher` on one professor → creates profile
3. Run `email-drafter` → creates email draft
4. Anushka reviews, edits, and sends

## Do not delete files
Every file in this folder is part of Anushka's research record. 
Even if an email was rejected or a professor was not a fit, 
keep the files. They are a log of the work done.
