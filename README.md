# Legal Office App

`legal-office-app` is the base application package for Legal Office matter operations. It is the dependency anchor future Legal Matter Packs should use before adding matter-specific workflows or document sets.

## Purpose

The app defines shared legal-office foundations:

- base matter structure and matter status vocabulary;
- base legal case/matter view links;
- base document categories;
- base task and deadline workflow;
- base client request workflow;
- base review gate concept;
- base controlled AI boundary policy;
- base Store listing metadata for the Legal Office solution.

## Required modules

- Documents
- BPM
- CRM
- Calendar
- Legal

## Optional modules

- Communication
- ai-module
- Risk
- Finance
- Accounting
- HR

## Dependency policy for future matter packs

Future Legal Matter Packs should declare `legal-office-app` as their package dependency. Matter-specific packs should inherit the review gate and AI boundary policy from this base app instead of redefining or bypassing it.

## Safety boundaries

This package supports regulation-aware legal-office operations and controlled workflows. It does not provide legal advice, autonomous legal decision-making, certification or final legal determinations, live court e-filing, or live trust-account movement. External-use documents, deadlines, client requests, billing handoffs, and filing handoffs require human review by the appropriate legal-office owner.
