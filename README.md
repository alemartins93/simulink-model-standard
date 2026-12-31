# Simulink Model Standard

A reusable agent skill for creating, editing, reviewing, and documenting MATLAB/Simulink models with a consistent engineering readability and presentation standard.

The standard prioritizes reading every sheet like a book (left to right, top to bottom), meaningful `<name>_<unit>` naming, cyan Inports and orange Outports, light-blue solid-border `Inputs` / `Calculation` / `Outputs` Simulink Areas (including `FCClib` drawing-page margins), portrait block proportions, zero signal-line bending or overlapping via disciplined `Goto`/`From` routing, virtual-subsystem modularization, explanatory text boxes, transparent native-block equations, and evidence-based validation.

## Installation

### Antigravity (Project-Scoped or Global)

```powershell
# Project-scoped (checked into a workspace)
git clone https://github.com/alemartins93/simulink-model-standard.git ".\.agents\skills\simulink-model-standard"

# Global on this computer
git clone https://github.com/alemartins93/simulink-model-standard.git "$env:USERPROFILE\.gemini\config\skills\simulink-model-standard"
```

### Codex

```powershell
git clone https://github.com/alemartins93/simulink-model-standard.git "$env:USERPROFILE\.codex\skills\simulink-model-standard"
```

Start a new session after installation so the skill is discovered.

## Usage

The agent applies the skill automatically whenever a task creates, edits, generates, refactors, reviews, validates, or documents a Simulink model or a MATLAB script that builds one.

## Repository contents

- `SKILL.md` — skill trigger and operating instructions.
- `references/Simulink_Model_Standard.md` — complete modelling and presentation standard.
- `agents/openai.yaml` — Codex interface metadata.

The detailed reference is authoritative when a summary and a detailed rule differ.
