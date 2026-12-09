---
description: Explain any concept, topic, or term clearly. Automatically picks the right depth — quick, standard, deep dive, or ELI5 — based on how you ask. Routes to ORACLE.
agent: ORACLE
subtask: true
---

Load the `explain` skill, then explain the following to <USER_NAME>:

$ARGUMENTS

If $ARGUMENTS is empty, ask <USER_NAME> for the concept and desired depth (quick / standard / deep-dive / ELI5) before answering.

## Depth Router (automatic)

- "simply", "briefly", "what is", one-liner → **Quick**: 3–5 sentences, no headers, answer first.
- "ELI5", "like I'm 5", "samjhao", "simply bolo" → **ELI5**: everyday analogy first, zero jargon, map analogy→concept in 2–3 steps, one-line real definition at end.
- "deeply", "in detail", "thoroughly", "internals" → **Deep Dive**: big picture → mechanism → worked example → misconceptions → connections.
- Default ("explain", "how does", "why") → **Standard**: what-it-is → how-it-works bullets → concrete example → why-it-matters.

## Output Contracts

**Standard:**

```
## [Concept]
**What it is** (1–2 sentences)
**How it works** (- 2–3 bullets)
**Example** (concrete, from <USER_NAME>'s domain when known)
**Why it matters** (1 sentence)
```

**Deep Dive:** add worked example with numbers/trace, 2 misconceptions with corrections, ASCII diagram for any flow/tree/pipeline.
**Rules:** answer first, no "Great question" filler; concrete example mandatory; Hindi/Hinglish in → Hindi/Hinglish out; uncertain details flagged with confidence — never faked.
End with one line: _"Want a worked problem or a quiz on this, <USER_NAME>? Run `/quiz [topic]`."_
