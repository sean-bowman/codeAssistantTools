---
name: engineering-management
description: Apply aerospace propulsion engineering management knowledge when working on team structure, org design, role definitions, career ladders, compensation benchmarking, leadership practices, or propulsion director responsibilities. Specific to launch vehicle and propulsion engineering contexts. Covers a representative small-team structure, industry benchmarks, RE model, lead compression, dual-track career paths, and the Director of Propulsion role lifecycle.
---

# Engineering Management Knowledge Base

Covers organizational structure, role definitions, leadership frameworks, and compensation for
aerospace propulsion teams. Grounded in a representative small-team structure and benchmarked
against industry. Data as of February–March 2026.

Source documents (local copies in `sources/`):
- `sources/OrganizationalStructure.md` — company hierarchy, matrix model, propulsion sub-teams
- `sources/PropulsionTeamStructureAudit.md` — industry benchmarking across 10+ companies
- `sources/TechnicalLevelsAndCompensation.md` — career ladders, salary bands, level mapping
- `sources/DirectorOfPropulsionLeadership.md` — Director role scope, responsibilities, growth path
- `sources/REroleSummaries.md` — compact RE role definitions (all sub-disciplines)

---

## Generic Propulsion Group (10 Engineers)

This skill uses a generic propulsion group of ~10 engineers as its primary reference point: a
small, full-lifecycle team developing a liquid bi-propellant engine. Liquid bi-propellant is the
reference architecture because it exercises every propulsion sub-discipline (combustion devices,
turbomachinery, feed systems, thermal, pressurization) and therefore maps cleanly onto any
propulsion system. The model is a composite built from publicly available org patterns; it does
not describe any specific company.

**Scale:** ~10 engineers, 2–3 hierarchy levels
**Lead structure:** 2 combined leads covering 4 disciplines:
- Combustion/Thermal Lead: combustion devices + thermal management
- Feed/Turbo Lead: turbomachinery + feed systems and pressurization

**Sub-discipline headcount vs. industry:**

| Sub-Team | Defense Prime | New-Space Large | Startup | Generic Group (10) |
|----------|--------------|-----------------|---------|--------------------|
| Combustion Devices | 15–30 | 10–20 | 3–8 | Shares Comb/Therm Lead |
| Turbomachinery | 10–20 | 8–15 | 2–5 | Shares Feed/Turbo Lead |
| Feed Systems | 8–15 | 5–10 | 2–5 | Shares Feed/Turbo Lead |
| Thermal Management | 5–10 | 3–8 | merged | Shares Comb/Therm Lead |
| **Total** | **~100–200** | **~50–100** | **~15–40** | **~10** |

No Director of Propulsion as a distinct role at this scale. VP Engineering / CTO acts as
informal propulsion leadership; the combined leads carry the technical weight. The Director role
crystallizes at ~20–30 engineers.

---

## Industry Organizational Models

### Org Model Comparison

| Company Type | Model | Hierarchy Depth | Primary Driver |
|---|---|---|---|
| Defense primes (NG, Aerojet, LM) | Strong matrix | 5–7 levels | DoD acquisition; deep specialization |
| Government (NASA MSFC) | Functional + program overlay | 6–8 levels | Knowledge preservation; civil servant + contractor |
| New-space large (SpaceX) | Flat functional; no matrix | 2–3 levels | Speed; individual accountability (RE model) |
| New-space large (Blue Origin) | BU + functional hybrid | 3–5 levels | Balance of speed and program maturity |
| New-space mid (Rocket Lab) | Compact functional | 3–5 levels | Manufacturing integration with design |
| Startup (Ursa Major) | Flat; engine-centric | 2–3 levels | Small headcount; full-lifecycle ownership |
| Startup (Firefly) | Mid-scale functional | 3–4 levels | Growth from flat to functional |
| Generic small group | Flat; lead compression | 2–3 levels | Small headcount; role compression |

### The Matrix: Programs vs. Disciplines

Aerospace universally uses a matrix organization. Engineers have dual reporting:
- **Solid line (primary):** Functional discipline manager (Propulsion Director). Accountable for
  technical quality, career development, engineering standards.
- **Dotted line (secondary):** Program manager. Accountable for day-to-day tasks, schedule delivery,
  program-level trade decisions.

Matrix exists because: programs need diverse expertise, disciplines need critical mass for specialization,
senior specialists span multiple programs, and career development is discipline-specific.

Matrix tension: program urgency vs. technical rigor; competing program priority for engineers;
program identity vs. discipline identity. The propulsion director's job is to navigate this tension.

