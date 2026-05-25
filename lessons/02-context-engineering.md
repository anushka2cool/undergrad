# Lesson 2: Context Engineering

**Concept:** Shaping what the model knows before it responds  
**Paired skill:** Professor Scraper — you will see context engineering make it work  
**Time:** 30–40 minutes

---

## The Core Idea

An LLM can only respond based on what it can "see" right now — what is in its **context window**.

Context is everything the model has access to at the moment it generates a response:
- What you typed
- Any instructions given to it (system prompt)
- The conversation history
- Any files or documents you provided

**Context engineering** is the skill of deliberately shaping that context so the model produces exactly what you need.

---

## The Working Memory Analogy

Your brain has working memory — the mental scratchpad you use to hold information while you think. It is limited. If someone gives you 20 things to remember simultaneously, you lose track.

An LLM's context window is the same thing. It has a limit (measured in tokens). Everything outside that window, the model cannot see or use.

The difference: you can strategically choose what goes into that window.

---

## The Four Layers of Context

Think of context like layers of a microscope:

### Layer 1: System Prompt
Instructions given to the model before the conversation starts. It sets the model's role, rules, and defaults.

Example:
```
You are a research assistant helping Anushka, an incoming UIC neuroscience undergrad 
interested in brain-computer interfaces. Always explain things in plain English. 
Reference her goals when making suggestions.
```

### Layer 2: User Profile
Who the user is. What they know. What they want. What their voice sounds like.

This is exactly what `anushka/profile.md` is. Every skill in this project reads it so the model always knows who it is talking to and helping.

### Layer 3: Task-Specific Information
The specific data relevant to the current task. For the professor scraper, this is the faculty page URL. For the email drafter, this is the professor's research profile.

### Layer 4: Conversation History
What has been said so far in the conversation. The model uses this to maintain continuity and avoid repeating itself.

---

## Why This Project Started With Your Profile

Notice: the very first thing we built was `anushka/profile.md`.

That was intentional. Every skill in this project reads your profile before doing anything. That means:
- The professor scraper knows which research areas to prioritize
- The researcher knows what to look for that is relevant to you
- The email drafter knows your voice and what you want to say

Without your profile, every skill would have to ask you the same questions every time. With it, the model already knows you.

This is context engineering in practice.

---

## Bad Context vs Good Context

### Bad context (what most people do):
```
Find neuroscience professors at UIC.
```

The model has almost nothing to work with. It will give you a generic, surface-level answer.

### Good context (what this project does):
```
[SYSTEM] You are helping Anushka, an incoming UIC neuroscience undergrad...
[PROFILE] anushka/profile.md loaded
[TASK] Scrape the UIC Biomedical Engineering faculty page and extract professors 
       whose research involves neural engineering or BCI. 
       Format output to: data/professors/bme-faculty.md
[URL] https://bme.uic.edu/profiles/?type=faculty
```

Same model. Completely different result.

---

## The "Garbage In, Garbage Out" Law

This is a law in computing that predates AI, and it is even more true for LLMs:

> The quality of the output is bounded by the quality of the input.

No matter how capable the model is, if you give it vague, incomplete, or conflicting context — you will get a vague, incomplete, or conflicting response.

Context engineering is the antidote.

---

## Exercise: Context Before and After

Run these two prompts and compare the outputs:

**Without context:**
```
Write me an email to a neuroscience professor asking about research opportunities.
```

**With context (paste your profile + a professor name and their research area):**
```
I am Anushka. Here is my profile:
[paste anushka/profile.md contents]

I want to email Professor [Name] at UIC. They work on [specific research area].
Write me a warm, direct email expressing my interest in their lab.
```

**Notice:** The second email will sound like you. The first will sound like a template.

---

## What You Just Learned

Context engineering is not a technical skill — it is a communication skill. You are telling the model:
1. Who you are
2. What you know
3. What you need
4. What constraints matter

The better you get at this, the more powerful every tool you build becomes.

---

## Now Run the Professor Scraper

Open Claude Code and run:
```
/professor-scraper
```

Watch what information it uses as context, what questions it asks, and what output it produces.

*Next: [Lesson 3 — What Are Agents?](03-what-are-agents.md)*
