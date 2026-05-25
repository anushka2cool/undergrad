---
name: email-drafter
description: Use this skill to draft a warm, direct outreach email to a professor. Run after professor-researcher has produced a profile. Anushka always reviews and edits the draft before sending.
version: 1.1.0
author: Anushka Nitin
---

## Purpose

Drafts a personalized outreach email from Anushka to a professor, using her profile and the professor's research profile as inputs. The email is warm but not fluffy, direct about intent, and references specific research — not generic admiration.

This skill produces a first draft. Anushka always reads it, adjusts her voice, and decides whether to send it. The agent writes; Anushka decides.

## When to Use

- A professor's research profile exists in `data/professors/[name]-profile.md`
- The profile has a fit assessment of "Strong" or "Moderate"
- Anushka has decided she wants to reach out to this professor

## Prerequisites

- [ ] `anushka/profile.md` exists and is up to date (especially her email and voice section)
- [ ] `data/professors/[firstname-lastname]-profile.md` exists with filled-in hooks
- [ ] Fit assessment is Strong or Moderate (do not email Low-fit professors cold)

## Checklist

1. **Read** `anushka/profile.md` — load her background, goals, tone, and hook
2. **Read** `data/professors/[name]-profile.md` — load the professor's focus and conversation hooks
3. **Confirm** the fit assessment is Strong or Moderate — flag if it is Low
4. **Draft** the email following the structure and tone rules below
5. **Self-review** the draft against the tone checklist (see below)
6. **Write** the draft to `data/professors/[firstname-lastname]-email-draft.md`
7. **Present** the draft to Anushka inline for review
8. **Ask** Anushka: "Does this sound like you? What would you change?"
9. **Revise** based on her feedback — the goal is her voice, not Claude's

## Email Structure

```
Subject: Research interest — incoming UIC neuroscience student

Dear Professor [Last Name],

[Opening — 1–2 sentences. Who Anushka is and why she is writing.
State her interest in their research AREA honestly — she doesn't need
to prove she understands the details. "I'm interested in X and your
lab works on X" is enough. Do not name-drop methods or devices she
hasn't actually studied.]

[Body — 2 sentences max. What she offers. What she is hoping for.
Honest about her level. What she's willing to do.]

[Ask — 1 sentence. One concrete request.]

Best,
Anushka
[Her email]
[UIC, incoming Fall 2026]
```

## Subject Line Rules

Keep it simple and honest. The subject line is not the place to demonstrate knowledge.

**Good:**
- `Research interest — incoming UIC neuroscience student`
- `Undergraduate research inquiry — UIC Fall 2026`
- `Research opportunity — incoming neuroscience student`

**Bad (too heavy, signals she's performing knowledge):**
- `Undergraduate research interest — neural electrode design and retinal electrophysiology`
- `Interest in peripheral pattern ERG and neural stimulation work`

A professor opens an email because the sender seems real and direct — not because the subject line contains the right keywords.

## Tone Rules

These are non-negotiable. Check every draft against this list before presenting:

- [ ] **No flattery in the opening** — do not start with "I have been following your incredible work" or similar
- [ ] **No jargon she doesn't own** — do not reference technical terms, devices, methods, or paper titles she hasn't actually studied. Parroting jargon from a research profile reads as performative and professors notice immediately. Reference the research *area* or *question*, not the technical apparatus.
- [ ] **Honest about her level** — she just finished high school, has no lab experience, and is genuinely a beginner. This is not a weakness to hide — it is context that makes her ask reasonable.
- [ ] **One research area hook is enough** — "I'm interested in neural engineering and found your lab while looking at UIC faculty" is a perfectly honest and sufficient reason for writing. It does not need to be more specific than she genuinely is.
- [ ] **Clear ask** — one concrete request, not an open-ended "I'd love any opportunity"
- [ ] **No buzzwords** — no "passionate," "transformative," "cutting-edge," "leverage," "synergy"
- [ ] **Under 150 words** — shorter than the previous target; every word must earn its place
- [ ] **Sounds like a real 18-year-old** — not a consultant, not a PhD student, not a marketing email. Read it aloud. If it sounds like it was written by someone older trying to impress, rewrite it.

## Expected Output

A markdown file at `data/professors/[firstname-lastname]-email-draft.md`:

```markdown
# Email Draft — Professor [Name]
Date: [date]
Status: Draft (not sent)

---

**Subject:** Undergraduate research interest — [topic]

Dear Professor [Last Name],

[email body]

Best,  
Anushka  
[email]  
Incoming Neuroscience student, UIC Fall 2026

---

## Anushka's Notes
[Space for her to add her edits and notes after reviewing]

## Send Status
- [ ] Reviewed by Anushka
- [ ] Edited to her voice
- [ ] Sent on: [date]
- [ ] Response received: [date]
- [ ] Follow-up sent: [date]
```

## Example

**Good draft (v1.1 — honest, no jargon performance):**
```
Subject: Research interest — incoming UIC neuroscience student

Dear Professor Smith,

I'm Anushka, starting my neuroscience degree at UIC this fall. I'm 
interested in brain-computer interfaces and neural engineering, and 
your lab came up when I was looking at UIC faculty working in that area.

I just finished high school and have no lab experience yet, but I have 
the whole summer free before classes start. I'm happy to help in whatever 
way is useful — data entry, literature searches, setting up experiments, 
or anything else the lab needs from a beginner.

Would you be open to a brief conversation?

Best,
Anushka
anushka@email.com | Incoming Neuroscience, UIC Fall 2026
```

**What makes this good:**
- Honest about her level upfront — no pretence
- States her interest area genuinely without faking deep knowledge
- "Your lab came up when I was looking at faculty" is a real, honest reason for writing
- Lists what she can actually offer as a beginner
- Under 120 words — easy to read in 20 seconds
- Sounds like an 18-year-old, not a consultant

**What the previous version got wrong:**
- Referenced the "Peri-Stim device" and "hemispherical electrode array" — technical terms she read in a research summary, not things she has actually studied. Professors see this immediately.
- Subject line was dense with jargon — "neural electrode design and retinal electrophysiology" — which signals performance, not genuine curiosity.

## After Anushka Reviews

Once Anushka edits and approves the draft:
- Update the Send Status section in the file
- Add the sent date when it goes out
- Track the response in the same file
