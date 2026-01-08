# Bayesian Inference Engine for Blood-Type Reasoning

Probabilistic AI · Decision Support · Bayesian Networks · Exact Inference

This project implements a **probabilistic inference engine** for reasoning about ABO blood types using **Bayesian networks and exact variable elimination**, built entirely from scratch in Python.

The system models **uncertainty, incomplete information, and noisy test results**, reflecting real-world decision-support scenarios in healthcare and diagnostics.

---

## Problem Statement
Given:
- Family relationships (parent–child)
- Country-dependent allele frequencies
- Partial or noisy blood test results

The goal is to infer **posterior probability distributions** over blood types for queried individuals.

---

## Approach

### Probabilistic Modeling
- Modeled genotype and phenotype relationships using Bayesian networks
- Incorporated:
  - Allele priors
  - Mendelian inheritance
  - Deterministic genotype → phenotype mapping
  - Noisy and ambiguous test results

### Inference
- Implemented **factor graphs**
- Performed **exact inference using variable elimination**
- Normalized posterior distributions
- Supported multiple query and evidence types

### Engineering Choices
- No external probabilistic libraries
- Explicit factor construction and manipulation
- Deterministic, testable inference pipeline

---

## Key Skills Demonstrated
- Bayesian reasoning under uncertainty
- Exact inference (variable elimination)
- Probabilistic graphical models
- Healthcare-oriented decision modeling
- Clean, dependency-free Python engineering

---

## Use Cases
- Clinical decision support systems
- Risk modeling and diagnostics
- Explainable AI for healthcare
- Probabilistic reasoning engines
