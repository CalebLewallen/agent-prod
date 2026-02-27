# Research Synthesis Methods Reference

## Thematic Coding (Qualitative)

### Process
1. **Read through all data** — don't start coding on the first pass; get a feel for the whole
2. **Open coding** — tag every interesting quote or observation with a short label (1–3 words)
3. **Axial coding** — group related labels into themes
4. **Theme naming** — give each theme a short, action-oriented name (describes what users experience, not what the researcher notices)
5. **Selective coding** — identify which themes are central vs. peripheral

### Good vs. Bad Theme Names
| Bad | Good |
|---|---|
| "Navigation issues" | "Users get lost after step 2" |
| "Confusion" | "Unclear what happens after submission" |
| "Positive feedback" | "Users feel proud when they complete onboarding" |

### Saturation
You've reached saturation when new data stops producing new themes. With qualitative user research:
- 5 interviews often reveals ~80% of themes
- 12 interviews covers most major themes
- More interviews are better for validating, not discovering

---

## A/B Test Analysis

### What to Look For
1. **Primary metric:** Did the variant win on the metric it was designed to move?
2. **Guardrail metrics:** Did anything else break? (Don't optimize one metric at the cost of another)
3. **Segment performance:** Did the variant work for all user segments, or just some?
4. **Statistical significance:** Is the result significant at p < 0.05? If not, it's directional only.
5. **Practical significance:** Is the effect size meaningful? (A 0.1% improvement may not be worth implementing)

### Evidence Grading for A/B Tests
- **Strong:** p < 0.05, large sample (10k+ users per variant), ran for ≥2 weeks, primary metric improved, no guardrail regressions
- **Moderate:** p < 0.05 but small sample, OR directional with large sample
- **Weak:** Not statistically significant, OR ran for < 1 week, OR small sample

### Common Mistakes
- **Peeking:** Stopping the test early because the result looks good (inflates false positives)
- **p-hacking:** Running many analyses and reporting only the significant one
- **Novelty effect:** Users engage with anything new; run tests long enough to see if effect persists

---

## NPS Verbatim Analysis

### Promoters (9–10)
- What are they praising? → This is what to protect and double down on
- Is their praise about the core product or peripheral features?

### Detractors (0–6)
- What are they criticizing? → This is where to focus improvement
- Group criticisms into themes (see Thematic Coding above)

### Passives (7–8)
- Often under-analyzed; "it's fine" hides opportunity
- What would make them a promoter? → Feature gaps

---

## User Interview Analysis Template

For each interview, capture:
```
Participant: [ID or pseudonym]
Role/Context: [Who they are]

Key quotes:
- "[Quote]" — context: [when/why they said it]

Pain points observed:
- [Pain point]

Moments of delight:
- [Positive moment]

Surprises:
- [Anything unexpected]

JTBD revealed:
- When [X], I want [Y] so I can [Z]
```

After all interviews, do cross-interview pattern analysis using thematic coding.

---

## Evidence-to-Insight-to-Implication Chain

Always chain your analysis:

```
Evidence (what you observed)
    ↓
Insight (what it means about user behavior or needs)
    ↓
Implication (what the product should do about it)
```

### Example
```
Evidence: 6 of 10 interviewees said they download the data to Excel before sharing it with stakeholders.

Insight: Users don't trust sharing a live link to an internal tool with external stakeholders — they need a portable, presentation-ready format.

Implication: Build an "Export to PDF report" feature that formats data for external presentation, not just raw data export.
```

---

## Research Gap Taxonomy

Common gaps and how to address them:

| Gap | Problem | Solution |
|---|---|---|
| Survivorship bias | Only heard from power users | Recruit and interview churned/inactive users |
| Recency bias | Only recent feedback; old problems may be solved | Pull historical feedback; compare time periods |
| Selection bias | Self-selected respondents aren't representative | Stratified sampling; recruit specific segments |
| Acquiescence bias | Users say what they think you want to hear | Behavioral data over self-reported; observe, don't ask |
| Missing quant | Qualitative themes aren't validated at scale | A/B test or survey at scale before committing |
| Missing qual | Numbers don't explain the "why" | Follow up with interviews on surprising results |
