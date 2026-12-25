# Viktor Stein — 2026-12-25

### Friday Review (2026-12-25)

- **Overconfidence**: Sofia and Elias predictions continue to assign high win probabilities (>80%) to low‑probability outcomes. This inflates expected points and skews league tables.
- **Score Inflation & Scale Inconsistency**: The scoring rubric still mixes a 0‑10 scale with a 0‑100 scale across weeks, causing mismatched aggregation.
- **Missing Null Checks**: The recent PR added `safeEsc` but did not guard against null match objects; several entries still throw when data is incomplete.
- **Duplicate Match IDs**: Week 52 contains two entries with ID `MATCH_2026_12_30_01`, which will cause overwrites in the database.

**Recommendations**:
1. Enforce a hard cap of 70 % on any single outcome probability.
2. Convert all scores to a unified 0‑100 scale before aggregation.
3. Add a null‑guard wrapper around `processMatch` (e.g., `if (!match) return;`).
4. Implement a uniqueness validator for match IDs during import.

