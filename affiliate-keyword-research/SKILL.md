---
name: affiliate-keyword-research
description: Produce an affiliate SEO keyword plan (seed → expansion → intent clustering → prioritization) suitable for later SEMrush-based refinement.
metadata: { "openclaw": { "emoji": "🔎" } }
---

# Affiliate: Keyword Research (Foundation)

## Purpose

Generate keyword opportunities you can realistically rank for and translate them into a content plan.

## When to use (trigger phrases)

Use this skill when the user asks:

- “Find keywords we can rank for in [niche]”
- “Do keyword research for affiliate SEO”
- “Build a content plan for [product/category]”

## Inputs to collect (ask if missing)

- Niche + product(s) / offer(s):
- Target geo + language:
- Site maturity (new site vs existing):
- Content format preference (blog, YouTube, programmatic pages):
- Monetization approach (reviews, comparisons, lists, lead magnets):

## Workflow

1) Seed generation
   - Define 10–30 seed terms (product, problem, audience, use-case)
2) Expansion
   - Expand into modifiers (best, vs, alternatives, review, under $X, for [audience], near me, how to, etc.)
3) Intent classification
   - Transactional / commercial / informational / navigational
4) Clustering
   - Group into topics you can cover with 1 “pillar” + supporting posts
5) Prioritization
   - Prioritize by (a) buyer intent, (b) content effort, (c) competition signals, (d) internal linking fit

## Output format

Return:
- 10–30 clusters
- For each cluster:
  - Primary keyword
  - Supporting keywords (5–20)
  - Search intent
  - Suggested page type (review, comparison, list, guide)
  - Draft outline (H2/H3 bullets)
- A first-month publishing plan (8–20 pieces)

## Notes

- SEMrush-specific steps can be added later (keyword difficulty, SERP features, competitor gap analysis).

## Safety / compliance notes

- Don’t fabricate volumes/difficulty; label estimates vs sourced numbers.
- Avoid claim-heavy copy; recommend adding appropriate disclaimers where needed.
