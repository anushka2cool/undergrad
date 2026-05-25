# Lesson 4: What Are Skills?

**Concept:** Reusable instructions that tell an agent how to do a specific job  
**Paired skill:** Email Drafter — you will build your first skill from scratch  
**Time:** 40–60 minutes

---

## The Simple Version

A skill is a markdown file that contains instructions for an agent — telling it exactly how to approach a specific task.

Think of a skill as a **recipe**. The recipe does not cook the food. The recipe tells the chef (agent) what ingredients to gather, in what order to combine them, at what temperature, for how long, and what the finished dish should look like.

Without the recipe, the chef might produce something edible. With a good recipe, the chef produces something excellent — every single time.

---

## Why Skills Exist

Without skills, every time you ask an agent to do something complex, you have to re-explain everything:
- Who you are
- What the task is
- What format the output should be in
- What to avoid
- What success looks like

This is exhausting and error-prone. You will forget things. The agent will make different choices each time.

A skill encodes all of that knowledge once. Then you invoke it with a single command.

---

## Anatomy of a Skill

Every skill in this project has the same structure. This is not arbitrary — consistency makes skills easier to read, write, debug, and improve.

```markdown
---
name: skill-name
description: one line — when should this skill be used?
version: 1.0.0
---

## Purpose
What this skill does and why it exists.

## When to Use
Trigger conditions — what situation calls for this skill?

## Prerequisites
What must exist or be ready before this skill runs?

## Checklist
1. Step one
2. Step two
3. Step three (numbered and actionable)

## Expected Output
What should Anushka see when this skill runs successfully?

## Example
A concrete worked example showing real inputs and outputs.
```

---

## Skills vs Prompts: What's the Difference?

| Prompt | Skill |
|--------|-------|
| One-off instruction | Reusable template |
| You write it every time | Written once, invoked many times |
| Easy to forget details | All details encoded |
| Hard to improve | Version-controlled, improvable |
| Personal | Shareable |

A good skill is a prompt you spent time crafting — tested, refined, and saved for future use.

---

## Skills Are Composable

The skills in this project are designed to chain together:

```
professor-scraper → creates faculty list
        ↓
professor-researcher → reads faculty list, creates professor profile
        ↓
email-drafter → reads professor profile + anushka profile, creates email
```

The output of one skill is the input of the next. This is called a **pipeline**.

Pipelines are powerful because you can:
- Run any part independently
- Improve one stage without touching the others
- Add new stages (follow-up tracker, meeting prep skill, etc.)

---

## How Skills Get Invoked

In Claude Code, you invoke a skill by typing:
```
/skill-name
```

Claude Code reads the skill file, loads it as context, and then follows the checklist exactly.

The skill is not a command the computer runs. It is a set of instructions the agent reads and then carries out using its own reasoning and tools.

---

## Your First Skill: Reading One That Exists

Open `skills/professor-scraper.md` and read it carefully.

Answer these questions:
1. What is the very first step in the checklist?
2. What file does this skill produce?
3. Where does it get information about which departments to target?
4. What does "Expected Output" look like?

---

## Building Your Own: The Email Drafter

After completing this lesson, your task is to look at `skills/email-drafter.md` and:
1. Read it fully
2. Run it for one professor from your research list
3. Read the draft it produces
4. Edit it in your own voice — make it sound like you, not like Claude

The skill is a starting point. Your judgment and your voice make it real.

---

## The Bigger Picture: You Are Building a Toolkit

Each skill you create is a tool you own forever.

As you go through undergrad and eventually graduate school, you will add more skills:
- Literature review skill (summarizes 20 papers in 10 minutes)
- Grant finder skill (searches for fellowships you qualify for)
- Lab meeting prep skill (structures your weekly updates)
- Data analysis skill (runs statistical tests on your experimental data)

This project is not just about reaching professors this summer. It is the foundation of a research toolkit you will use for the rest of your academic career.

---

## What You Just Learned

A skill is:
- A **recipe** for the agent (not code, just instructions)
- **Reusable** — write once, invoke many times
- **Composable** — output feeds into the next skill
- **Improvable** — version controlled, always getting better
- **Yours** — a toolkit that grows with you

---

## Now Build Something

You have learned:
1. What an LLM is
2. How context engineering works
3. What agents are
4. What skills are

You are ready to run the full pipeline.

Open the workflow roadmap at `workflow/summer-2026-roadmap.md` and pick your first department to scrape.

*You are no longer a student. You are a builder.*
