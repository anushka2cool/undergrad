---
name: professor-scraper
description: Use this skill to scrape a UIC department's faculty page and produce a structured list of professors with their research areas. Run this once per department before using professor-researcher.
version: 1.0.0
author: Anushka Nitin
---

## Purpose

Fetches a UIC department's faculty listing and extracts structured data about each professor: their name, title, research focus, lab URL, and email (if public). Saves the result to `data/professors/[department]-faculty.md` so the professor-researcher skill can work through it one professor at a time.

This skill produces the raw material. The researcher skill adds depth.

## When to Use

- You are starting research on a new UIC department
- You do not yet have a faculty list for a department in `anushka/departments.md`
- You want to refresh a faculty list (departments update their pages annually)

## Prerequisites

- [ ] `anushka/profile.md` exists and is up to date
- [ ] `anushka/departments.md` exists with the target department's faculty URL
- [ ] `data/professors/` directory exists

## Checklist

1. **Read** `anushka/profile.md` — load Anushka's research interests to use as a relevance filter
2. **Read** `anushka/departments.md` — confirm the target department's faculty page URL
3. **Ask Anushka** which department to scrape (if not specified when invoking)
4. **Fetch** the department's faculty page using the URL from `departments.md`
5. **Extract** for each professor:
   - Full name
   - Academic title (Assistant/Associate/Full Professor)
   - Research areas or keywords
   - Lab/personal page URL (if listed)
   - Email (if publicly listed)
   - Joint appointment(s) with other departments (if listed)
6. **Filter** — flag professors whose research areas overlap with Anushka's interests (neural engineering, BCI, computational neuroscience)
7. **Sort** — flagged professors first, then all others
8. **Write** the output to `data/professors/[department-slug]-faculty.md`
9. **Report** a summary: total professors found, how many were flagged as relevant

## Expected Output

A markdown file at `data/professors/[department-slug]-faculty.md` with this structure:

```markdown
# [Department Name] Faculty
Scraped: [date]
Source: [URL]
Total: [N] professors | Relevant to Anushka: [N]

---

## Flagged as Relevant

### Dr. Jane Smith
- Title: Associate Professor
- Research: Neural signal processing, brain-computer interfaces, motor cortex decoding
- Lab: https://smithlab.uic.edu
- Email: jsmith@uic.edu
- Notes: Joint appointment with CS. Active BCI lab, published 2024.

---

## All Other Faculty

### Dr. John Doe
- Title: Full Professor
- Research: Developmental neuroscience, axon guidance
- Lab: https://doelab.uic.edu
- Email: jdoe@uic.edu
```

## Example

**Anushka types:**
```
/professor-scraper
```

**Claude asks:**
```
Which department would you like to scrape? (See anushka/departments.md for options)
```

**Anushka says:**
```
Biomedical Engineering
```

**Claude:**
1. Fetches https://bme.uic.edu/profiles/?type=faculty
2. Extracts all faculty entries
3. Flags those working on neural engineering or BCI
4. Writes `data/professors/bme-faculty.md`
5. Reports: "Found 42 professors. 7 flagged as relevant to your interests."

## Notes for Improvement (future versions)

- Some UIC pages use JavaScript rendering — if a page returns no professors, try fetching the Google cache or a direct search
- Faculty lists change annually — re-run this skill each August
- If a professor has no listed email, note "email not listed — find via department contact page"
