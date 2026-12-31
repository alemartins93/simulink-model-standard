---
name: simulink-model-standard
description: >-
  Apply the mandatory Simulink modelling and presentation standard to any task
  that creates, edits, generates, refactors, reviews, validates, or documents
  Simulink .slx or .mdl models and MATLAB scripts that build them. Prioritizes
  engineering readability (left-to-right, top-to-bottom book-like flow),
  cyan Inports and orange Outports, light-blue solid-border Simulink Areas
  (with FCClib sheet margins), portrait block proportions, zero line bending
  or overlapping via disciplined Goto/From routing, meaningful _unit naming,
  virtual-subsystem modularization, explanatory text boxes, native transparent
  equations, and evidence-based validation.
---

# Simulink Model Standard

Treat this skill as the default mandatory baseline for Simulink work. Read
[references/Simulink_Model_Standard.md](references/Simulink_Model_Standard.md)
completely before creating, editing, reviewing, or validating a model.

**Primary Principle:** Engineering readability is the major driver of every
Simulink model. Any engineer must be able to read every diagram level like a
book—**from left to right, top to bottom**—and immediately understand the
calculation workflow and algorithm.

## Apply the workflow

1. Identify the requested model purpose, installed MATLAB/Simulink release and
   products, operating point, solver/time-domain needs, interfaces, and required
   configurations. Record explicit project exceptions to the standard (e.g.,
   `FCClib` DO-331 libraries or `<FU>_par.m` parameter conventions).
2. Inspect existing models, build scripts, initialization/parameter scripts, and
   project conventions before changing them. Preserve unrelated user work.
3. Keep tunable parameters out of hard-coded magic numbers (use a dedicated
   initialization script or project `_par.m` / Data Dictionary with clear
   descriptions, units, defaults, and derivations).
4. Implement equations transparently with visible native (or approved library)
   Simulink blocks. Keep equations out of MATLAB Function/S-Function blocks and
   out of compound dialog expressions.
5. Structure every diagram level like a clean engineering sheet:
   - **Left:** `Inputs` area (light blue, solid black border) with **cyan** Inports.
   - **Middle:** `Calculation` area(s) (light blue, solid black border, cleanly
     subdivided and titled by functional stage).
   - **Right:** `Outputs` area (light blue, solid black border) with **orange** Outports.
   - Maintain uniform inter-area spacing, and in **`FCClib`** models keep a clean
     margin between all areas and the `FCClib` Engineering Drawing Page inner
     border and Title Block exclusion zone.
   - Prefer **portrait** block orientation (`width < height`), balanced block
     sizing and spacing, and meaningful names everywhere (`<name>_<unit>` when
     the unit matters; never generic `In1`/`Out1`/`Signal1`).
   - Keep signal lines strictly straight without bends or overlaps (forbidden at
     all times): use direct horizontal lines for simple chains, use `Goto`/`From`
     whenever a signal fans out **2 or more times** or would bend/cross, and put
     `Goto`/`From` on **all Inports and Outports** on complex sheet levels.
   - Modularize complex calculations into **virtual subsystems** (or dedicated
     subsystems) to avoid excessively large sheets, and include **explanatory
     text boxes** describing each subsystem and its key calculations.
6. Validate from a clean initialization state. Load, update/compile, and
   simulate the model; exercise required configurations; inspect every diagram
   level visually; and run task-specific checks (compliance audit, coverage,
   linearization, etc.).
7. Fix all standard violations before delivery. Report objective verification
   evidence and list any deliberate exception with its reason.

## Preserve transparency

- Keep all block objects descriptively named internally even when `ShowName` is
  off; model-generation and validation scripts must remain readable.
- Do not replace a visible block calculation with hidden code merely to reduce
  block count or diagram size.
- Do not claim equivalence to production or flight code when the model is an
  abstraction, frozen-time model, small-signal realization, or analysis model.
- Let explicit user or project requirements override this skill only where they
  conflict. Apply every nonconflicting rule and document the exception.

## Deliver reproducibly

Unless the requested scope explicitly excludes them, deliver the model, its
separate parameter/initialization script, any source build/regeneration script,
and a short usage note covering initialization, configuration, regeneration,
and verification. Never rely on an undocumented base-workspace state.