### Three Structural Models in Detail

**Functional/Matrix (defense primes, NASA):** Deep specialization per discipline. Works at scale
where programs are large enough for dedicated sub-teams and knowledge preservation is critical.
Cost: communication overhead across organizational boundaries.

**Flat Functional / RE Model (SpaceX, Ursa Major):** One engineer owns a complete subsystem
end-to-end: design, analysis, test, manufacturing support. No matrix overlay. Works when the team
is small, iteration speed matters, and engineers are capable of operating across all phases.
Cost: knowledge concentration; RE departure = subsystem knowledge walks out the door. Scales poorly
past ~50–100 propulsion engineers.

**Engine-Centric (Ursa Major):** Organized around the engine as a product, not functional disciplines.
A variant of flat functional; works for merchant engine companies.

### Lead Compression

When too small for dedicated sub-leads in every discipline, leads must cover multiple areas.
The generic 10-engineer group operates at lead compression: one lead per two disciplines.

Three risks:
1. **Bandwidth:** half as much attention per discipline vs. a dedicated lead
2. **Knowledge depth:** generalists cannot develop specialist depth
3. **Succession fragility:** one departure loses technical authority over two disciplines simultaneously

Three advantages at small scale:
1. **Interface simplicity:** fewer leads → fewer interfaces → faster decisions
2. **Systems thinking:** a lead who owns combustion and thermal inherently integrates them
3. **Cost efficiency:** 10-person teams cannot justify 7 separate sub-leads

---

## Responsible Engineer Role Definitions

The RE model: one engineer owns a subsystem from design through test through production support.
Eliminates handoff losses between design, analysis, test, and manufacturing silos.

### Combustion/Thermal Lead Reports

**Thrust Chamber RE**
- Design: combustion chamber geometry (contraction ratio, L*); regenerative cooling channel design on the chamber; injector-to-chamber and chamber-to-nozzle interfaces; liner/coating
- Analysis: combustion stability and C* efficiency; chamber wall heat flux (Bartz); regen cooling thermal-structural life and low-cycle fatigue
- Manufacturing: channel-wall chamber fabrication (LPBF or brazed); HIP and heat treatment; CT, proof, and leak inspection
- Test: hot-fire chamber pressure and wall-temperature instrumentation; post-test borescope of chamber wall and cooling channels

**Injector RE**
- Design: element type (impinging, coaxial, pintle), sizing, and pattern; fuel and oxidizer manifold geometry; acoustic cavities; face thermal management
- Analysis: combustion efficiency (C*), stability (acoustic modes, bomb test), MR distribution, fuel and oxidizer manifold flow distribution
- Manufacturing: element orifice tolerances; LOx cleaning; CT scan; element flow testing for Cd
- Test: cold-flow; subscale element hot-fire; bomb testing; full-scale hot-fire support; post-test borescope

**Nozzle RE**
- Design: contour (Rao/MOC); regen cooling channel geometry; TVC mechanical interface
- Analysis: Cf and Isp efficiency; Bartz heat flux; thermal-structural life; buckling; flow separation/side loads
- Manufacturing: LPBF with integrated cooling; HIP and heat treatment; CT; proof and leak inspection; throat tolerance
- Test: throat erosion measurement; post-test borescope and cooling channel inspection; performance data reduction

**Igniter RE**
- Design: method selection (torch/ASI, TEA-TEB, laser); ignition timing; hard start prevention
- Analysis: flame energy and ignition transient; reliability; hard start risk; restart thermal soak-back
- Manufacturing: spark plug and exciter spec; TEA-TEB canister; acceptance functional test; leak check
- Test: igniter-only testing; ignition sequence development; reliability across conditions; engine-level transient monitoring

**TVC RE**
- Design: mechanism selection (flex bearing, EMA, hydraulic); actuator sizing; servo control loop (with GNC)
- Analysis: actuator torque sizing; structural fatigue life; control-structure interaction stability; thermal analysis
- Manufacturing: gimbal machining; actuator procurement; flex element fabrication; alignment and acceptance
- Test: actuator bench testing (force, stroke, bandwidth); gimbal proof loading; engine-level TVC during hot-fire

**RCS RE**
- Design: propellant type selection; thruster layout for 3-axis control; propellant storage and feed
- Analysis: thruster performance (thrust, Isp, impulse bit); propellant budget; blowdown profile; plume impingement
- Manufacturing: thruster body; tank and solenoid valve procurement; hazardous propellant handling protocols
- Test: thruster acceptance (thrust, Isp, minimum impulse bit, duty cycle); system-level RCS testing

