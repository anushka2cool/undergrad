# Lesson 3: What Are Agents?

**Concept:** LLM + Tools = Agent  
**Paired skill:** Professor Researcher — an agent that searches, reads, and synthesizes  
**Time:** 30–40 minutes

---

## The Simple Version

An LLM by itself can only talk.

An **agent** is an LLM that can also *do things* — search the web, read files, write files, run code, call APIs, and use other tools.

```
LLM alone:    You ask → It answers
Agent:        You ask → It plans → It acts → It checks → It answers
```

The key difference is the **action loop**: an agent can take steps, observe results, and decide what to do next.

---

## The Research Assistant Analogy

Imagine you hired a research assistant (RA) to help you prepare for a professor meeting.

A **non-agent RA** sits in the room with you and answers questions from memory.

An **agent RA** says: *"Let me go look that up."* They:
1. Search Google Scholar for the professor's recent papers
2. Read the abstracts
3. Check the professor's lab website
4. Look up any grants they received
5. Come back with a synthesized summary

That second RA is an agent. They have tools (search, read) and they use them in sequence to complete a task.

---

## The Four Parts of an Agent

### 1. The LLM (the brain)
Decides what to do, reads results, generates responses. This is Claude.

### 2. Tools (the hands)
Things the agent can do:
- `WebSearch` — search the internet
- `WebFetch` — read a specific webpage
- `Read` — read a file on your computer
- `Write` — write a file to your computer
- `Bash` — run a command in the terminal

### 3. Memory (the notebook)
Information the agent carries through a task:
- **Short-term:** the conversation so far (context window)
- **Long-term:** files written to disk (like `data/professors/`)

### 4. The Loop (the work cycle)
```
Observe → Think → Act → Observe → Think → Act → ... → Respond
```

An agent keeps cycling through this until it has enough to give you a complete answer.

---

## Watching an Agent Work

When the Professor Researcher skill runs, watch what Claude does:

1. **Reads** `anushka/profile.md` — knows who she is
2. **Reads** the professor entry from the faculty list — knows who to research
3. **Searches** for the professor's recent publications
4. **Fetches** their lab website
5. **Reads** paper abstracts
6. **Synthesizes** everything into a profile
7. **Writes** `data/professors/[name]-profile.md`

Each step is a tool call. The LLM decides which tool to use based on what it has learned so far.

---

## Why Agents Beat Chatbots for Research

A chatbot can tell you what it already knows about BCI research (up to its training cutoff).

An agent can:
- Find what Professor Smith published last month
- Fetch her lab's current open positions page
- Read her most recent grant abstract
- Tell you exactly what question to ask her

For your use case — researching specific living professors doing active research — agents are not just better. They are the only option.

---

## The Key Insight: Plans vs Scripts

Agents do not follow a fixed script. They make a plan and adapt.

If the professor's faculty page is broken, the agent searches Google instead.
If a paper abstract is behind a paywall, the agent reads the available abstract from PubMed.
If the lab website is outdated, the agent checks for recent news coverage.

This adaptability is what makes agents powerful — and it is why you need to understand them, not just use them.

---

## Exercise: Observe the Agent Loop

When the professor researcher runs, watch for:
- How many tool calls does it make before responding?
- When does it search vs when does it fetch a URL directly?
- What information does it decide to include vs skip?
- Does it ever change direction mid-task?

Write your observations in a note. They will be useful when you start designing your own skills.

---

## What You Just Learned

An agent is not magic. It is a loop:
- **LLM** decides what to do
- **Tools** let it do things in the world
- **Memory** (context + files) lets it carry information forward
- **The loop** keeps going until the task is done

The skills you are building are instructions that tell the agent how to run this loop for a specific purpose.

---

*Next: [Lesson 4 — What Are Skills?](04-what-are-skills.md)*
