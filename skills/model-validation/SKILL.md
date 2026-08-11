---
name: model-validation
description: Enforce validation of physics, thermo-fluid, propulsion, structural, and other engineering models against verified external sources before results are presented as credible. Apply whenever writing, modifying, or reviewing a model, solver, correlation, or analysis script that produces a physical result, and whenever reporting numbers from such a model. Covers the validation source hierarchy (closed-form solutions, NIST/REFPROP reference data, published benchmark cases, textbook worked examples, independent tool cross-checks), acceptance criteria, sanity checks, how to report validation status, and the mandatory disclosure when validation is not possible.
---

# Model Validation Against Verified Sources

A model that has not been checked against something external is a hypothesis, not a result.
This skill defines the default behavior for any physics or engineering model: produce the model,
then prove it reproduces a known answer, and say plainly what was proven and what was not.

---

## Core rule

**Every model that produces a physical result must be validated against at least one independently
verified reference before its output is presented as credible.** If no valid reference exists, that
fact must be stated explicitly, with the reason, the sanity checks that were run instead, and what
would be required to close the gap.

This is not an optional extra step and it is not something to offer at the end. It is part of
delivering the model. A model handed over without a validation statement is incomplete work.

---

## Scope: when this applies

Applies to:

- Physics models of any kind: fluid dynamics, heat transfer, thermodynamics, combustion, structures,
  orbital mechanics, acoustics, electromagnetics
- Propulsion and aerospace analysis: engine performance, nozzle flow, feed systems, injectors,
  regenerative cooling, trajectory, vehicle sizing, mass budgets
- Property lookups and equations of state wrapped in code
- Empirical correlations implemented from literature (Bartz, Dittus-Boelter, Colebrook, Gnielinski)
- Numerical solvers: ODE integration, CFD, FEA, SPH, MOC, finite difference or finite volume schemes
- Reduced-order or surrogate models fit to data, including ML regressors predicting physical quantities

Does not apply to pure software plumbing with no physical content: UI code, file I/O, job scheduling,
data formatting. Applies again the moment that plumbing carries a computed physical number.

---

## Validation source hierarchy

Prefer the highest tier available. Tier 1 and 2 are the only ones that count as validation on their
own; tiers 3 and 4 are supporting evidence and must be labeled as such.

| Tier | Source type | Examples | Strength |
| --- | --- | --- | --- |
| **1** | Exact analytical solution | Blasius flat plate, Poiseuille flow, isentropic and normal shock relations, 1D transient conduction (Carslaw and Jaeger), Rayleigh and Fanno flow, Tsiolkovsky | Definitive; error should approach discretization limits |
| **1** | Standard reference data | NIST REFPROP, NIST Webbook, JANAF tables, MMPDS allowables, steam tables | Definitive for properties |
| **2** | Published benchmark case | Sod shock tube, Ghia lid-driven cavity, NACA 0012 (Ladson), Turbulence Modeling Resource flat plate, AIAA drag prediction workshop cases, NASA TM/TN test data | Strong; quote the published values and the error |
| **2** | Documented hardware or flight data | Published engine performance (RL10, F-1, Merlin public data), test stand data with known uncertainty, qualification reports | Strong; note the uncertainty band of the reference |
| **2** | Textbook worked example | Sutton, Huzel and Huang, Incropera, White, Anderson, Hill and Peterson, Bejan | Strong when the example is fully specified; cite chapter and example number |
| **3** | Independent tool cross-check | NASA CEA vs RPA, REFPROP vs CoolProp, in-house vs Ansys/Nastran/OpenFOAM, MOC vs 1D isentropic | Supporting; agreement between two unverified tools is not validation |
| **4** | Internal consistency checks | Conservation, limiting cases, dimensional analysis, grid and timestep convergence, symmetry | Necessary but never sufficient |

**Rule for tier 3:** two codes agreeing proves consistency, not correctness. State it as a
cross-check, never as validation.

---

## Workflow

1. **Identify the reference before writing the model.** Decide what known answer the model will be
   made to reproduce. If nothing comes to mind, that is a signal to say so up front, not after.
