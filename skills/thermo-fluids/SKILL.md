---
name: thermo-fluids
description: Apply thermo-fluids domain expertise when working on fluid dynamics, heat transfer, thermodynamics, CFD, SPH simulation, wave theory, hydrodynamics, or any physics model involving conservation laws, transport phenomena, or fluid-structure interaction.
---

# Thermo-Fluids Engineering Knowledge Base

This skill provides domain context for thermo-fluid physics modeling. Sean Bowman is the SME.
Add knowledge as new patterns are established, bugs are debugged, or understanding is refined.

## How to Update This Skill

When working on thermo-fluid tasks and new understanding is developed or confirmed:
1. Flag it in the conversation
2. Ask Claude to add it to this skill file under the appropriate section
3. Mark corrections explicitly so outdated info is removed

---

## Core Governing Equations

### Conservation Laws (general form)
[Add: the specific forms used in your models — integral vs differential, compressible vs incompressible,
steady vs unsteady, 1D/2D/3D, etc.]

Reference starting point:
- **Continuity:** ∂ρ/∂t + ∇·(ρu) = 0
- **Momentum:** ρ(∂u/∂t + u·∇u) = -∇p + μ∇²u + ρg  (incompressible Navier-Stokes)
- **Energy:** ρcp(∂T/∂t + u·∇T) = k∇²T + Q  (convection-diffusion)
- [Add: your specific forms, source terms, non-dimensionalizations]

### Equation of State
[Add: which EOS your models use (ideal gas, real gas, incompressible, etc.) and when each applies]

---

## Dimensionless Numbers

| Number | Definition | Physical Meaning | When It Matters |
|--------|-----------|-----------------|----------------|
| Re | ρuL/μ | Inertia vs viscous | Flow regime (laminar/turbulent) |
| We | ρu²L/σ | Inertia vs surface tension | Droplet/spray dynamics |
| Fr | u/√(gL) | Inertia vs gravity | Free surface flows |
| Nu | hL/k | Convective vs conductive heat transfer | Heat exchanger sizing |
| Bi | hL/k_solid | Surface vs internal conduction | Thermal gradients in solids |
| [Add others relevant to your work] | | | |

[Add: the specific ranges and regimes that matter for your applications]

---

## Numerical Methods

### Methods Used in Python Models
[Add: the specific discretization and solution approaches in your codebase]

Examples to fill in:
- SPH (Smoothed Particle Hydrodynamics): [kernel type, smoothing length strategy, boundary treatment]
- Finite difference: [stencils used, explicit vs implicit, stability criteria]
- Iterative solvers: [fsolve usage, convergence criteria, typical iteration counts]
- ODE integration: [scipy.integrate.solve_ivp vs odeint, stiff system handling]

### Stability and Convergence
[Add: CFL conditions, convergence tolerances, and any empirical criteria your models use]

---

## Validation Approaches

[Add: how models are validated in your codebase]

Standard approaches to document:
- Analytical comparison cases (which problems have closed-form solutions you test against)
- Mesh/particle convergence studies (how refinement affects results)
- Energy conservation checks
- Unit verification patterns
- Known benchmark datasets

---

## Python Implementation Patterns

### NumPy Vectorization
[Add: performance patterns and conventions for array operations in your physics models]

Common patterns:
```python
# Vectorized field operations over arrays
pressure = rho * R * temperature          # element-wise
velocity = np.sqrt(2 * (p0 - p) / rho)   # vectorized isentropic relation
```

### SciPy Solvers
[Add: which solvers work best for which problem types in your experience]

### Plotly Output Conventions
[Add: standard figure structures, axis labeling, units display conventions]

---

## Heat Transfer

### Mode Selection Guide
[Add: when to use which heat transfer model in your applications]

Starting framework:
- **Conduction:** solid materials, thin walls; use Fourier's law
- **Convection (forced):** coolant channels, film cooling; use Nusselt correlations
- **Convection (natural):** [your applicability criteria]
- **Radiation:** [your applicability criteria, emissivity values used]

### Thermal Resistance Network
[Add: how your models assemble thermal circuits, any standard layer stackups]

---

## Known Pitfalls

[Add: bugs found, non-obvious implementation issues, and their fixes]

Format:
### [Issue title]
**Symptom:** [What you observe]
**Root cause:** [Why it happens]
**Fix:** [What resolves it]

Common starting areas to document:
- Unit errors (mixing SI and imperial, forgetting to convert)
- Sign convention mistakes (especially in momentum/pressure terms)
- Boundary condition errors (Dirichlet vs Neumann, reflective vs absorbing)
- Numerical instabilities (timestep too large, ill-conditioned matrices)
- Array shape mismatches in vectorized operations

---

## Domain-Specific Experience

[Add: insights, rules of thumb, and engineering judgment that comes from hands-on work
in rocket propulsion thermo-fluids specifically]

Examples to fill in:
- Typical temperature/pressure ranges in your components
- Material property sensitivities
- Common simplifying assumptions and when they break down
- Flow regimes encountered in feed systems, injectors, coolant channels

---

## Open Questions / Things to Verify

[Scratchpad for items raised during Claude sessions that need further investigation]