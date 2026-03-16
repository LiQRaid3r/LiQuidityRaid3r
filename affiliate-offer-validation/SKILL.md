---
name: affiliate-offer-validation
description: Validate an affiliate offer with demand/competition checks, compliance review, and a promotion plan.
metadata: { "openclaw": { "emoji": "✅" } }
---

# Affiliate: Offer Validation

## Purpose

Decide whether an offer is worth promoting, and if yes, define the best initial promotion strategy.

## When to use (trigger phrases)

Use this skill when the user asks:

- “Is this offer worth promoting?”
- “Validate this affiliate product”
- “How can I promote this offer?”

## Inputs to collect (ask if missing)

- Offer URL + affiliate platform (if known):
- Target customer persona:
- Promotion channel(s) planned:
- Any constraints (no ads, no email list, SEO-only, etc.):
- Risk tolerance (strict compliance, avoid sensitive niches, etc.):

## Workflow

1) Offer understanding
   - What problem does it solve?
   - What’s the mechanism/approach?
   - What’s the primary CTA and price point (if visible)?
2) Conversion review
   - Clarity of promise
   - Proof/credibility and disclaimers
   - Friction points (confusing pricing, weak CTA, slow page, etc.)
3) Compliance review
   - Identify claim-heavy areas (earnings/health/finance)
   - Note missing disclosures / red flags
4) Competition + positioning
   - Identify direct competitors and differentiators
   - List 3–5 unique angles
5) Promotion plan
   - 30/60/90-day plan with 3–10 content pieces

## Output format

Return:
- Verdict: Promote / Don’t promote / Needs more info
- Key reasons (bullets)
- Risks + mitigations
- Suggested promotion angles
- 30/60/90-day plan

## Safety / compliance notes

- No guarantees, no fabricated results.
- Encourage clear affiliate disclosure.
- Prefer primary sources and clearly label assumptions.
