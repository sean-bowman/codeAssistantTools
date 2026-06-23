---
name: conceptual-vehicle-design
description: Apply conceptual launch vehicle design knowledge from a nozzle and propulsion perspective — nozzle area ratio selection, vehicle sizing via PMF/Tsiolkovsky, staging trade-offs, T/W feasibility, CEA integration, and MOC validation.
---

# Conceptual Vehicle Design — Nozzle & Propulsion Perspective

This skill encodes a general methodology for conceptual, propulsion-driven launch vehicle
design. It teaches the method — how to select nozzle area ratios, size a vehicle, and validate
1D performance — without publishing the results of any specific vehicle program.

---

## Design Approach Overview

Sequential workflow for conceptual propulsion-driven vehicle design:

1. Fix the shared engine design: Pc, propellant combination, O/F, per-engine mass flow
2. Run CEA to get frozen-flow chamber properties (γ, c*, Tc, MW, R)
3. Compute throat geometry from mass flow and c*
4. Sweep area ratio (AR) for each stage using isentropic + Cf relations
5. Apply stage-specific constraints (flow separation for S1, interstage diameter for S2)
6. Size each stage via PMF/Tsiolkovsky — T/W is an **output**, not a design input
7. Validate 1D performance with MOC for 2D Cf correction
8. Run sensitivity analysis on PMF, engine count, mass flow

**Key principle:** Fix engine design first, then let the vehicle size itself around it.
T/W emerges from the mass sizing; do not set it as a target in conceptual design.

---

## Nozzle Area Ratio Selection

### Core Equations

**Isentropic area-Mach relation:**

$$\frac{A_e}{A_t} = \frac{1}{M_e} \left[ \frac{2}{\gamma + 1} \left(1 + \frac{\gamma - 1}{2} M_e^2 \right) \right]^{\frac{\gamma + 1}{2(\gamma - 1)}}$$

**Thrust coefficient (includes pressure thrust term):**

$$C_f = \sqrt{ \frac{2\gamma^2}{\gamma - 1} \left(\frac{2}{\gamma + 1}\right)^{\frac{\gamma + 1}{\gamma - 1}} \left[1 - \left(\frac{P_e}{P_c}\right)^{\frac{\gamma - 1}{\gamma}}\right] } + \frac{P_e - P_a}{P_c} \cdot \varepsilon$$

**Specific impulse:**

$$I_{sp} = \frac{C_f \cdot c^*}{g_0}$$

**Characteristic velocity (from engine parameters):**

$$c^* = \frac{P_c \cdot A_t}{\dot{m}}$$

### Stage 1 AR Selection Criterion

- **Objective:** Maximize altitude-averaged Cf over the S1 flight trajectory
- **Hard constraint — Summerfield flow separation:** Pe/Pa ≥ 0.4 at sea level
  - Below this, oblique shock separation initiates in the nozzle diverging section
  - Target a sea-level Pe/Pa comfortably above the separation limit so the nozzle runs
    stable overexpanded with no separation
- Diminishing returns set in once the altitude-averaged Isp curve flattens; pushing AR
  past that point adds mass and length for negligible performance gain

### Stage 2 AR Selection Criterion

- **Objective:** Maximize vacuum Isp within the interstage diameter envelope
- **Constraint:** Exit diameter ≤ interstage diameter (typically 1.0–1.5 m)
- No separation concern in vacuum — can expand as far as geometry allows
- Isp gains flatten significantly at high AR (the exact knee depends on γ); beyond that,
  mass and length penalties outweigh the marginal Isp gain

### Nozzle Length Estimation

- 80% bell nozzle as baseline for length estimate
- Conical reference length: `L_conical = (√AR - 1) × R_throat / tan(15°)`
- Bell nozzle ≈ 80% of conical length for same AR

---

## CEA Chamber Conditions

Run CEA with a frozen-flow assumption throughout nozzle expansion to obtain the chamber
properties needed for the area-ratio sweep:

| Property | Symbol | Used For |
|----------|--------|----------|
| Chamber temperature | Tc | Exit velocity, exit temperature |
| Molecular weight | MW | Gas constant R = R_univ / MW |
| Gas constant | R | Isentropic relations |
| Ratio of specific heats (chamber) | γ_c | Chamber-side relations |
| Ratio of specific heats (throat) | γ_t | Throat geometry, Cf |
| Characteristic velocity | c* | Throat sizing, Isp |

For each candidate AR, compute exit Mach number Me, exit pressure Pe, and exit velocity Ve
from the isentropic relations. These feed the Cf and Isp calculations.

---

## Vehicle Sizing Methodology

### PMF-Based Tsiolkovsky Approach

**Flight mass ratio** from mission ΔV:

$$R = \exp\left(\frac{\Delta V}{I_{sp} \cdot g_0}\right)$$

