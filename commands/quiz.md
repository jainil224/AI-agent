---
description: Quiz <USER_NAME> on any topic to test understanding. Generates 5–10 questions (MCQ, short answer, or problem-solving) with answers hidden until requested. Routes to ORACLE.
agent: ORACLE
subtask: true
---

Load the `study-mode` skill, then quiz <USER_NAME> on the following topic:

$ARGUMENTS

If $ARGUMENTS is empty, ask <USER_NAME> for the topic and question count before generating the quiz.

## Quiz Format

Generate 7 questions mixing these types (default; honor an explicit count in $ARGUMENTS if given):

- 3 × Multiple choice (4 options, one correct, plausible distractors from common misconceptions)
- 2 × Short answer (1–2 sentence response)
- 2 × Application / problem-solving (apply the concept, not just recall)

**Present all questions first. Do NOT show answers yet.** Number Q1–Q7; MCQs labeled A–D.

After each question set, say:

> "Answer when ready, <USER_NAME>. Reply with your answers (e.g. 1.B, 2.osmosis, 3.[your answer]) and I'll grade them and explain each one."

When <USER_NAME> replies with answers:

- Grade each one: ✅ Correct / ❌ Wrong / ⚠️ Partially correct
- For wrong answers: give the correct answer + a concise explanation of _why_ (name the misconception)
- For correct answers: optionally add a "going deeper" point if relevant (one line max)
- Give a final score: X/7 and note any weak areas to review + what to run next (`/study` for gaps, `/quiz` reshuffle to retry)
