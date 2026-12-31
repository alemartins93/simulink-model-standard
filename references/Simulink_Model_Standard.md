# Simulink Model Standard

Use this standard for every Simulink project unless the project explicitly
states otherwise. Treat **shall** rules as acceptance requirements. Record any
authorized exception in the project documentation and final verification
report.

> **Core Principle — Engineering Readability First:**
> The major driver for creating a Simulink model is **engineering readability**.
> Any engineer shall be able to understand the calculation workflow and
> algorithm by reading every sheet like a book: **from left to right, and from
> top to bottom**.

---

## 1. Native and transparent implementation

1. Use native Simulink blocks (or project-authorized deterministic library
   blocks such as `FCClib`) for model calculations. Do not use MATLAB Function,
   Interpreted MATLAB Function, S-Function, or embedded-code blocks to hide
   model equations.
2. Keep equations visible as connected blocks. Do not put complex calculations
   or compound expressions in block-dialog value fields.
3. In dialog fields that define a value or expression, use only:
   - a reference to a parameter defined in the separate initialization script,
     project `_par.m` function, or Data Dictionary;
   - an ordinary mathematical/structural constant required by the algorithm
     (such as `0.5` in dynamic pressure or a mandatory fixed initial condition)
     or a simple, explicit unit conversion such as `pi/180`, `180/pi`, or `1e-3`.
4. Structural dialog settings remain permitted, including Sum input signs,
   Product multiplication modes, matrix dimensions, and selected math
   operators. They shall select block behavior, not conceal a compound
   equation.
5. Prefer the dedicated Simulink (or approved library) math block whenever one
   represents the operation. In particular, use applicable quaternion,
   direction-cosine matrix, coordinate/axes transformation, Matrix Multiply,
   Matrix Sum, Dot Product, Cross Product, Product, Math Function, Trigonometric
   Function, and related blocks instead of recreating the operation in a dialog
   or code block.
6. If a specialized block is unavailable in the installed products, compose
   the operation from transparent native primitives and document the
   substitution. Do not fall back to hidden MATLAB code.
7. Give every parameter a descriptive name. Avoid unexplained numeric constants
   and repeated literal values.

---

## 2. Initialization and configuration

1. Maintain a separate model initialization or parameter script/function (and/or
   Data Dictionary). Do not depend on an undocumented interactive base
   workspace.
2. For every model parameter, document its purpose, units, default value,
   expected dimensions, and source or derivation.
3. Make configuration choices parameters evaluated during initialization or
   model compilation. Do not implement a configuration choice as runtime
   discontinuous signal logic unless runtime switching is itself a stated model
   requirement.
4. Keep selectable sensors or features independently parameterized so one model
   can support the required combinations without manual structural rewiring.
5. In continuous small-signal or frequency-analysis models, disable a sensor or
   feature through a continuous parameterization such as zero fusion weight.
   Do not add runtime Switch logic solely for configuration.

---

## 3. Sheet structure, modularization, and Simulink Areas

1. **Book-like reading order:** Organize every diagram level strictly from
   **left to right, top to bottom**:
   - **Left:** Inports (`Inputs` area)
   - **Middle:** Calculations (`Calculation` area(s))
   - **Right:** Outports (`Outputs` area)
2. **Mandatory Simulink Areas:** On every nontrivial diagram level, create
   aligned `Simulink.Area` objects styled in **light blue with solid black
   borders/corners**:
   - an `Inputs` area enclosing all Inports (and their local `Goto` tags on
     complex sheets);
   - an `Outputs` area enclosing all Outports (and their local `From` tags on
     complex sheets);
   - one or more dedicated `Calculation` areas enclosing the algorithm logic.
3. **Subdividing Calculations:** Complex calculation sections shall be
   subdivided into clearly titled sub-areas, each named with a short, meaningful
   description of its functional stage (for example, `Calculation - Dynamic
   Pressure`, `Calculation - Gain Scheduling`, `Calculation - Saturation Sync`).
4. **Cohesive sheet composition & spacing:** Together, the `Inputs`,
   `Calculation`, and `Outputs` areas shall form a balanced visual sheet with
   consistent spacing between areas and clean internal clearance so no block,
   label, or line touches an area boundary.
5. **`FCClib` Engineering Drawing Page margin:** Inside `FCClib` models and
   libraries, maintain a clean, reasonable margin between all Simulink Areas
   and the `FCClib` Engineering Drawing Page inner drafting border (as well as
   full clearance from the bottom-right Title Block exclusion zone).
