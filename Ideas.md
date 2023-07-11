Welcome to the R for Epidemiology wiki!
================

<!-- Ideas.md is generated from Ideas.qmd Please edit that file -->

# For the structure of epi chapters

- Example 1. Ideal circumstances
- Example 2. More realistic circumstances
- At the end of every chapter:
  - What questions should I be asking myself if I’m considering this
    design/analysis?
  - Where to turn next?
- Start and end each chapter with major takeaways. I hate having to flip
  around the book.
- If you reference tables or graphics again, show them again. I hate
  having to flip around the book.

# Other texts/resources to use for inspiration

- **Modern Epidemiology**:
  https://shop.lww.com/Modern-Epidemiology/p/9781451193282

- **Hernan’s Causal inference book (What If):** This book really should
  be the book we use for Epi III. Unfortunately, it is just beyond the
  reach of most of our MPH students. I say that without any judgment. It
  would have definitely been beyond my reach as an MPH student. I think
  my job is to read it, digest it, and create a simplified, applied
  version that I can use (with R4Epi) for our Epi III text.

- **Statistical Modeling: A Fresh Approach:** I particularly like how
  Daniel Kaplan descibes models.

# R half of the book

## VII Presenting Results

Introduction to presenting results Effectively presenting your results
Effectively using tables to present your results Creating tables with R
and Microsoft Word Creating HTML tables Effectively using figures to
present your results Creating figures for publication and presentation

# Epidemiology half of the book

## Overview of Epidemiology

- Introduction to Epidemiology
  - Intro to the field of epi
  - Basic vocabulary (but don’t overwhelm here). Just what they need to
    get started. You can introduce more vocabulary as it comes up later.
    - Intro to description, prediction, and causation. Don’t get deep
      into causation here.
    - Compare to the ladder of causation
  - Goals of epidemiologic analysis
    - Basic descriptive measures
    - Measures of occurrence
    - Measures of association
    - Statistical modeling
    - Predictive analytics
    - Causal effect estimation

## Overview of study designs

- Experimental vs. observational
- Basic types of observational (e.g., prospective cohort only). There
  will be another round of study design that talks about variations on
  the basic designs.
- We will go into a lot more detail later in the book for each of these
  designs. But for now, just learned that these are the major classes of
  study designs we use in epidemiology and some other key defining
  characteristics.
- List them all - including quasi-experimental, ecological, systematic
  review and meta-analysis.

## Overview of measurement

- Intro and review.
  - A bunch of different names for measures
  - Proportion, rate, risk, etc.
  - Descriptive measures. Mean, standard deviation
- Basic measures calculated from 2x2 tables

Measures of occurrence and association \* Relative risk, risk ratio
(Szklo, sec. 3.2.1) \* Odds ratio, relative odds, probability odds
ratios (Szklo, sec. 3.2.1) \* Attributable risk, attributable fraction,
excess fraction, absolute risk reduction (Szklo, sec. 3.2.2) \* Percent
attributable risk, efficacy (Szklo, sec. 3.2.2) \* Number need to treat,
number needed to harm (Szklo, sec. 3.2.2) \* Absolute risk reduction
(Szklo, sec. 3.2.2) \* Population attributable risk (Szklo, sec. 3.2.2)
\* Percent population attributable risk (Szklo, sec. 3.2.2) \* Point
prevalence rate ratio (Szklo, sec. 3.3)

Add a discussion of what models (Daniel Kaplan’s version) are.

## Measurement of event occurrence

## Measurement of association

- Linear regression
  - Show what happens with departures from model assumptions (possibly
    with a Shiny app).
- Logistic regression
- Cox regression
- Mixed Effects models
- GEE

## Examples

Examples for R4Epi: Injuries, Alzheimer’s, smoking and cancer, food
poison, flu, randomized intervention, NHANES or BRFSS. Just carry them
repeatedly throughout the book.
