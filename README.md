# Simulink Model Standard

A reusable Codex skill for creating, editing, reviewing, and documenting MATLAB/Simulink models with a consistent engineering and presentation standard.

The skill requires native Simulink blocks, separate initialization scripts, transparent calculations, disciplined left-to-right layouts, readable subsystem and signal names, standardized port colors, and evidence-based validation.

## Installation

Clone the repository into your personal Codex skills directory:

```powershell
git clone https://github.com/alemartins93/simulink-model-standard.git "$env:USERPROFILE\.codex\skills\simulink-model-standard"
```

Start a new Codex task after installation so the skill is discovered.

## Usage

Codex should apply the skill automatically whenever a task creates, edits, generates, refactors, reviews, validates, or documents a Simulink model or a MATLAB script that builds one.

It can also be invoked explicitly with:

```text
$simulink-model-standard
```

## Repository contents

- `SKILL.md` — skill trigger and operating instructions.
- `references/Simulink_Model_Standard.md` — complete modelling and presentation standard.
- `agents/openai.yaml` — Codex interface metadata.

The detailed reference is authoritative when a summary and a detailed rule differ.