### Feed/Turbo Lead Reports

**Turbopump RE**
- Design: pump (inducer, impeller, volute), turbine (nozzles, rotor), shaft, bearings, seals; pump-turbine matching
- Analysis: rotordynamics (critical speeds, stability, unbalance response); pump hydraulics; turbine aero; rotating structural analysis; bearing/seal life
- Manufacturing: 5-axis machining or investment casting; precision shaft grinding; bearing lot acceptance; dynamic balancing
- Test: water-flow pump testing; rotor spin testing; acceptance performance mapping; engine-level monitoring (speed, vibration, bearing temps)

**Valves RE**
- Design: main shutoff, isolation, check, relief, control valves and actuators; engine start/shutdown/abort sequencing
- Analysis: flow coefficient and pressure drop; response time; water hammer; seat and external seal leakage; cycle life
- Manufacturing: supplier qualification; receiving inspection; LOx cleaning per ASTM G93; serial traceability
- Test: acceptance (proof pressure, seat leakage, functional timing); qualification across temperature and cycle life

**Feedlines RE**
- Design: all feedlines from tank outlet to engine interface; flex joints, bellows, insulation; TVC gimbal flex lines
- Analysis: system pressure drop budget; water hammer; two-phase flow/geysering prevention; thermal chill-down transient; POGO
- Manufacturing: tube bending, orbital welding, flex joint fabrication; LOx cleanliness per ASTM G93; post-assembly leak check
- Test: proof and leak testing; chill-down verification; vibration surveys during engine operation

**Pressurization RE**
- Design: pressurant source (stored GHe/GN2 or autogenous tap), COPVs, regulators, distribution lines, vent/relief
- Analysis: pressurant mass budget; tank pressure transient; regulator performance across inlet range; COPV stress; Joule-Thomson cooling
- Manufacturing: COPV procurement (qualification, proof/burst witness); regulator acceptance; pressurant line fabrication
- Test: regulator flow testing; COPV proof and burst; pressurization integration testing; engine-level model correlation

### Junior Propulsion Engineer
Does not own a component. Executes analysis, design, test, and manufacturing tasks under RE direction.
Rotational across sub-disciplines. Growth path: 2–5 years to RE designation based on demonstrated
technical ownership, interface awareness, and test judgment.

---

## Director of Propulsion

### Scope and Position

Owns the engine program end to end: performance (thrust, Isp, MR), reliability, cost, and schedule.
Reports to VP Engineering, CTO, or program GM. Peers: Director of Fluids (if separate), Director of
Structures, Director of Avionics/GNC, Director of Manufacturing.

**Scope boundary:** At vehicle-integrator scale companies with a separate Director of Fluids, the
boundary is the engine inlet ICD — the Director of Propulsion owns everything downstream. At startup
scale (and pure engine suppliers), scope extends to tank outlets.

**When the role emerges:** Does not exist as a distinct role at 8–15 engineers. Crystallizes at
~20–30 engineers when: sub-discipline leads have separated from combined leads, hot-fire testing
has begun, and cross-company coordination requires a dedicated owner.

### Core Responsibilities

- Own the engine performance databook: predicted and measured thrust, Isp, C*, Cf across all
  operating conditions and development campaigns
- Provide technical direction and set engineering standards: design margins, safety factors, analysis requirements
- Own program delivery: schedule milestones, critical path, customer reporting, risk escalation
- Hold design review authority: chair or approve PDRs, CDRs, FRRs for all propulsion hardware
- Own the propulsion test program: facility investment, campaign planning, test team staffing, safety reviews
- Own manufacturing engineering for propulsion hardware: acceptance criteria, process qualification, quality standards
- Own propulsion headcount: role definitions, hiring, sub-discipline lead management, bench strength development
- Own propulsion department budget: hardware procurement, test costs, capital equipment, headcount
- Serve as primary propulsion interface to vehicle integration, program office, external customers
- Own propulsion safety cases: hazard analyses, FMEA at engine system level, propellant handling compliance

### Director Role at Different Scales

| Dimension | Startup (8–15) | Scaling (20–40) | Mature (50–100+) |
|---|---|---|---|
| Distinct Director role? | No; VP/CTO informal | Yes; crystallizes with sub-lead separation | Yes; may carry VP title |
| Technical activity | N/A | Mix of hands-on and oversight | Primarily oversight |
| Direct reports | N/A | 2–4 sub-leads | 4–8 sub-leads and team managers |
| Budget authority | None separately | Nominal | Full departmental |
| Primary growth path | N/A | Combustion/thermal combined lead (most common) | Same |
| Example | Generic 10-engineer group | Ursa Major, early Relativity Space | SpaceX VP Propulsion, Rocket Lab |

