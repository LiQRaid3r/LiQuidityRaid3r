---
name: affiliate-pcjunction-research
description: Research products on PCJunction (availability, pricing, positioning) to support affiliate product selection and content planning.
metadata: { "openclaw": { "emoji": "🖥️" } }
---

# Affiliate: PCJunction Research

## Purpose

Extract product facts (specs, price ranges, availability signals) and translate them into an affiliate-ready product brief and content angles.

## When to use (trigger phrases)

Use this skill when the user asks:

- “Research products on PCJunction”
- “Find good products to promote in [category]”
- “Summarize specs and compare options”

## Inputs to collect (ask if missing)

- Product category (e.g., laptops, networking gear, components):
- Budget range:
- Intended buyer (consumer, SMB, enterprise):
- Must-have specs/features:
- Target geo + shipping constraints (if relevant):
- Content goal (comparison, review, buyer’s guide, deal page):

## Workflow

1) Find relevant products in the requested category.
2) For each product, capture:
   - Model/SKU identifiers
   - Key specs/features shown
   - Pricing shown + any discount signals
   - Availability/lead time signals if shown
3) If comparisons are requested, normalize into a consistent set of criteria (e.g., performance tier, warranty, compatibility, total cost).
4) Produce a shortlist and a “why it fits” explanation per product.

## Output format

Return:
- Summary of the market (2–5 bullets)
- Shortlist table-like bullets (product → key specs → price notes → who it’s for)
- Recommended content angles:
  - “Best X under $Y”
  - “X vs Y”
  - “What to check before buying X”
- Next steps (where else to verify pricing/specs)

## Safety / compliance notes

- Don’t claim official MSRP or benchmarks unless sourced.
- If availability is uncertain, label it clearly.
- Respect site terms; prefer publicly accessible info.
