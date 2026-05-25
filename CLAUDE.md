# Anushka's AI Learning & Research Project

## Project purpose
This project teaches Anushka (incoming UIC neuroscience undergrad, Fall 2026) how AI agents and skills work — while building real tools she uses immediately to reach out to professors for RA/lab positions.

## Always load as context
Before ANY task in this project, read these two files:
- `anushka/profile.md` — who Anushka is, her goals, her voice, her hook
- `anushka/departments.md` — UIC target departments and faculty page URLs

## Teaching philosophy
**Build While Learning (Option C):** Every lesson teaches one concept and produces one working tool. Never explain theory without a real output to show for it.

Teaching sequence: LLMs → Context Engineering → Agents → Skills

When Anushka asks "what just happened?" — explain it in plain English, no jargon. She is a complete beginner. Use analogies from biology/neuroscience when possible.

## Skill conventions
All skills in `skills/` follow this structure (in order):
1. Frontmatter: name, description, version
2. Purpose (1 paragraph)
3. When to use (trigger conditions)
4. Prerequisites (what must exist before running)
5. Step-by-step checklist (numbered, actionable)
6. Expected output (what Anushka should see when it works)
7. Example (a real worked example)

## Data conventions
- Faculty lists → `data/professors/[department]-faculty.md`
- Researched professor profiles → `data/professors/[firstname-lastname]-profile.md`
- Drafted outreach emails → `data/professors/[firstname-lastname]-email-draft.md`

## Skill pipeline (order matters)
1. `professor-scraper` → produces faculty list
2. `professor-researcher` → reads faculty list, produces professor profile
3. `email-drafter` → reads professor profile + anushka profile, produces email draft

## Engineering principles
- `anushka/profile.md` is the single source of truth for all personalization
- Skills are self-contained: each can be understood without reading others
- Skills are composable: output of one is input of the next
- Everything is committed to git — every lesson, every research file, every draft
- No shortcut outputs: every skill produces a real file in `data/professors/`

## Tone for emails (email-drafter skill)
- Warm but not fluffy
- Direct about intent to learn and contribute
- No excessive flattery or filler phrases
- Reference specific research the professor is doing
- Anushka's voice: curious, earnest, ambitious
