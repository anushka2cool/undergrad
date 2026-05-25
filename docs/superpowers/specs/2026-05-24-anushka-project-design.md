# Anushka's AI Learning & Research Project — Design Spec
**Date:** 2026-05-24  
**Author:** Nitin (dad) + Claude  
**Status:** Approved

---

## 1. Problem Statement

Anushka is an incoming undergrad at UIC (Fall 2026), majoring in neuroscience with deep interest in neural engineering, brain-computer interfaces, and computational neuroscience. She has no prior coding or AI experience. She wants to:

1. **Learn** how AI agents and skills work from first principles
2. **Build** tools that help her reach out to professors for RA/lab shadowing/connections
3. **Execute** a summer outreach campaign (May–August 2026) before her first semester

---

## 2. Design Philosophy: Option C — Build While Learning

Every lesson produces a working tool. Every tool teaches a concept. Theory and practice are never separated.

| Week | Concept Taught | Tool Built |
|------|---------------|-----------|
| 1 | What is an LLM | Hello World agent |
| 2 | What is context engineering | Professor Scraper |
| 3 | What are agents | Professor Researcher |
| 4 | What are skills | Email Drafter |
| 5+ | Iteration | Full workflow running |

---

## 3. Architecture

### Directory Structure

```
DemoSkills/
├── CLAUDE.md                         ← Project instructions for Claude Code
├── anushka/
│   ├── profile.md                    ← Single source of truth: who Anushka is
│   └── departments.md                ← UIC target departments + faculty URLs
├── lessons/
│   ├── 01-what-is-an-llm.md
│   ├── 02-context-engineering.md
│   ├── 03-what-are-agents.md
│   └── 04-what-are-skills.md
├── skills/
│   ├── professor-scraper.md          ← Skill: list all UIC faculty by department
│   ├── professor-researcher.md       ← Skill: deep research one professor
│   └── email-drafter.md             ← Skill: draft outreach email
├── data/
│   └── professors/                   ← All scraped + researched data lives here
├── workflow/
│   └── summer-2026-roadmap.md        ← Month-by-month action plan
└── docs/
    └── superpowers/
        └── specs/                    ← Design documents
```

### Key Engineering Decisions

**Profile as shared config:** `anushka/profile.md` is read by every skill. Updating her profile automatically updates all personalization everywhere.

**Skills are composable:**
- `professor-researcher` reads output from `professor-scraper`
- `email-drafter` reads output from `professor-researcher`
- Each skill has clear input/output contracts

**Data naming convention:**
- Faculty lists → `data/professors/[department]-faculty.md`
- Professor profiles → `data/professors/[firstname-lastname]-profile.md`
- Email drafts → `data/professors/[firstname-lastname]-email-draft.md`

**Skill file standard:**
Every skill file has these sections in order:
1. Frontmatter (name, description, version)
2. Purpose
3. When to use
4. Prerequisites
5. Step-by-step checklist
6. Expected output
7. Example

---

## 4. Skill Specifications

### Professor Scraper
- **Input:** Department name from `anushka/departments.md`
- **Action:** Fetch faculty page, extract names + titles + research areas + URLs
- **Output:** `data/professors/[department]-faculty.md`
- **Teaches:** Web agents, structured data extraction

### Professor Researcher
- **Input:** Professor name + their faculty entry
- **Action:** Search recent papers, grants, lab focus, student opportunities
- **Output:** `data/professors/[name]-profile.md`
- **Teaches:** Context engineering, multi-source synthesis

### Email Drafter
- **Input:** Professor profile + Anushka's profile
- **Action:** Draft warm, direct, authentic outreach email
- **Output:** `data/professors/[name]-email-draft.md`
- **Tone:** Warm but not fluffy. Direct intent to learn and contribute. No flattery.
- **Teaches:** Prompt design, persona-aware generation

---

## 5. Summer 2026 Roadmap

See `workflow/summer-2026-roadmap.md` for the detailed week-by-week plan.

Target: 40+ professors researched, 20+ emails sent by August 2026.

---

## 6. Success Criteria

- Anushka can explain what an LLM, agent, and skill are in her own words
- She can run the full pipeline herself: scrape → research → email
- She has at least one professor meeting or lab visit scheduled before Fall 2026
- The project structure supports adding new skills without any rework

---

## 7. Future Capabilities (not in scope now)

- Follow-up email tracker
- Professor connection status dashboard
- Automated literature review skill (for when she's in classes)
- Grant/fellowship finder skill
- Conference talk summarizer skill