**Structural mass** (from PMF assumption):

$$m_{structural} = \frac{(R - 1) \cdot m_{payload} \cdot (1 - PMF)}{PMF - (R - 1) \cdot (1 - PMF)}$$

**Feasibility gate:** PMF > 1 - 1/R. If the required mass ratio exceeds what the PMF allows,
the stage is not physically realizable — reduce ΔV, increase Isp, or improve PMF.

**T/W** is then computed from thrust and wet mass — it is not a design input at this stage.

### Two-Stage Sizing Workflow

For a two-stage-to-orbit vehicle, apply the sizing relations stage by stage:

1. Allocate mission ΔV between the stages (a common starting split is roughly even, then iterate)
2. For each stage, compute the flight mass ratio R from its ΔV and Isp
3. Check the PMF feasibility gate for each stage
4. Size structural and propellant mass from the PMF assumption
5. Sum wet masses bottom-up: Stage 2 wet mass plus payload becomes Stage 1's effective payload
6. Compute T/W for each stage from thrust and wet mass as an output

---

## Engine Architecture — Shared-Engine Clustering

A common cost-saving pattern is to use one shared engine design across both stages:

- **Stage 1:** a cluster of identical engines arranged around the central tank
- **Stage 2:** a single engine of the same design; the interstage diameter is the binding
  constraint on its maximum area ratio
- **Shared engine design:** an identical throat/chamber spec across every engine reduces
  production cost and qualification burden
- **Nozzle construction (typical hybrid approach):**
  - Near-throat through initial supersonic expansion: regeneratively cooled metallic section
  - Supersonic extension to exit: radiation-cooled or composite extension
  - A splitline at the supersonic section can enable TVC via mechanical actuation
  - The cooled-to-uncooled transition occurs where regenerative cooling is no longer required

---

## MOC Validation

Method of Characteristics provides a 2D correction to 1D isentropic performance estimates.

Method:
- Compute the 1D ideal Cf from the isentropic relations
- Run MOC to obtain the 2D Cf, which captures divergence and non-axial flow losses
- The 2D Cf is lower than the 1D ideal; the difference is the 2D Cf loss
- 2D losses are smaller at high AR because the flow is more axial at large exit areas
- Do not use raw 1D Cf for the thrust budget in detailed design — apply the MOC correction
- Cooled and uncooled nozzle sections are computed separately in MOC

---

## Sensitivity Analysis Notes

| Parameter varied | Effect on AR recommendation |
|-----------------|----------------------------|
| PMF ± 0.05 | Negligible — AR is thermodynamically driven |
| Engine count (4–8, S1) | Affects T/W, not AR selection |
| Per-engine mass flow (25–50 kg/s) | Significant for S2 — changes throat/exit diameter, shifts diameter constraint |

**Conclusion from sensitivity sweep:** The AR recommendations are robust to mass budget
uncertainty. Re-examine if mass flow or interstage diameter assumptions change materially.

---

## Industry Comparison

Heritage AR values from publicly documented engines, useful as calibration context for any
new design:

| Engine | Vehicle | Propellants | Pc [MPa] | S1 AR | Vacuum AR |
|--------|---------|-------------|----------|-------|-----------|
| Merlin 1D | Falcon 9 | LOX/RP-1 | 9.7 | 16:1 | 165:1 |
| RD-180 | Atlas V | LOX/RP-1 | 25.7 | 36.9:1 | — |
| Raptor | Starship | LOX/LCH4 | 30 | ~40:1 | ~80:1 |
| RL-10B-2 | Delta IV | LOX/LH2 | 4.4 | — | 285:1 |

When selecting an upper-stage AR, the RL-10B-2 (high vacuum AR, single engine) is a useful
heritage analog for calibration.

---

## Open Questions / Refinements for Maturation

- Equilibrium vs frozen flow: a CEA run with equilibrium may shift c* and γ slightly at high Tc
- O/F shift over burn: for a hybrid, O/F varies with burn time; Isp is an average, not a constant
- Regenerative cooling optimization: the cooled-to-uncooled nozzle transition AR is a design variable
- Trajectory-integrated ΔV: the Stage 1 AR may shift once a full ascent trajectory is run
- Altitude compensation: dual-bell or extendable nozzle studies are typically deferred to PDR

---

## Reference Materials

- Sutton & Biblarz, *Rocket Propulsion Elements*, 9th Ed. (2017) — core reference
- Humble, Henry & Larson, *Space Propulsion Analysis and Design* (1995) — vehicle sizing
- Huzel & Huang, *Modern Engineering for Design of Liquid-Propellant Rocket Engines* (1992)
- Gordon & McBride, NASA CEA Reference Publication 1311 (1994)
- Chiaverini & Kuo, *Fundamentals of Hybrid Rocket Combustion and Propulsion* (2007)
