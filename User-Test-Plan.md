Product: **Aperture**  
Version: Draft v1  
Last Updated: May 2026

---

# Overview

This document outlines the user testing strategy for **Aperture**, a synthetic data generation and validation platform for enterprise AI teams working with sparse, sensitive, or hard-to-access data. The purpose of this testing round is to evaluate whether users understand, trust, and can effectively use Aperture’s core workflows — especially around synthetic data validation and explainability.

Our testing is designed around the key themes identified in customer discovery and reflected in our PRD:

- Trust and validation are more important than generation alone
- Users are skeptical of synthetic data without explainability
- Enterprise users care deeply about edge cases, evaluation workflows, and downstream model reliability
- The MVP should focus on validation + workflow clarity rather than broad feature breadth

---

# Testing Goals

## Primary Goals

We want to learn:

1. Whether users understand Aperture’s core value proposition
2. Whether the validation workflow increases trust in synthetic data
3. Whether users can successfully navigate the main generation + validation flow
4. Whether the UI communicates reliability and explainability clearly
5. Which parts of the workflow feel confusing, risky, or unnecessary

---

# Core Hypotheses

| Hypothesis | What We Want to Learn |
|---|---|
| Users value validation more than raw generation | Does the validation report feel useful and trustworthy? |
| Users understand synthetic data as augmentation, not replacement | Do users interpret the product positioning correctly? |
| Natural-language dataset generation feels intuitive | Can users describe desired datasets without confusion? |
| Validation dashboards increase confidence | Do users trust generated outputs more after reviewing validation metrics? |
| Edge-case workflows are compelling | Do users see value in stress testing and rare-case generation? |

---

# Target Testers

## Primary ICP

- ML Engineers
- AI Engineers
- Data Scientists
- Technical Product Builders

## Secondary ICP

- Consulting / analytics teams
- Students working with ML workflows
- Researchers using limited datasets

---

# What We Are Testing

## P0 MVP Features

### 1. Prompt-to-Action Dataset Request Flow

Users describe a desired dataset in natural language.

We want to evaluate:
- Clarity of the workflow
- Ease of use
- Whether users understand how generation works

---

### 2. Synthetic Dataset Preview

Users review generated synthetic samples before full generation.

We want to evaluate:
- Whether previews increase confidence
- Whether users understand dataset quality indicators
- Whether outputs feel realistic

---

### 3. Validation Dashboard / Trust Report

Users review validation metrics and explanations.

We want to evaluate:
- Which metrics users actually care about
- Whether validation improves trust
- Whether explanations feel actionable

This is the primary feature emphasis of the MVP.

---

### 4. Edge-Case Generation Workflow

Users request targeted rare or failure-case examples.

We want to evaluate:
- Whether this workflow feels compelling
- Whether users understand the value proposition
- Whether users see realistic downstream usage

---

# Test Setup

## Testing Environment

- Laptop-based clickable prototype
- Midpoint Review testing station
- One tester at a time
- Team member observing and taking notes

---

## Session Length

Expected duration:
- ~5–8 minutes per tester

---

## Materials

- Clickable prototype
- Test plan printout or display
- Observer notes sheet
- Feedback form
- Optional pre-seeded example datasets

---

# Welcome & Orientation Script

> Hi! Thanks for helping test Aperture.

> Aperture is a platform designed for AI and ML teams that need synthetic datasets for fine-tuning, evaluation, stress testing, or prototyping when real data is limited or sensitive.

> Today, we’d like you to explore a prototype of the product and think out loud as you interact with it. There are no right or wrong answers — we’re testing the product, not you.

> Please share any confusion, reactions, concerns, or ideas as you go.

---

# Test Workflow

## Scenario Setup

You are an ML engineer working on a model in a data-constrained environment. You need additional data for evaluation and edge-case testing.

Your goal is to:
1. Describe a dataset you want
2. Generate a synthetic dataset preview
3. Review the validation report
4. Decide whether you would trust/use the dataset

---

# Tasks

## Task 1 — Describe a Dataset

**Prompt:**
> “Create a dataset for detecting rare fraudulent auto insurance claims.”

### Observe
- How users phrase requests
- Whether users hesitate
- Whether users expect constraints or schema control

---

## Task 2 — Review Generated Preview

**Prompt:**
> “Review the generated examples and determine whether they seem realistic.”

### Observe
- What users focus on first
- Whether users understand labels/structure
- Trust reactions

---

## Task 3 — Review Validation Report

**Prompt:**
> “Review the validation dashboard and decide whether you would use this dataset.”

### Observe
- Which metrics users pay attention to
- Whether explanations are understandable
- Whether the report changes user confidence

---

## Task 4 — Generate Edge Cases

**Prompt:**
> “Generate additional edge-case examples for ambiguous fraud scenarios.”

### Observe
- Whether users understand the value of edge-case generation
- Whether users see realistic use cases

---

# Feedback Questions

## Quantitative Questions (1–5 Scale)

| Question | Scale |
|---|---|
| The product’s purpose was clear | 1–5 |
| The generation workflow felt intuitive | 1–5 |
| The validation report increased my trust | 1–5 |
| The synthetic data seemed realistic | 1–5 |
| I could imagine using this in a real workflow | 1–5 |

---

## Qualitative Questions

1. What was most interesting or valuable?
2. What felt unclear or confusing?
3. What information was missing?
4. What would make you trust this system more?
5. Which feature felt most useful?
6. Would you use this in a real workflow? Why or why not?

---

# Feedback Capture Strategy

We will primarily use:

## Observer Note-Taking

A teammate will observe and capture:
- User confusion points
- Navigation patterns
- Verbal reactions
- Questions users ask
- Suggestions and feature requests

---

## Post-Test Feedback Form

Users complete a short structured feedback form immediately after testing.

This helps standardize responses and identify patterns across testers.

---

# Metrics We Will Track

## Usability Metrics

| Metric | Goal |
|---|---|
| Users complete all tasks | >80% |
| Users understand value proposition | >80% |
| Users successfully interpret validation report | >70% |

---

## Product Validation Metrics

| Metric | Goal |
|---|---|
| Users say validation increased trust | >70% |
| Users identify validation as valuable | >60% |
| Users express concern about synthetic data reliability | Track qualitatively |
| Users understand augmentation vs replacement positioning | >75% |

---

# Risks We Want to Investigate

| Risk | Testing Goal |
|---|---|
| Users do not trust synthetic data | Measure reactions to validation/reporting |
| Product feels too abstract | Evaluate clarity of workflows |
| Validation metrics are confusing | Identify confusing terminology |
| Value proposition is unclear | Test positioning comprehension |
| Users expect full automation | Observe assumptions about system capabilities |

---

# Planned Iterations After Testing

Based on feedback, we expect to iterate on:
- Validation dashboard clarity
- Trust/explainability messaging
- Dataset preview presentation
- Prompting workflow
- Edge-case discovery UX
- Product positioning language

---

# Success Criteria

This testing round will be considered successful if:

- Users understand the core workflow
- Users identify validation as a meaningful differentiator
- Users can explain what Aperture is useful for
- Users provide actionable UX or trust-related feedback
- We identify concrete opportunities for improving clarity and usability