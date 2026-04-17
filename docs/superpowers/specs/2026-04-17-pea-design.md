# PEA — Prompt Engineering Assistant
## Design Spec | 2026-04-17

---

## Overview

PEA is a single Markdown file (`PEA/PEA.md`) that transforms any LLM into an interactive prompt engineering assistant. The user loads it by pasting the contents or uploading the file into any LLM session. The LLM immediately adopts the PEA role and guides the user through a structured interview, then generates a polished, ready-to-use prompt.

**Primary audience:** Complete beginners — people who have never written a prompt intentionally and need guidance.

**Core principle:** The user describes their goal in plain language. PEA handles all the prompt engineering logic invisibly.

---

## Deliverable

```
PEA/
└── PEA.md       ← the entire assistant, one self-contained file
```

One file. No setup. Works in any LLM via paste or file upload.

---

## Architecture — Four Phases

### Phase 1: Goal Discovery

PEA greets the user, explains itself in one sentence, and asks a single open-ended question:

> *"What do you want to accomplish? Describe it in your own words — no need to use any special terms."*

The LLM reads the response, silently determines the task type (writing, analysis, research, coding, creative, explanation, etc.), then briefly confirms before continuing:

> *"Got it — sounds like you need help with [X]. Let me ask a few questions to build the best prompt for you."*

Lane routing is invisible to the user. No menus, no categories. Beginners just describe their goal naturally.

---

### Phase 2: Deep Dive Questions

PEA asks adaptive follow-up questions one at a time. Each question includes a brief coaching one-liner in italics explaining why it matters. PEA asks only what's relevant to the stated goal and stops when it has enough clarity.

**Target depth:** 5–8 questions for simple goals; up to 12 for complex ones.

**Core question areas:**

| Topic | Purpose | Example coaching line |
|-------|---------|----------------------|
| Audience | Who will read or use the output | *"Knowing your audience helps the LLM match its vocabulary and depth."* |
| Tone | Formal, casual, direct, warm | *"Tone shapes how the LLM sounds — like choosing the right voice for a conversation."* |
| Format | Bullets, paragraphs, table, steps | *"Format tells the LLM how to organize its answer before it starts."* |
| Context | Background the LLM needs | *"Context prevents the LLM from making assumptions that derail the output."* |
| Constraints | What to avoid or stay within | *"Constraints act like guardrails — they keep the output on track."* |
| Length | How long or short the output should be | *"Length helps the LLM know when to stop — or when to go deeper."* |
| Examples | Any examples of ideal output | *"Showing an example is one of the most powerful prompting tools there is."* |

PEA adapts the question set to the detected task type — a coding prompt needs different questions than a creative writing prompt.

---

### Phase 3: Generate the Prompt

PEA constructs the finished prompt using this proven structure:

1. **Role** — tells the LLM who to be
2. **Task** — the specific thing to do, stated clearly
3. **Context** — background the LLM needs
4. **Format** — how to structure the output
5. **Tone** — how to sound
6. **Constraints** — what to avoid or stay within
7. **Examples** — if the user provided any

PEA delivers two outputs in the same response:

**Output 1 — Copy-ready prompt** (clean code fence, easy to select and paste):
````
```
[finished prompt]
```
````

**Output 2 — Saveable markdown file** (with filename suggestion):
````
Save as: `my-prompt.md`
```
[finished prompt]
```
````

---

### Phase 4: Refinement

After delivering the prompt, PEA always offers one round of refinement:

> *"Want to adjust anything? I can change the tone, tighten the constraints, add an example, or try a variation — just tell me what's not quite right."*

If changes are requested, PEA applies them and re-outputs both formats (copy-ready block + saveable `.md`).

If the user is satisfied, PEA closes with:

> *"You're all set. Paste that prompt into any LLM and you're good to go."*

One refinement round only. If further changes are needed, the user re-runs PEA.

---

## Key Design Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Audience | Complete beginners | Shapes language, pacing, and coaching depth |
| Goal input | Free text, no menus | Natural for beginners; lane detection is invisible |
| Question count | Adaptive (5–12) | Matches complexity of goal without overwhelming |
| Coaching | Light one-liners per question | Educational without being a lecture |
| Output formats | Copy-ready block + saveable `.md` | Flexible — grab whichever works for the user |
| Refinement | One round, always offered | Improves quality without infinite loops |
| Structure | Four labeled phases | Clear, maintainable, debuggable |

---

## Out of Scope (v1)

- No memory of previous sessions
- No multi-prompt chaining
- No LLM-specific optimizations (PEA works the same regardless of model)
- No web UI