2. **Build the model.**
3. **Reproduce the reference case.** Run the model at the exact conditions of the reference. Do not
   adjust the reference conditions to fit what the model can do; if the model cannot run the
   reference case, that limitation is part of the validation statement.
4. **Quantify the error.** Report percent error or absolute error against the reference value, not a
   qualitative "good agreement".
5. **Judge it against the acceptance criteria** below and state pass or fail explicitly.
6. **Run the always-available sanity checks** regardless of whether a tier 1 or 2 reference existed.
7. **Record the result** in the code, in the document, and in the response.
8. **If validation failed or was impossible, say so as prominently as the result itself.** Never
   bury it.

Never tune a fudge factor to force agreement and then report the agreement as validation. If a
calibration coefficient is fit to the reference case, the model is calibrated, not validated, and it
must be labeled that way along with the range over which the calibration is expected to hold.

---

## Acceptance criteria

Defaults, to be overridden when the reference or the application dictates otherwise:

| Model class | Target agreement | Notes |
| --- | --- | --- |
| Analytical solution reproduction | < 0.1% | Larger error indicates an implementation bug, not physics |
| Property lookup vs NIST | < 0.5% away from critical point | Near-critical deviations are expected; state the region |
| 1D compressible flow, isentropic relations | < 1% | |
| Empirical heat transfer correlations (Bartz, Dittus-Boelter) | Within the correlation's own stated scatter, typically 10 to 25% | The correlation's uncertainty is the floor; the model cannot be better than its source |
| CFD vs benchmark integral quantities (Cd, Cf, Nu) | < 5% | Also report grid convergence |
| Structural FEA vs closed-form | < 5% for stress, < 3% for deflection | |
| System-level performance (Isp, thrust, vehicle mass) | < 3% vs published hardware | State which losses are and are not modeled |

Whenever the error exceeds the target, either explain the physical reason (unmodeled loss mechanism,
different boundary condition, reference uncertainty) or treat the model as unvalidated.

---

## Sanity checks that are always available

These run even when no external reference exists. They are tier 4: necessary, never sufficient.

- **Dimensional consistency.** Every equation and every reported quantity carries units. Verify the
  units resolve, not just that the number looks plausible.
- **Limiting cases.** Zero flow, zero heat load, infinite area ratio, vacuum backpressure, ideal gas
  limit, incompressible limit. The model must degenerate to the known simple answer.
- **Conservation.** Mass, momentum, and energy balances close to within solver tolerance. Report the
  residual.
- **Monotonicity and sign.** Pressure drops in the direction of flow, entropy does not decrease,
  temperature rises with heat addition, thrust increases with chamber pressure.
- **Order of magnitude.** Compare against the back-of-envelope estimate before trusting the solver.
- **Grid, timestep, and iteration independence.** For any discretized solution, show the result is
  converged. An unconverged solution cannot be validated against anything.
- **Reversibility.** Round-trip conversions and inverse solves return the original input.

---

## Reporting format

### In code

Put the validation status in the module docstring of the model, and put the actual check in a test
or validation script so it can be re-run:

```python
# -- Nozzle Performance Model -- #

'''

1D isentropic nozzle performance with Bartz convective heat transfer.

Validation:
    Isentropic area-Mach relation reproduces Anderson, Modern Compressible Flow,
    Table A.1 to within 0.02% over 1.0 <= M <= 5.0.
    Bartz coefficient reproduces the worked example in Huzel and Huang, Table 4-3,
    to within 4.1%. Bartz itself carries roughly 20% scatter against test data,
    so this model is not better than that bound.

Not validated:
    Two-phase and condensing flow. No reference case available in the source set.

Sean Bowman [08/10/2026]

'''
```

Validation scripts live in a `validation/` directory alongside the model, one file per reference
case, named for the reference:

```python
# -- Validation: Isentropic Area-Mach vs Anderson Table A.1 -- #

def testAreaMachAgainstAnderson() -> None:

    '''

    Reproduce the area ratio at M = 3.0 from Anderson, Modern Compressible Flow,
    Table A.1 (gamma = 1.4): A/A* = 4.2346.

    '''

    referenceValue = 4.2346                 # [-] Anderson Table A.1, M = 3.0, gamma = 1.4
    computedValue = areaRatio(mach=3.0, gamma=1.4)
    percentError = 100.0 * abs(computedValue - referenceValue) / referenceValue

    assert percentError < 0.1, f'Area ratio error {percentError:.3f}% exceeds 0.1% tolerance'
```

