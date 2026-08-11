# Simulink Model Standard

Use this standard for every Simulink project unless the project explicitly
states otherwise. Treat **shall** rules as acceptance requirements. Record any
authorized exception in the project documentation and final verification
report.

## 1. Native and transparent implementation

1. Use native Simulink blocks for model calculations. Do not use MATLAB
   Function, Interpreted MATLAB Function, S-Function, or embedded-code blocks
   to hide model equations.
2. Keep equations visible as connected blocks. Do not put complex calculations
   or compound expressions in block-dialog value fields.
3. In dialog fields that define a value or expression, use only:
   - a reference to a variable defined in the separate initialization script;
   - a simple, explicit unit conversion such as `pi/180`, `180/pi`, or `1e-3`.
4. Structural dialog settings remain permitted, including Sum input signs,
   Product multiplication modes, matrix dimensions, and selected math
   operators. They shall select block behavior, not conceal a compound
   equation.
5. Prefer the dedicated Simulink math block whenever one represents the
   operation. In particular, use applicable quaternion, direction-cosine
   matrix, coordinate/axes transformation, Matrix Multiply, Matrix Sum, Dot
   Product, Cross Product, Product, Math Function, Trigonometric Function, and
   related native blocks instead of recreating the operation in a dialog or
   code block.
6. If a specialized block is unavailable in the installed products, compose
   the operation from transparent native Simulink primitives and document the
   substitution. Do not fall back to hidden MATLAB code.
7. Give every parameter a descriptive workspace name. Avoid unexplained numeric
   constants and repeated literal values.

## 2. Initialization and configuration

1. Maintain a separate model initialization script. Do not depend on an
   undocumented interactive base workspace.
2. For every model parameter, document its purpose, units, default value,
   expected dimensions, and source or derivation in that script.
3. Make configuration choices parameters evaluated during initialization or
   model compilation. Do not implement a configuration choice as runtime
   discontinuous signal logic unless runtime switching is itself a stated model
   requirement.
4. Keep selectable sensors or features independently parameterized so one model
   can support the required combinations without manual structural rewiring.
5. In continuous small-signal or frequency-analysis models, disable a sensor or
   feature through a continuous parameterization such as zero fusion weight.
   Do not add runtime Switch logic solely for configuration.

## 3. Diagram structure and areas

1. Organize every nontrivial diagram level from left to right: Inports on the
   left, calculations in the middle, and Outports on the right.
2. Create aligned Simulink Area objects for these regions. Name them `Inputs`,
   `Calculation - <function>` (or another precise calculation name), and
   `Outputs`. A diagram may contain multiple calculation areas when this makes
   functional stages clearer.
3. Size and align the areas consistently. Keep all member blocks inside their
   intended area without touching the area boundary.
4. Keep each subsystem focused on one responsibility. Use descriptive names;
   add numbering only when it communicates a real execution or signal-flow
   sequence.
5. Leave enough white space to read ports, tags, important calculation names,
   and annotations without crowding.

## 4. Block names, sizes, and colors

1. Hide routine block names by setting `ShowName` off. Keep names visible for:
   - Subsystem blocks;
   - important calculations whose names communicate model intent;
   - Inport and Outport blocks, as required below.
2. Keep all block objects descriptively named internally even when their names
   are hidden.
3. Create Inport and Outport blocks at the Simulink library default size and do
   not resize them. Keep their block names visible at all times.
4. Color every Inport block orange and every Outport block cyan.
5. Resize each Subsystem block so that its name and all Inport/Outport labels on
   the subsystem icon are fully visible. Preserve adequate clearance around
   the block.
6. Keep Gain blocks compact. Hide the routine Gain block name and show the exact
   calculation below the block using the block annotation property
   `AttributesFormatString`. Use an expression such as
   `y = %<Gain> * u` so the displayed calculation follows the configured Gain
   parameter. Adapt the annotation for the selected multiplication convention
   and signal meaning.
