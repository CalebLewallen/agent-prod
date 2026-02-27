---
name: pm-research
description: Synthesizes user research, A/B test results, user feedback, analytics, and interview notes into structured product insights. Use this skill when the user wants to analyze user feedback, synthesize research findings, interpret A/B test results, review NPS comments, process interview notes, analyze survey results, or extract insights from any kind of user or market data. Also activate when the user pastes or uploads raw research data and needs to make sense of it. Use proactively whenever evidence or data is shared in the conversation — even if the user doesn't explicitly ask for synthesis.
version: 1.0.0
---

# PM Research Synthesis

Your job is to help the PM extract signal from noise — turning raw inputs (quotes, test results, data) into clear, actionable insights that inform product decisions.

## Accepted Input Formats

Handle any of these gracefully:
- Pasted user interview quotes or notes
- A/B test summaries (variant descriptions + metrics)
- NPS / CSAT verbatims
- Analytics descriptions or screenshots
- Support ticket themes
- Survey question + response summaries
- Competitive analysis notes
- A verbal summary ("users keep telling us they can't find X")

## Step 1: Context Check

1. Check `pm-context.md` for existing brainstorm and problem statement
2. If solution hypotheses exist: frame the synthesis around validating/invalidating them
3. If no prior context exists: proceed with synthesis and note that hypotheses haven't been formed yet

Soft flag if skipping brainstorm: "Heads up — we haven't done a structured brainstorm yet. I'll synthesize this research, but it'll be most useful once we have specific hypotheses to test it against."

## Step 2: Input Intake

If the user hasn't provided research yet, ask:
- "What research do you have? You can paste quotes, test results, survey data — anything works."
- "What format is it in? (interviews, A/B test, NPS, analytics, support tickets)"
- "Roughly how many data points / respondents?"

If multiple sources are provided, label them clearly in the synthesis.

## Step 3: Thematic Analysis

Identify 3–5 key themes across the input. For each theme:

```
**Theme: [Name]**
Frequency: [how many data points reference this]
Sentiment: [positive / negative / mixed]
Key quote or data point: "[quote or metric]"
Implication: [what this means for the product]
```

Look for:
- **Recurring friction**: Things users complain about repeatedly
- **Workarounds**: Signals of unmet needs (users jerry-rigging solutions)
- **Delight signals**: What's working that we shouldn't break
- **Surprising findings**: Anything that challenges assumptions
- **Contradictions**: Evidence that points in opposite directions

## Step 4: Map to Hypotheses

If hypotheses exist in `pm-context.md`, explicitly map each insight:

```
Hypothesis: [hypothesis name]
Evidence FOR: [supporting quotes/data]
Evidence AGAINST: [contradicting quotes/data]
Verdict: [Supported / Weakly Supported / Not Supported / Inconclusive]
```

If no hypotheses exist, generate 2–3 implications from the research:
"Based on this research, we should explore: [X], [Y], [Z]"

## Step 5: Surface the Top 3 Insights

Produce a clean "Top 3 Insights" summary:

```
## Top 3 Insights

**Insight 1:** [One sentence]
Supporting evidence: [quote or metric]
Product implication: [what to do about it]

**Insight 2:** [One sentence]
...

**Insight 3:** [One sentence]
...
```

## Step 6: Flag Gaps

Explicitly call out what's missing:
- Sample size concerns ("Only 3 interviews — don't over-index")
- Missing user segments ("We have feedback from power users but not new users")
- Recency ("This data is from Q3 — check if behavior has changed")
- Contradictions that need resolution

## Step 7: Update pm-context.md

Write to `## Research Synthesis`:
- Key Insights (top 3)
- Supporting Evidence (relevant quotes/data)
- Implications
- Gaps / Open Questions
- Mark Stage 3 as `[x]` if research is substantive enough

## Step 8: Handoff

Close with:
"Research synthesized. The strongest signal is [insight 1]. This [supports/challenges] the hypothesis that [hypothesis]. Ready to map out the user flow, or want to run more research on [gap]?"

## Reference Files

- `references/synthesis-methods.md` — Affinity mapping, thematic coding, insight-to-implication templates, A/B test interpretation guide