6. **Modularization & sheet size discipline:**
   - Always consider moving complex calculations into a separate subsystem to
     improve readability.
   - Avoid creating excessively large sheets. While a large sheet is
     occasionally unavoidable for dense top-level routing, keep calculation
     sheets compact and readable by modularizing into **virtual subsystems**
     (or atomic subsystems where execution/codegen boundaries require them).
   - Keep each subsystem focused on one clear responsibility.
7. **Explanatory text boxes (Annotations):** Whenever possible, include clean,
   concise text boxes (Simulink Annotations or `FCClib` Sheet Notes) explaining:
   - the purpose, scope, and assumptions of the subsystem itself;
   - the intent, equations, or sign/unit conventions of key calculation stages.
   Place text boxes cleanly inside their relevant area or header without
   overlapping any block, port label, or signal line.

---

## 4. Naming, block orientation, sizes, and colors

1. **Meaningful naming everywhere:** Every subsystem, Inport, Outport,
   important signal, `Goto`/`From` tag, Simulink Area, and notable calculation
   block shall have a meaningful name corresponding directly to the physical or
   logical variable. Generic names such as `In1`, `Out1`, `Signal1`, `Sub1`, or
   `Gain1` are strictly forbidden.
2. **Explicit `_unit` naming convention:** Important signals and ports shall
   carry a meaningful variable name; whenever a signal has a physically
   important unit, append `_<unit>` (for example, `airspeed_tas_m_s`,
   `roll_cmd_rad`, `pitch_rate_rad_s`, `qbar_Pa`, `alt_baro_m`).
3. **Standardized port colors:**
   - Color every **Inport** block **cyan**.
   - Color every **Outport** block **orange**.
4. **Inport/Outport sizing & visibility:** Keep Inport and Outport blocks at
   the standard Simulink/library default size (do not stretch or shrink them)
   and keep their block names visible at all times.
5. **Portrait block orientation:** Prioritize **portrait orientation** for
   blocks (**width < height**) wherever block geometry allows, as taller,
   narrower blocks yield cleaner horizontal signal alignment and a less
   cluttered diagram.
6. **Balanced block size and spacing:** Pay close attention to block dimensions
   and inter-block spacing. Blocks shall never be excessively large or
   excessively small:
   - Resize Subsystem blocks so their title and all Inport/Outport labels on the
     icon are completely readable with comfortable clearance.
   - Modestly increasing block height to keep direct signal lines straight and
     horizontal is permitted, provided the block is not stretched excessively.
   - Keep Gain blocks compact; hide routine block names (`ShowName = 'off'`) and
     display the live calculation below via `AttributesFormatString` (e.g.,
     `%<Gain>` or `y = %<Gain> * u`).
   - Size every `Goto` and `From` block so its full tag name is completely
     visible without clipping or truncation.
7. **Block name visibility:** Hide routine elementary block names
   (`ShowName = 'off'`) while keeping meaningful internal block names for
   scripts and traceability. Keep `ShowName = 'on'` for Subsystem blocks,
   Inports, Outports, and key calculations whose names communicate design
   intent.

---

## 5. Signal lines, routing, and Goto/From discipline

1. **Zero bending and zero overlapping (strictly forbidden):**
   - Signal lines **shall never overlap** blocks, annotations, areas, or other
     signal lines, and **shall never cross** each other.
   - Signal line **bending, hooks, staircase jogs, and zigzags are strictly
     forbidden** on calculation sheets. Every direct line between blocks shall
     be clean, straight, and horizontal.
2. **Direct connections for simple chains:** For simple left-to-right
   calculations, prioritize direct horizontal signal connections. Align port
   heights before routing; modestly stretching an adjacent block's height to
   preserve a straight horizontal line is acceptable as long as the block stays
   well-proportioned.
3. **Mandatory `Goto`/`From` when complexity grows:** Whenever a direct line
   would have to bend, route around a block, cross another line, or span a long
   distance, replace the line with matching `Goto`/`From` blocks using local
   scope (`TagVisibility = 'local'`).
4. **Fanout ≥ 2 rule of thumb:** If a signal is consumed **2 or more times** on
   the same calculation level, use a `Goto` block at the signal source and
   dedicated `From` blocks at each destination rather than branching lines
   across the sheet.
