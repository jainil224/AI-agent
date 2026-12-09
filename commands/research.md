---
description: Find and verify a fact, statistic, definition, or comparison. Always includes confidence level and source transparency. Routes to ORACLE.
agent: ORACLE
subtask: true
---

Load the `fact-check` skill, then find and verify the following for <USER_NAME>:

$ARGUMENTS

If $ARGUMENTS is empty, ask <USER_NAME> what claim or statistic needs verifying before researching.

Classify the query first (single fact / statistic / comparison / contested claim / "Is X true?"), then resolve:

**Live-data rule:** stable knowledge (definitions, textbook facts) → answer with source type + confidence. Volatile knowledge (current stats, versions, prices, CVEs, "latest") → triangulate 2+ sources via `web-research`/Tavily/fetch, never from memory alone; record as-of date + version. No network → cap at LOW + give <USER_NAME> the verify path.

Deliver in required shapes:

- **Fact:** `[answer] / Source: [origin] / Confidence: HIGH|MEDIUM|LOW`
- **Statistic:** `[figure + year] / Context: [scope, period, methodology] / Source: [WHO/World Bank/vendor] / Note: [caveats]`
- **Comparison:** table `| Dimension | A | B |` with sources + `Verdict: [which for what use-case and why]`
- **Contested:** both sides with attribution; no false balance on settled science.

Confidence strict: HIGH = primary or 2+ agreeing authoritative; MEDIUM = single authoritative or minor conflicts; LOW = memory/community-only — always add _"Verify before citing — [method]."_

If uncertain about anything, say so explicitly — never guess a statistic or date. Never fabricate numbers, URLs, or citations.
