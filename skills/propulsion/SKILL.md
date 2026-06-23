---
name: propulsion
description: Apply rocket propulsion domain knowledge when working on engine design, combustion analysis, feed systems, injectors, nozzles, turbopumps, pressurization, thrust vector control, reaction control systems, or propulsion test and analysis tasks.
---

# Propulsion Engineering Knowledge Base

This skill provides domain context for rocket propulsion work. Sean Bowman is the SME.
Add knowledge to this file as new things are learned, corrected, or formalized.

## How to Update This Skill

When working on propulsion tasks and you (Sean) provide corrections, new information, or
refined understanding:
1. Note it in the conversation
2. Ask Claude to add it to this skill file
3. Organize it under the appropriate section

This skill grows over time to reflect current understanding, not just textbook fundamentals.

---

## Subsystem Vocabulary

### Engine Cycles
[Add: cycle types you work with, their trade-offs, applicability to your vehicle class]

Example entries:
- Gas generator cycle: separate turbine exhaust, lower Isp, mechanically simpler
- Staged combustion: turbine exhaust routed to main chamber; higher Isp, higher complexity
- Expander cycle: fuel used as coolant drives turbine; limited to cryogenic fuels with high heat capacity
- Pressure-fed: no turbomachinery; simple, low T/W, suited for small engines or upper stages
- [Add your specific cycles here]

### Injector Types
[Add: injector configurations used in your work, their characteristics, trade-offs]

### Nozzle Types
[Add: nozzle geometries, area ratio considerations, altitude compensation methods, your design choices]

### Propellant Combinations
[Add: the propellant pairs your team works with, their properties, hazard classifications, handling notes]

---

## Key Performance Parameters

### Non-Dimensional and Figure-of-Merit Parameters
[Add: parameters most relevant to your design space]

Starting references:
- **Isp (specific impulse)** [s]: thrust per unit propellant mass flow; primary efficiency metric
- **c* (characteristic velocity)** [m/s]: combustion efficiency indicator, independent of nozzle
- **Cf (thrust coefficient)**: nozzle performance relative to c*; `F = Cf * c* * mdot`
- **O/F (mixture ratio)**: oxidizer-to-fuel mass flow ratio; drives Isp and combustion temperature
- **Pc (chamber pressure)** [Pa or psia]: drives performance (higher Pc → higher Isp) and structural loads
- **Pe/Pc (expansion ratio)**: nozzle pressure ratio; tied to area ratio via isentropic relations
- [Add: parameters specific to your engine class]

### Design Constraints and Rules of Thumb
[Add: the specific values, margins, and constraints that apply to your vehicle/engine class]

Examples to fill in:
- Pc range: [your typical operating range]
- Mixture ratio target: [your O/F and sensitivity]
- Combustion stability margin: [your criteria]
- Turbopump pressure margins: [your margins]
- [Add others]

---

## Analysis Patterns

### CEA (Chemical Equilibrium with Applications)
[Add: how your team interfaces with CEA, input/output conventions, known quirks]

### Propellant Properties
[Add: sources used (NIST, REFPROP, custom tables), interpolation methods, units conventions]

### Iterative Solver Patterns
[Add: common Newton-Raphson, Brent, or fsolve setups for propulsion calculations]

### Test Data Processing
[Add: standard data reduction steps, filtering, derived channel calculations]

---

## Internal Codebase Conventions

[Add: conventions, class names, module structure, and patterns specific to the propulsion
Python tools repo (~38K lines). This is where propulsion-specific coding patterns live, distinct
from the general code-style skill.]

Examples to document:
- How propellant property lookup is structured
- Standard input config format (JSON keys, units)
- Naming patterns for derived quantities
- Test data import pipeline
- Output/report generation patterns

---

## Known Issues and Debugging Patterns

[Add: recurring problems, non-obvious failure modes, and their solutions]

Format:
### [Issue title]
**Symptom:** [What you observe]
**Root cause:** [Why it happens]
**Fix:** [What resolves it]

---

## Reference Materials

[Add: the standards, textbooks, and internal documents most relevant to your work]

Starting list (fill in edition/chapter details):
- Sutton & Biblarz, *Rocket Propulsion Elements* — [note which chapters are most used]
- NASA SP-8 series — [list the specific documents your team references]
- [Internal documents, standards, test reports]

---

## Open Questions / Things to Verify

[Use this section as a scratchpad for things that came up during Claude sessions that need
verification or further investigation before being added to the main sections above]