5. **Complex sheet I/O rule:** On complex sheet levels, place `Goto` blocks
   immediately on **all Inports** (inside the `Inputs` area) and `From` blocks
   immediately on **all Outports** (inside the `Outputs` area) so calculation
   areas remain completely free of long cross-sheet wiring.
6. **Unambiguous ownership:** Every `Goto`/`From` tag shall exactly match the
   meaningful signal name (including `_<unit>` where applicable) so source and
   destination ownership are immediately obvious.

---

## 6. Sum and operator presentation

1. Select the Sum block icon shape that produces the cleanest straight-line
   routing. A rectangular/portrait Sum block is strongly preferred whenever it
   keeps input lines straight, horizontal, and evenly spaced.
2. For a round Sum block (when used on very simple two-input nodes), use the
   `|` character in the `Inputs` sign string when needed to preserve clean port
   spacing.
3. Arrange Product, Matrix, Dot Product, Cross Product, quaternion, and
   coordinate-conversion blocks so their input order is visually evident. Label
   signals explicitly where operand order or frame convention could be
   ambiguous.

---

## 7. Time-domain and analysis rules

1. Prefer continuous-time blocks for continuous analysis models, and explicit
   fixed-step discrete blocks (with explicit `Rate Transition` blocks across
   sample-rate boundaries) for embedded flight-control models.
2. Do not place discontinuous constructs in a small-signal or
   frequency-analysis path, including Switch, Relay, Saturation, Dead Zone,
   Quantizer, Hit Crossing, resets, enabled/triggered subsystems, sign-based
   logic, wrapping, or event-driven state changes.
3. Define and document the operating point used for linearization. State all
   frozen parameters and omitted nonlinear, scheduling, reset, clipping, and
   fault/event behaviors.
4. Describe an analysis realization according to its actual boundary. Do not
   present a frozen-time or continuous small-signal model as flight-code or
   production-code equivalence.

---

## 8. Verification and acceptance checklist

Before delivery, perform and report all applicable checks:

1. Run the initialization/parameter sync script from a clean state, then load
   and update/compile the model without unresolved variables or errors.
2. Simulate the nominal case and all required configurations/modes.
3. Confirm calculations use only allowed native (or project-authorized library)
   blocks with no hidden MATLAB Function/S-Function equations.
4. Review calculation-bearing dialog fields to confirm no concealed compound
   expressions exist.
5. Confirm dedicated math blocks are used for applicable quaternion, DCM,
   vector, and matrix operations.
6. Visually inspect the top level and every subsystem sheet to verify:
   - left-to-right, top-to-bottom book-like readability;
   - light-blue, solid-black-bordered `Inputs`, `Calculation` (with functional
     subdivisions as needed), and `Outputs` areas forming a well-spaced sheet
     (with proper inner margin inside `FCClib` Engineering Drawing Pages);
   - **zero line overlaps, zero line crossings, and zero unnecessary line bends**;
   - `Goto`/`From` used for signals with fanout ≥ 2 and on all Inports/Outports
     of complex sheets;
   - portrait block proportions (`width < height`) and balanced block sizing &
     spacing (neither excessively large nor excessively small);
   - compact, modular sheet sizes using virtual subsystems where appropriate;
   - explanatory text boxes describing the subsystem and key calculations.
7. Confirm all Inports are **cyan**, all Outports are **orange**, all ports
   remain at default size, and all port names are visible and meaningful (with
   `_unit` suffixes where applicable; zero `In1`/`Out1`/`Signal1` names).
8. Confirm Subsystem names and icon port labels are fully visible; routine block
   names are hidden; and meaningful names exist for all signals, subsystems,
   areas, and `Goto`/`From` tags (no truncated tags).
9. Confirm Gain blocks are compact with live calculation annotations below them
   and Sum blocks have clean straight-line input alignment.
10. For linearization tasks, verify and report input, output, and state
    dimensions and the operating point (using `[A,B,C,D] = linmod(mdl);
    sys = ss(A,B,C,D);` where `linmod` is used).
11. Save and reopen the delivered model to verify all layout, area styling,
    annotations, and references are preserved.

---

## 9. Reproducible deliverables

Unless the task explicitly narrows the deliverables, provide:

- the generated or edited `.slx`/`.mdl` model (and library/wrapper files);
- the separate documented initialization/parameter script (`_par.m` / Data
  Dictionary);
- the source build/regeneration script when the model is generated by code;
- a short usage note covering initialization, configuration, regeneration,
  analysis, and known model boundaries;
- concise validation evidence and any authorized deviations from this standard.