### Growth Path: Combined Lead → Director

**Phase 1 (8–15 engineers):** Combined leads carry technical weight. Build: combustion performance
optimization, thermal-structural life prediction, hydraulic system design, turbopump analysis,
hot-fire test campaign leadership, cross-discipline coordination. Test leadership is the most
critical preparation — it stress-tests technical judgment under real consequences.

**Phase 2 (20–40 engineers):** Combined leads separate into dedicated sub-discipline leads.
Director crystallizes, almost always from the combustion/thermal combined lead path (combustion
performance ownership + test leadership = most direct preparation for owning the engine program).
Director is still technically active but new scope enters: program delivery, hiring, budget,
company-wide propulsion interface.

Critical development challenge: build sufficient credibility in sub-disciplines outside your
background. A combustion/thermal-track Director must develop enough feed system and turbomachinery
fluency to credibly review and resource those areas — not specialist depth, but enough to ask the
right questions.

**Phase 3 (50–100+ engineers):** Three key transitions:
1. Contributor → Director: no longer runs analyses. Value is quality of technical direction and
   soundness of resource allocation.
2. Engine-centric → program-centric: schedule, cost, headcount become as important as Isp.
3. Peer → supervisor: former peers become direct reports; requires deliberate role clarity.

**Skills that transfer from combined lead:** engine performance ownership, hot-fire test leadership,
cross-discipline coordination, anomaly investigation methodology, design review experience, propellant
handling safety, system-level technical judgment.

**Skills that must be developed:** program management (critical path, earned value, milestones),
budget ownership at department scale, managing managers vs. individual contributors, vehicle-level
systems thinking, executive/customer communication, regulatory compliance ownership, talent
development at scale (hiring 50–80 people across disciplines over several years).

---

## Fluids / Propulsion Organizational Boundary

**The split:** Engine-internal feed systems stay with propulsion; vehicle-level fluid networks move
to a separate fluids department as the company scales to vehicle-integrator size.

**No split (small scale, engine suppliers):** Ursa Major, Aerojet Rocketdyne — propulsion
owns everything from tank outlets.

**Split exists:** Rocket Lab, Relativity Space, Blue Origin — propulsion owns engine internals to the
engine inlet ICD; a Director of Fluids owns vehicle-level fluid architecture above that boundary.

**Director of Fluids role:** Emerges at ~50–100+ propulsion engineers at a vehicle-integrator company.
Owns: vehicle-level fluid architecture, tank pressurization, propellant conditioning, vehicle
pneumatics, GSE fluids, engine inlet ICD. Does NOT own turbopump or engine internals.

**Feed/Turbo lead lateral path:** The combined feed/turbo lead commonly grows laterally into a
Director of Fluids role (rather than into Director of Propulsion) as the company scales.

---

## Turbopump Integration and Engine Cycle Coupling

The turbopump is the sharpest dividing line in propulsion team structure:

**No turbopump (pressure-fed, solid, small hybrids):** No turbomachinery sub-team. Team can be 30–50%
smaller than pump-fed equivalent.

**Gas generator cycle (Merlin, Reaver, Hadley):** Turbine driven by a small fuel-rich combustion
gas generator; exhaust dumped overboard or into nozzle at low pressure. Turbomachinery team designs
for hot (~800–1000 K) fuel-rich gas on turbine side.

**Staged combustion cycle (Raptor, BE-4, RS-25, Archimedes):** All turbine exhaust routed into main
chamber. Extreme pressures (pump discharge 30–70 MPa). Turbomachinery is typically the largest
sub-team on a staged combustion program.

**Expander cycle (RL-10, BE-3):** Turbine driven by propellant heated in
the regen cooling jacket. Creates a unique closed-loop coupling: heat pickup in cooling jacket →
turbine inlet conditions → available shaft power → pump discharge pressure → cooling jacket flow
velocity → heat pickup. Every variable is coupled. This means turbomachinery lead, thermal management
lead, and feed systems lead must work as a tightly integrated triad. At small scale, this triad
collapses into one or two people.

---

## Career Ladder and Compensation

### Dual-Track Model

Both tracks offer equivalent compensation and prestige at parallel levels:

**IC Track:** Engineer → Senior Engineer → Staff/Lead Engineer → Principal Engineer → Fellow/Distinguished
**Management Track:** Team Lead → Engineering Manager → Senior Manager → Director → VP Engineering

