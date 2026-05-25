---
name: professor-researcher
description: Use this skill to do a thorough research deep-dive on one professor. Run after professor-scraper has produced a faculty list. Produces a professor profile Anushka uses to decide whether to reach out.
version: 1.0.0
author: Anushka Nitin
---

## Purpose

Takes one professor from the faculty list and builds a comprehensive research profile: what they study, what they have published recently, what their lab is working on right now, whether they take undergrad researchers, and specifically what connects to Anushka's interests. The profile is what Anushka reads before deciding whether to email someone.

This skill is the heart of the pipeline. The quality of Anushka's outreach depends entirely on the quality of this research.

## When to Use

- You have a professor's name from a faculty list in `data/professors/`
- You want to decide whether a professor is worth reaching out to
- You want specific hooks for an outreach email (not generic flattery)

## Prerequisites

- [ ] `anushka/profile.md` exists and is up to date
- [ ] A faculty list exists in `data/professors/[department]-faculty.md` (run professor-scraper first)
- [ ] You know which professor to research (name + department)

## Checklist

1. **Read** `anushka/profile.md` — keep her interests and goals in mind throughout
2. **Read** the professor's entry from the relevant faculty file in `data/professors/`
3. **Fetch** the professor's lab or personal page (URL from faculty list)
4. **Search** for the professor's recent publications (last 3 years)
   - Use: `[Professor Name] [University] neuroscience publications 2022 2023 2024`
   - Look for: Google Scholar, PubMed, lab page publication list
5. **Read** at least 3 paper abstracts — note the key findings and methods used
6. **Search** for any open positions or lab opportunities
   - Use: `[Professor Name] UIC lab undergraduate research opportunities`
   - Check: lab website "Join Us" or "Opportunities" page
7. **Search** for recent news, grants, or awards
   - Use: `[Professor Name] UIC grant award 2023 2024 2025`
8. **Assess fit** — evaluate how Anushka's interests align with this professor's work
   - Strong fit: 3/3 interest areas overlap
   - Moderate fit: 1–2 interest areas overlap
   - Low fit: tangential or no overlap (still document — it may become relevant later)
9. **Write** the profile to `data/professors/[firstname-lastname]-profile.md`
10. **Report** a one-paragraph summary with a recommendation: reach out now / reach out later / skip

## Expected Output

A markdown file at `data/professors/[firstname-lastname]-profile.md`:

```markdown
# Professor [Full Name] — Research Profile
Department: [Department], UIC
Researched by: Anushka Nitin
Date: [date]
Fit assessment: Strong / Moderate / Low

---

## At a Glance
[2–3 sentence plain English summary of what this professor does and why it matters]

## Current Research Focus
[What is their lab working on right now? What questions are they trying to answer?]

## Recent Publications (last 3 years)
- [Year] "[Paper Title]" — [Journal] — [1 sentence on what this paper found]
- [Year] "[Paper Title]" — [Journal] — [1 sentence on what this paper found]
- [Year] "[Paper Title]" — [Journal] — [1 sentence on what this paper found]

## Methods and Tools They Use
[What techniques, equipment, or computational methods does this lab use?]

## Undergraduate Opportunities
[Is there evidence they take undergrads? Open positions listed? Lab size?]

## Connection to Anushka's Interests
[Specifically how does their work connect to neural engineering / BCI / computational neuroscience?]

## Conversation Hooks
These are specific things Anushka can mention in an email to show she has done her homework:
- Hook 1: [specific paper finding, question, or method]
- Hook 2: [recent grant or project]
- Hook 3: [open question in their research Anushka could contribute to]

## Recommendation
**[Reach out now / Reach out later / Skip]**
Reason: [1–2 sentences explaining the recommendation]

## Sources
- [URL]
- [URL]
```

## Example

**Anushka types:**
```
/professor-researcher
```

**Claude asks:**
```
Which professor would you like to research? 
(I will check data/professors/ for their faculty entry)
```

**Anushka says:**
```
Dr. Konrad Kording, Biomedical Engineering
```

**Claude:**
1. Reads anushka/profile.md
2. Reads Dr. Kording's entry from data/professors/bme-faculty.md
3. Fetches his lab website
4. Searches for recent publications
5. Reads 3+ paper abstracts
6. Checks for undergraduate opportunities
7. Writes data/professors/konrad-kording-profile.md
8. Reports: "Strong fit. Dr. Kording's lab works on computational models of neural circuits and motor control — directly overlapping with Anushka's BCI interest. His lab has previously taken undergrads. I recommend reaching out now."

## Quality Bar

A good profile answers these questions without Anushka having to search further:
- What would I learn in this lab?
- What would I contribute?
- What specific question does this professor care about that I also care about?
- Why would they want to talk to me?

If any of these are unanswered, the research is incomplete — keep looking.