### In documents and reports

Include a **Validation** section. It states the reference, the conditions, the reference value, the
computed value, the error, and the verdict. A table is the clearest form:

| Quantity | Reference | Reference value | Model value | Error | Verdict |
| --- | --- | --- | --- | --- | --- |
| A/A* at M = 3.0 | Anderson Table A.1 | 4.2346 | 4.2338 | 0.02% | Pass |
| Throat h_g | Huzel and Huang Table 4-3 | 0.0114 Btu/in^2-s-F | 0.0119 | 4.1% | Pass, within Bartz scatter |

Follow the table with the limits of validity: the range of conditions over which the validation
holds, and the physics the model does not capture.

### In conversation

State the validation result alongside the number, in one or two sentences. Not at the end, not as a
caveat block after the conclusion.

---

## When validation is not possible

Some models cannot be validated: novel configurations, proprietary hardware with no published
analogue, coupled multiphysics with no benchmark, conditions outside any published dataset. This is
acceptable. Silently skipping the question is not.

When no tier 1 or tier 2 reference exists, state all four of the following:

1. **That the model is unvalidated.** Use the word. Not "preliminary", not "first-order estimate"
   used as a euphemism.
2. **Why.** The specific reason no reference applies: no published data at these conditions, the
   coupling is not represented in any benchmark, the geometry is novel.
3. **What was checked instead.** The tier 3 cross-checks and tier 4 sanity checks that were run, with
   their results.
4. **What would validate it.** The specific test, dataset, or reference that would close the gap:
   a cold-flow test, a hot-fire data point, a comparison against a specific commercial code, a
   published paper worth searching for.

Template:

> **Validation status: not validated.** No published benchmark exists for a supercritical oxygen
> coolant channel at this aspect ratio and heat flux. Cross-checked property calls against CoolProp
> (agreement < 0.3% away from the critical point) and confirmed the energy balance closes to 1e-9 and
> the model degenerates to the Dittus-Boelter result in the incompressible low-flux limit. Closing
> the gap requires either the Hendricks supercritical hydrogen dataset scaled to oxygen, or a
> cold-flow pressure drop test on the actual channel geometry.

Partial validation is reported the same way: state which parts of the model are validated, against
what, and which parts are not.

---

## Anti-patterns

- Presenting a computed number with no indication of whether anything checked it
- "Good agreement" with no quantity attached
- Calling a cross-check between two unvalidated tools a validation
- Tuning a coefficient to match the reference, then reporting the match
- Validating one sub-case and implying the whole model is validated
- Burying the validation caveat below the headline result
- Treating unit tests as validation: unit tests prove the code does what it was written to do,
  validation proves what it was written to do is right
- Citing a reference without the specific table, figure, example number, or DOI so it cannot be
  re-checked
- Skipping validation because the model is "just a first pass": a first pass has more need of a
  sanity anchor, not less

---

## Finding a reference

When no reference is obvious, search before concluding none exists. In order:

1. The standard textbooks for the discipline, looking for a fully specified worked example
2. NIST (REFPROP, Webbook, JANAF) for anything property-related
3. NASA technical reports (NTRS), AIAA papers, and the NASA Turbulence Modeling Resource for
   benchmark cases
4. Published hardware performance in the open literature for system-level results
5. An independent tool as a tier 3 cross-check

Web search is pre-approved for this. When a reference is found through search, record it in the
annotated bibliography per the global convention, and cite it precisely enough that the check can be
reproduced: author, source, edition or report number, table or figure, and the exact conditions.

---

## Related skills

- `thermo-fluids` for the physics and the correlation set being validated
- `propulsion` and `conceptual-vehicle-design` for propulsion-specific reference values
- `code-style` for the docstring and test file conventions used above
- `writing-style` for how the validation statement is worded in documents