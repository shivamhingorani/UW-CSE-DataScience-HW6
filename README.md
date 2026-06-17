# Project 6 — Probability

## Overview

A probability project analyzing handwashing behavior in a school setting. The analysis combines simple probability, compound probability, and weighted probability to answer three concrete questions about student hygiene habits.

## What Was Built

A Jupyter notebook (`handWash.ipynb`) that answers three questions:

1. **Compound probability** — What is the probability that 10 students in a row will wash their hands, under two conditions: observed behavior (83%) and self-reported behavior (91%)? Results: 0.16 (1 in 6) and 0.39 (1 in 3) respectively.

2. **Weighted probability** — Given data on male and female students (30%/70% split, different handwashing rates), what is the probability that the next person to enter the bathroom washes their hands? Result: 77%.

3. **Applied probability** — How many rolls of paper towels does a 1,500-student school need per week, given gendered usage rates, feet per use, and handwashing probabilities? Result: 164 rolls.

## Concepts

- Simple probability: `numSuccesses / numPossibles`
- Compound probability: `p^n` for n independent trials
- Weighted (total) probability: summing `P(event | group) × P(group)` across groups
- Translating probability calculations into resource planning

## Repository Structure

```
(6) Probability/
├── README.md
└── src/                            ← Private submodule (code and data)
    ├── handWash.ipynb              ← Probability analysis notebook
    └── bathroomUse.csv             ← Student bathroom usage and handwashing rate data
```
