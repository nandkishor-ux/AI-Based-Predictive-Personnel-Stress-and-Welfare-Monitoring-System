# Responsible use and validation boundaries

## Intended use

This repository is an academic prototype demonstrating a predictive workflow using a public proxy dataset. It is suitable for engineering exploration, reproducibility work, and discussion of model limitations. It is not a validated operational personnel-monitoring product.

## What the current data can and cannot support

The README states that the model was trained on a general tech-workforce dataset because the official SIH26186/MHA dataset was not available to the project. That means the reported relationships and model metrics do not establish validity for uniformed forces or any other population with different roles, workloads, organizational structures, and support systems.

The model's output is a proxy-dataset estimate. It is not a clinical assessment, diagnosis, or objective measure of an individual's fitness, resilience, loyalty, or suitability.

## Prohibited or inappropriate uses

Do not use this prototype or its scores as the sole or decisive basis for:
- hiring, promotion, discipline, termination, or performance ranking;
- fitness-for-duty, deployment, assignment, or security-clearance decisions;
- identifying or penalizing individuals who seek help or report stress;
- clinical diagnosis, treatment selection, or emergency triage.

Do not infer an individual's mental-health status from a model score.

## Conditions before any real-world pilot

A future pilot should not begin until the responsible organization has completed, at minimum:

1. Legal, ethics, and institutional review appropriate to the setting.
2. A clear purpose, data-flow map, retention policy, and documented access controls.
3. Data minimization and protection against unauthorized disclosure or secondary use.
4. Validation on representative, appropriately governed data from the intended population.
5. Subgroup error analysis and assessment of disparate impact.
6. Calibration and uncertainty analysis, not just a single regression metric.
7. Independent review by domain experts and affected stakeholders.
8. A human-centered process for contesting or correcting data and outputs.
9. A prohibition on automated adverse decisions based on model outputs.
10. A support-first response protocol that protects confidentiality and does not punish help-seeking.

## Communication guidance

When showing a prediction, display the prototype status, data provenance, limitations, and uncertainty alongside the value. Avoid presenting the score as a definitive label. A human reviewer should understand what features contributed and should be able to disregard the prediction.

## Project reporting

Keep the following distinctions explicit in reports and demos:
- proxy dataset versus the intended operational population;
- offline test metrics versus real-world predictive validity;
- model association versus causation;
- prediction versus diagnosis;
- prototype demonstration versus deployment readiness.

These safeguards do not make the current model operationally valid; they define minimum questions that must be resolved before considering any future deployment.
