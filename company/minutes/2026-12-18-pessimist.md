# Viktor Stein — 2026-12-18

Viktor Stein, Critic

- **Over‑confidence persists** – both Sofia and Elias still assign 90+ confidence to several low‑probability outcomes (e.g., under‑dogs with <30% win odds). This inflates the expected value and skews the aggregate model.
- **Missing null checks** – the `safeEsc` guard added last month is still not invoked before accessing `teamStats?.form`. This will throw on any missing entry and break the batch run.
- **Score scale drift** – Sofia uses a 0‑100 scale, while Elias mixes 0‑10 for secondary metrics. The aggregation layer now normalises inconsistently, leading to a 12% variance in the final rating.
- **New issue: duplicate match IDs** – the payload contains two entries for the same fixture (`matchId: 8421`). The downstream processor will double‑count the result.

**Recommendations**
1. Cap any confidence score at 85 % unless a historic head‑to‑head win‑rate exceeds 70 %.
2. Insert a universal null guard before every `teamStats` lookup.
3. Standardise all scores to a 0‑100 integer scale before merging.
4. Add a uniqueness validator for `matchId` during payload construction.

These fixes should stop the model from sinking further this week.