7. Size every Goto and From block so its complete tag/signal name is visible.
   Never deliver a clipped or truncated tag.
8. Use descriptive port, signal, tag, area, subsystem, and important-calculation
   names. Avoid unexplained abbreviations.

## 5. Lines and routing

1. Use a clear left-to-right signal flow. Align connected port heights before
   routing lines.
2. Make Inport-to-Subsystem and Subsystem-to-Outport connections straight and
   horizontal wherever possible. Resize or reposition the Subsystem before
   accepting a bend in one of these connections.
3. Do not leave avoidable sharp turns, short staircase segments, hooks, or
   zigzags in signal lines. Prefer one long straight segment. When a bend is
   unavoidable, use the minimum number of clean orthogonal segments with ample
   spacing.
4. Do not overlap blocks, annotations, areas, or signal lines. Do not cross
   signal lines.
5. Route feedback and long-distance signals with clearly named Goto/From blocks
   when a direct line would cross the diagram or require awkward turns. Use the
   narrowest appropriate tag visibility.
6. Do not use Goto/From blocks to disguise unclear signal ownership. Keep the
   source and destination areas unambiguous.
7. Place branch points deliberately and keep branches short, aligned, and easy
   to trace.

## 6. Sum and operator presentation

1. Select the Sum block icon shape that gives the cleanest readable routing. A
   square/rectangular Sum block is preferred when it avoids awkward line entry
   or crowding.
2. For a round Sum block, use the `|` character in the `Inputs` sign string when
   needed to introduce port-position spacing or skip an unwanted icon position.
   Keep the remaining signs and their signal mapping explicit.
3. Arrange Product, Matrix, Dot Product, Cross Product, quaternion, and
   coordinate-conversion blocks so their input order is visually evident. Add
   signal names where order or frame convention could be ambiguous.

## 7. Time-domain and analysis rules

1. Prefer continuous-time blocks for continuous analysis models.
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

## 8. Verification and acceptance

Before delivery, perform and report all applicable checks:

1. Run the initialization script from a clean state, then load and update or
   compile the model without unresolved variables or errors.
2. Simulate the requested nominal case and each required configuration.
3. Confirm calculations use only allowed native blocks and that prohibited
   MATLAB Function/S-Function-style blocks are absent.
4. Review calculation-bearing dialog fields for compound expressions. Confirm
   every value is a workspace-variable reference or an allowed explicit unit
   conversion.
5. Confirm dedicated math blocks are used for applicable quaternion, axes/DCM,
   vector, and matrix operations.
6. Inspect the top level and every subsystem visually. Confirm named areas,
   left-to-right grouping, whitespace, alignment, no overlap/crossing, no
   avoidable sharp turns, and straight port-to-subsystem routing.
7. Confirm Inport/Outport blocks remain at default size, names are visible, and
   colors are orange/cyan respectively.
8. Confirm Subsystem names and icon port labels are fully visible; routine block
   names are hidden; and important calculation names remain visible.
9. Confirm every Goto/From tag is fully visible and every Gain block is compact
   with an exact calculation annotation below it.
10. Confirm Sum block shapes and any `|` port-position spacing produce clear,
    correctly mapped inputs.
11. For linearization tasks, verify and report input, output, and state
    dimensions and the operating point. In MATLAB versions where `linmod` is
    used, call `[A,B,C,D] = linmod(mdl); sys = ss(A,B,C,D);` rather than
    `ss(linmod(mdl))`.
12. Save and reopen the delivered model to ensure its layout and references are
    preserved.

## 9. Reproducible deliverables

Unless the task explicitly narrows the deliverables, provide:

- the generated or edited `.slx`/`.mdl` model;
- the separate documented initialization/parameter script;
- the source build/regeneration script when the model is generated by code;
- a short usage note covering initialization, configuration, regeneration,
  analysis, and known model boundaries;
- concise validation evidence and any authorized deviations from this standard.
