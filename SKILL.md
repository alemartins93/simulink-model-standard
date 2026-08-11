---
name: simulink-model-standard
description: Apply the mandatory Simulink modelling and presentation standard to any task that creates, edits, generates, refactors, reviews, validates, or documents Simulink .slx or .mdl models and MATLAB scripts that build them. Enforce native-block equations, separate initialization parameters, transparent calculations, clean left-to-right area layout, port colors and naming, disciplined routing geometry, and evidence-based validation. Use for every project that demands a Simulink model unless the user explicitly overrides a rule.
---

# Simulink Model Standard

Treat this skill as the default mandatory baseline for Simulink work. Read
[references/Simulink_Model_Standard.md](references/Simulink_Model_Standard.md)
completely before creating, editing, reviewing, or validating a model.

## Apply the workflow

1. Identify the requested model purpose, installed MATLAB/Simulink release and
   products, operating point, solver/time-domain needs, interfaces, and required
   configurations. Record explicit project exceptions to the standard.
2. Inspect existing models, build scripts, initialization scripts, and project
   conventions before changing them. Preserve unrelated user work.
3. Create or update a separate initialization script. Put every tunable value
   there with a description, unit, default, and source or derivation.
4. Implement equations with visible native Simulink blocks. Keep calculations
   out of MATLAB Function/S-Function blocks and out of complex dialog
   expressions. Prefer the dedicated Simulink math block for each operation.
5. Lay out the top level and every nontrivial subsystem according to the
   standard: named Inputs, Calculation, and Outputs areas; straight
   left-to-right flow; compliant names, colors, sizes, annotations, and routing.
6. Validate from a clean initialization state. Load, update/compile, and
   simulate the model; exercise required configurations; inspect every diagram
   level visually; and run task-specific analysis such as linearization when
   requested.
7. Fix all standard violations before delivery. Report objective verification
   evidence and list any deliberate exception with its reason.

## Preserve transparency

- Keep block objects descriptively named internally even when `ShowName` is
  off; model-generation and validation scripts must remain readable.
- Do not replace a visible native-block calculation with code merely to reduce
  block count or diagram size.
- Do not claim equivalence to production or flight code when the model is an
  abstraction, frozen-time model, small-signal realization, or analysis model.
- Let explicit user or project requirements override this skill only where they
  conflict. Apply every nonconflicting rule and document the exception.

## Deliver reproducibly

Unless the requested scope explicitly excludes them, deliver the model, its
separate initialization script, any source build/regeneration script, and a
short usage note covering initialization, configuration, regeneration, and
verification. Never rely on an undocumented base-workspace state.
