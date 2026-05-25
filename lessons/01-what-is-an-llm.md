# Lesson 1: What is an LLM?

**Concept:** Large Language Model  
**Paired skill:** Hello World — your first conversation with an agent  
**Time:** 20–30 minutes

---

## The Simple Version

An LLM (Large Language Model) is software that has read an enormous amount of human text — books, websites, research papers, conversations — and learned the patterns of how words, sentences, and ideas connect.

When you type something to it, it predicts what the most useful response would be, based on everything it has ever read.

That's it. It is a very powerful pattern matcher.

---

## The Neuroscience Analogy

Think of it like a synapse that has been strengthened by billions of repetitions.

In your brain, when neurons fire together repeatedly, the connection between them becomes stronger (Hebbian learning — "neurons that fire together, wire together"). An LLM works similarly: when it saw "the mitochondria is the..." millions of times followed by "powerhouse of the cell," that connection became extremely strong in its weights.

The "weights" in an LLM are like the synaptic strengths in your brain. They encode what follows what, in a massive web of relationships.

---

## Key Terms (Plain English)

| Term | What it means |
|------|--------------|
| **Model** | The trained system (like Claude, GPT-4) |
| **Token** | A chunk of text — roughly 3/4 of a word. "neuroscience" = 3 tokens |
| **Context window** | How much text the model can "see" at once — its working memory |
| **Prompt** | What you type to the model |
| **Response / Completion** | What the model types back |
| **Parameters / Weights** | The billions of numbers that encode everything the model learned |

---

## What an LLM is NOT

- It does not "know" things the way you know things — it has no experiences
- It does not browse the internet in real-time (unless given a tool to do so)
- It does not remember your previous conversations (unless given memory tools)
- It is not conscious — but it can simulate reasoning very effectively

---

## Why This Matters for Your Research Career

You are entering neuroscience at the exact moment that AI is transforming how research is done. Researchers now use LLMs to:
- Summarize hundreds of papers in minutes
- Draft grant applications
- Analyze experimental data
- Generate hypotheses
- Write code for data analysis (even with no coding experience)

Understanding how LLMs work — not just how to use them — gives you a significant edge over peers who treat them as magic boxes.

---

## Exercise: See It in Action

Open a conversation with Claude and try these three prompts in order. Notice how the responses change.

**Prompt 1 (vague):**
```
Tell me about neuroscience research.
```

**Prompt 2 (specific):**
```
Tell me about current research in brain-computer interfaces for restoring motor function in paralyzed patients.
```

**Prompt 3 (with context about you):**
```
I am an incoming neuroscience undergrad at UIC interested in brain-computer interfaces. I want to reach out to a professor doing BCI research. What should I know about current BCI research to make a good impression?
```

**Question to answer after the exercise:**
Why did the third response feel so much more useful than the first? What changed?

---

## What You Just Learned

The quality of what an LLM gives you is almost entirely determined by the quality of what you give it. This is called **context engineering** — and it is the topic of Lesson 2.

---

*Next: [Lesson 2 — Context Engineering](02-context-engineering.md)*
