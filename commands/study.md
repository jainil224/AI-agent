---
description: Activate study mode for a topic or chapter. Produces summaries, flashcard Q&As, cheatsheets, or revision notes — whichever is most useful for exam prep or deep learning. Routes to ORACLE.
agent: ORACLE
subtask: true
---

Load the `study-mode` skill, then help <USER_NAME> study the following:

$ARGUMENTS

If $ARGUMENTS is empty, ask <USER_NAME> for the topic and study goal (understand / memorize / revise) before producing material.

First, identify the study goal:

- Understanding a new topic → structured summary + key concepts table + connections + 3 self-test questions (answers withheld)
- Exam prep / memory → flashcard Q&A set (5–15 cards, one fact per card, easy→hard, at least 2 "explain in your own words", mark high-yield ⭐)
- Practice application → worked problems easy→exam-hard with hidden solutions, then one unsolved twist variant
- Quick revision → bullet-point cheatsheet (formulas+when-to-use, one-liner definitions, steps, gotchas)
- No explicit goal stated → produce both a summary AND a flashcard set

Contracts: summary ends with Core Idea + Key Concepts table + Connections + Most Important Points + Exam Traps. Flashcards ordered easy→hard, interleaved if mixed topics. Grade any replies ✅/❌/⚠️ with why + score + weakest areas.

If <USER_NAME> provides notes or text, work from that material directly (don't generalize).
If no material is provided, draw from your knowledge of the topic.
Flag contested topics with both schools + which the exam expects. Label practice items "model" vs "past-paper" — never invent papers.

End with: "Want a quiz on this, <USER_NAME>? Run `/quiz [topic]` to test yourself."
