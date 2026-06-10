---
name: futureready-assumption-mapper
description: Maps market assumptions, validates hypotheses, and identifies risk factors before launching a local marketing campaign.
version: 1.0.0
homepage: https://github.com/getclients4u-lab/futureready-assumption-mapper
user-invocable: true
---

# FutureReady Assumption Mapper

## Purpose

Before spending money on ads or outreach, map what you believe to be true about the market and validate those assumptions. Reduces campaign failure rate by surfacing bad assumptions early.

## When to Use

- After Diagnostic Analyzer completes
- Before creating any campaign assets
- When entering a new niche or market
- User says: "map assumptions", "validate my market", "what am I missing?"

## Inputs Required

1. Diagnostic report (from previous step)
2. Target niche and location
3. Service being sold
4. Price point or offer structure
5. Any existing customer data (optional)

## Assumption Categories

### 1. Market Assumptions
- Market size and demand
- Seasonality patterns
- Customer urgency level
- Decision-maker identity

### 2. Channel Assumptions
- Where customers hang out online
- Best outreach method
- Response rate expectations
- Cost per lead estimates

### 3. Offer Assumptions
- What customers actually want
- Price sensitivity
- Risk reversal needs
- Guarantee expectations

### 4. Competitive Assumptions
- Why customers choose competitors
- Competitor weaknesses
- Market gaps
- Differentiation potential

### 5. Timing Assumptions
- Sales cycle length
- Decision speed
- Follow-up requirements
- Seasonal buying patterns

## Validation Methods

For each assumption, assign:
- **Confidence**: High / Medium / Low
- **Evidence**: What data supports this?
- **Risk if Wrong**: High / Medium / Low
- **Test Method**: How to validate quickly

## Output Format

```json
{
  "project_id": "...",
  "assumptions": {
    "market": [
      { "assumption": "...", "confidence": "...", "evidence": "...", "risk": "...", "test_method": "..." }
    ],
    "channel": [...],
    "offer": [...],
    "competitive": [...],
    "timing": [...]
  },
  "high_risk_assumptions": [...],
  "validation_plan": [...],
  "go_no_go_recommendation": "GO / CAUTION / NO-GO",
  "generated_at": "ISO timestamp"
}
```

## Project Integration

1. Save to `projects/{project_id}/assumption-map.json`
2. Generate `projects/{project_id}/reports/assumption-summary.md`
3. Pass high-risk assumptions to Signal Monitor for validation
4. Pass validated assumptions to Opportunity Scoring Engine

## Example Invocation

"Map assumptions for selling lead generation to chiropractors in Austin"
"Validate my market assumptions for roofing companies in Miami"