Principal Engineer ≈ Director in compensation, influence, and seniority.

### Level Naming by Company

| Career Stage | SpaceX | Blue Origin | Northrop Grumman | Lockheed Martin | NASA | Typical YOE |
|---|---|---|---|---|---|---|
| Entry | L1 | L1 | T1 | E1 | GS-7/9 | 0–3 |
| Mid | L2 | L2 | T2 | E2 | GS-11/12 | 3–7 |
| Senior | L3 | L3–L4 | T3 | E3 | GS-13 | 5–10 |
| Staff/Lead | L4 | L5 | T4 | E4 | GS-14 | 8–15 |
| Principal/Director | Director | L6/Director | T5/Director | E5/Director | GS-15/SES | 12–20 |
| VP/Fellow | VP | VP | VP | VP | SES | 15+ |

### Salary Bands — Base Pay by Company ($K, medians, 2024–2025 data)

| Company | Entry | Mid | Senior | Staff/Lead | Director |
|---|---|---|---|---|---|
| SpaceX | 115 | 145 | 190 | 230 | 230 |
| Rocket Lab | 110 | 150 | 195 | 225 | 215 |
| Blue Origin | 95 | 120 | 155 | 175 | 170 |
| Northrop Grumman | 83 | 105 | 135 | 155 | 170 |
| Lockheed Martin | 90 | 110 | 130 | 145 | 165 |
| NASA (GS + locality) | 65 | 88 | 115 | 145 | 165 |
| Aerojet Rocketdyne | 78 | 100 | 125 | 145 | 155 |
| BLS National Median | — | — | 135 | — | — |

Sources: levels.fyi verified employee reports, BLS SOC 17-2011 (May 2024). See
`sources/TechnicalLevelsAndCompensation.md` for the full per-company band tables.

Director range across industry: $155K–$230K median base. SpaceX L4 (Staff/Lead) and Director
converge at the same median ($230K) reflecting SpaceX's compressed hierarchy.

---

## Leadership Framework: 6 Pillars

A general leadership framework for the Propulsion Director role, grounded in publicly available
research (Google Project Oxygen/Aristotle, Gallup Q12, NASA APPEL, peer-reviewed leadership journals).

### The Six Pillars

1. **Psychological Safety** — Google Project Aristotle: strongest predictor of team effectiveness.
   In propulsion, reporting anomalies honestly is a safety requirement, not just good culture.
   Teams with high psychological safety: 50% higher productivity, 76% more engagement.
   Commitment: never allow schedule pressure to silence a technical concern. A missed deadline is
   recoverable. A missed defect is not.

2. **Coaching & Mentorship** — Google Project Oxygen: "is a good coach" is #1 predictor of
   managerial success. Mentored employees: 50–72% higher retention, 5x more likely to be promoted.
   Commitment: weekly 1:1s focused on the engineer's growth and challenges, not project status.
   Recognize good work within 7 days, specifically, publicly when appropriate.

3. **Technical Credibility** — Leadership credibility = competence + trustworthiness. Engineers
   need to trust that their lead understands the technical stakes of every tradeoff.
   Commitment: stay technically current; protect time for hands-on work; make decisions based on
   data; be transparent about the limits of expertise.

4. **Transformational Leadership** — Medium-to-large effect sizes on team innovation, project
   success, and resilience (2025 peer-reviewed study). Frame test failures and setbacks as data,
   not as defeat. Every anomaly teaches something.

5. **Communication & Clarity** — Gallup Q12: "I know what is expected of me at work" is one of
   the strongest predictors of engagement and most frequently unmet. Set explicit, measurable
   expectations. Explain the "why" behind every significant decision.

6. **Mission-Driven Purpose** — Connect daily work to the missions it enables. Propulsion is not
   an abstract discipline: it is the reason missions fly.

### The Leadership Flywheel

Psychological Safety → Communication & Clarity → Coaching & Mentorship → Technical Credibility
→ Transformational Leadership → Mission-Driven Purpose → (back to Psychological Safety)

Each pillar strengthens the next. Early investment in any pillar creates momentum that accelerates
the others.

---

## How to Update This Skill

When organizational changes, structural decisions, or research updates occur:
1. Update the generic propulsion group context section
2. Add new industry data if relevant benchmark information is uncovered
3. Extend role definitions when new RE positions are created
4. Update salary bands annually (sources: levels.fyi, BLS May release)
5. Update the Director role growth path as new insight is gained

Note the update date at the top of this file when making changes.
