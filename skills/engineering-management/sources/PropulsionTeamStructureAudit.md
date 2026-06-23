# Propulsion Team Structure Audit

## Benchmarking Against Industry Team Compositions

---

## Executive Summary

This summary is presented at the top for quick reference. The full document must be read to understand the context, nuance, and sourcing behind each point below.

**Industry benchmarking:** Propulsion teams range from ~200 engineers at defense primes (Northrop Grumman, Aerojet Rocketdyne) to ~15-40 at startups (Ursa Major, early Firefly). Hierarchy depth ranges from 6-8 levels at NASA MSFC to 2-3 levels at SpaceX and startup-scale companies. A very small startup propulsion team (~10 engineers, 2-3 levels) sits at the small end of the spectrum.

**Org models:** Defense primes use strong matrix organizations with deep specialization per discipline. SpaceX uses a flat Responsible Engineer model with no matrix. Blue Origin and Rocket Lab use hybrids. Startups use flat engine-centric structures. Government labs use functional bureaucracy with program overlay. Each model works for different reasons at different scales.

**Lead compression:** A generic 10-engineer propulsion group may operate with 2 leads covering 4 disciplines (combustion + thermal, turbomachinery + feed systems). This is more compressed than typical startups, which usually have 3-5 leads even at small scale. Closest analogs are early Ursa Major (~2019-2020) and early Firefly (~2018-2019).

**Fluids and propulsion boundary:** In solid propulsion there is no fluids scope. In hybrid, fluids covers the oxidizer leg only. In liquid bi-propellant, fluids spans dual propellant legs, turbopumps, pressurization, and conditioning. Across the industry, the organizational boundary between fluids and propulsion splits at the engine interface: engine-internal feed systems stay with propulsion; vehicle-level fluid networks move to a separate fluids department at companies like Rocket Lab, Relativity Space, and Blue Origin. At engine-supplier companies (Aerojet Rocketdyne, Ursa Major) and at small scale, no split occurs.

**Turbopump integration:** Turbopump design is tightly coupled to the engine cycle type. Gas generator cycles decouple the turbine from the main combustion chamber. Staged combustion cycles couple them through a preburner. Expander cycles create a closed-loop triad between the cooling jacket, turbine, and pump where changes to any element ripple through the other two. This coupling drives organizational structure: expander cycle programs require closer coordination between combustion/thermal and turbomachinery leads than other cycle types.

**Feed systems and turbomachinery lead scope:** The feed systems lead owns everything from tank outlet to pump inlet (including NPSH management, pressurization, and valves) and from pump discharge to injector inlet. The turbomachinery lead owns pump and turbine design, rotordynamics, bearings and seals, and turbopump performance. At small scale, one person can cover both domains because the analysis tools and physical intuitions transfer between them; the risk is that turbomachinery (particularly rotordynamics) is deep enough to be a full career specialty.

**Director of Fluids role:** At vehicle-integrator scale (~50-100+ propulsion engineers), a Director of Fluids emerges as a peer to the propulsion director. This role owns the vehicle-level fluid architecture, tank pressurization, propellant conditioning, vehicle pneumatics, GSE fluids, and the engine inlet ICD. It does not own the turbopump or engine internals. The role appears when the company is a vehicle integrator, the team has scaled past the point where vehicle fluids fits within propulsion, and the engine has a clean interface boundary.

---

## Table of Contents

1. [Purpose and Scope](#purpose-and-scope)
2. [Company Profiles](#company-profiles)
   - [Defense Primes](#defense-primes)
   - [New-Space Large](#new-space-large)
   - [New-Space Mid](#new-space-mid)
   - [Government](#government)
   - [Startups](#startups)
3. [Comparison Tables](#comparison-tables)
4. [Structural Patterns](#structural-patterns)
5. [Fluids and Propulsion Across Development Types](#fluids-and-propulsion-across-development-types)
   - [Turbopump Integration Across System Types](#turbopump-integration-across-system-types)
   - [Expander Cycle: Where Turbopumps and Thermal Are Inseparable](#expander-cycle-where-turbopumps-and-thermal-are-inseparable)
6. [Feed Systems and Turbomachinery Lead Responsibilities](#feed-systems-and-turbomachinery-lead-responsibilities)
   - [Feed Systems Lead Responsibilities](#feed-systems-lead-responsibilities)
   - [Turbomachinery Lead Responsibilities](#turbomachinery-lead-responsibilities)
   - [Combined Feed Systems and Turbomachinery Lead](#combined-feed-systems-and-turbomachinery-lead)
   - [Director of Fluids (Peer-Level to Propulsion)](#director-of-fluids-peer-level-to-propulsion)
7. [Fluids as a Separate Department from Propulsion](#fluids-as-a-separate-department-from-propulsion)
   - [Where Fluids Is a Peer Department](#where-fluids-is-a-peer-department)
   - [Where Fluids Reports to Propulsion](#where-fluids-reports-to-propulsion)
   - [The Separation Pattern](#the-separation-pattern)
   - [Implications for Team Structure Decisions](#implications-for-team-structure-decisions)
8. [Propulsion Management Structure Flowcharts](#propulsion-management-structure-flowcharts)
9. [References](#references)

---

## Purpose and Scope

This document catalogs how propulsion engineering teams are organized across the aerospace industry: from defense primes running 200-person propulsion divisions down to startups where 3 people cover what those primes split across 7 sub-teams. The goal is to provide a verified industry benchmark for comparing any propulsion team's structure against the broader landscape.

Each company profile below covers organizational model, hierarchy depth, sub-team breakdown, approximate team sizes, and structural features specific to propulsion. Data is drawn from publicly available sources including company pages, job postings, org charts, news coverage, and industry publications.

---

## Company Profiles

### Defense Primes

#### Northrop Grumman: Propulsion Systems & Controls

**Org Model:** Functional matrix
**Hierarchy Depth:** 5-7 levels (Engineer to VP)
**Propulsion Headcount:** ~700 at Elkton, MD propulsion campus
**Primary Products:** Solid rocket motors, propulsion controls, GEM-63 series, OmegA (cancelled), missile defense systems

Northrop Grumman's propulsion division operates out of Elkton, Maryland as a dedicated business unit within the Defense Systems sector. The propulsion campus houses design, test, and manufacturing under one roof; a distinguishing feature compared to multi-site operations at other primes. The hierarchy runs VP → Senior Director → Program Directors → Discipline Chiefs → Team Leads → Engineers.

In 2025 Northrop Grumman opened a 250-engineer Propulsion Innovation Center at Elkton, signaling investment in expanding the team. The focus remains overwhelmingly solid propulsion: solid rocket motors, propellant grain design, nozzle systems, and ignition. Liquid propulsion work is limited compared to Aerojet Rocketdyne.

Sub-team structure follows traditional functional lines: propellant chemistry, grain design, nozzle and TVC, ignition systems, structural cases, test operations, and manufacturing engineering. Each discipline chief manages 10-30 engineers depending on program load. The matrix overlay means engineers report functionally to discipline chiefs but are matrixed to program directors for execution.

#### Aerojet Rocketdyne (L3Harris)

**Org Model:** Strong matrix organized by propulsion type
**Hierarchy Depth:** 5-7 levels
**Propulsion Headcount:** ~5,000 across all sites (propulsion is the core business)
**Primary Products:** RS-25, RL-10, AR1, solid and electric propulsion

Aerojet Rocketdyne is the most propulsion-focused company in the US defense industrial base; propulsion is not one division among many but rather the entire company. Since the 2023 L3Harris acquisition, the propulsion business has been restructured; the 2026 reorganization places propulsion under a "Missile Solutions" segment alongside L3Harris missile systems.

Operations span multiple sites: liquid engines at Canoga Park (CA) and West Palm Beach (FL), solid motors at Camden (AR) and Huntsville (AL), electric propulsion at Redmond (WA). Each site has semi-autonomous engineering teams organized by engine program.

The liquid propulsion teams follow a traditional sub-team breakdown: combustion devices, turbomachinery, feed systems/valves, thermal management, systems analysis, test engineering, and manufacturing engineering. The RS-25 program alone has dedicated teams in each of these areas with 15-30 engineers per sub-team. The RL-10 teams are smaller but follow the same functional structure.

The strong matrix means engineers belong to a functional discipline (e.g., turbomachinery) but are assigned to programs (e.g., RS-25, RL-10, AR1). Senior engineers often span multiple programs. This creates deep specialization; a turbomachinery engineer at Aerojet may spend an entire career in turbopump design.

#### Lockheed Martin

**Org Model:** Deep hierarchy; integration engineering, not engine design
**Hierarchy Depth:** 5-6 levels
**Propulsion Headcount:** Relatively small in-house; propulsion is a bought component
**Primary Products:** Vehicle integration (Atlas, Vulcan, Orion)

Lockheed Martin does not design or manufacture rocket engines in-house. The propulsion engineering team is an integration and systems engineering function that specifies requirements, manages engine suppliers (historically Aerojet Rocketdyne for RS-68/RL-10, now including Blue Origin for BE-4 on Vulcan), and performs vehicle-level propulsion integration.

This means the propulsion team is structurally different from other companies on this list: it is smaller, focused on interface control documents, fluid system integration, and test campaign oversight rather than turbomachinery design or combustion chamber analysis. The hierarchy is typical Lockheed Martin: Engineer → Senior Engineer → Staff Engineer → Lead Engineer → Program Engineering Manager → Director → VP Space.

---

### New-Space Large

#### SpaceX

**Org Model:** Flat functional; no matrix
**Hierarchy Depth:** 2-3 levels (RE to VP Propulsion)
**Propulsion Headcount:** ~150-300 (estimated across Hawthorne and McGregor)
**Primary Products:** Merlin, Raptor (production at 600+ engines), Draco/SuperDraco

SpaceX's propulsion team is the most-discussed example of flat organizational structure in aerospace. The key structural unit is the Responsible Engineer (RE): a single engineer who owns a complete subsystem end-to-end from design through test through production support. The RE model eliminates the traditional handoff between design engineering, analysis, test engineering, and manufacturing engineering.

The hierarchy is effectively: RE → Team Lead (functional area) → VP Propulsion. There is no matrix overlay; no program managers sit between the RE and the VP. Functional areas include: combustion devices, turbomachinery, valves and feed systems, propulsion test, ignition systems, and propulsion manufacturing. Each functional area has roughly 5-10 REs plus a team lead.

SpaceX's propulsion headcount is difficult to pin down externally, but job posting data, LinkedIn analysis, and industry estimates suggest 150-300 people across Hawthorne (design) and McGregor (test). The Raptor program's shift to production-rate manufacturing (targeting 600+ engines per year for Starship) has driven growth in manufacturing engineering roles relative to design roles.

Key structural features:

- No matrix: engineers do not report to program managers
- RE model: one person owns a subsystem cradle to grave
- Manufacturing integration: design engineers are expected to understand and support production
- Rapid iteration: test-fail-fix cycles replace extensive pre-test analysis
- Flat reporting: most engineers are 2 levels from the VP

#### Blue Origin

**Org Model:** Business unit + functional hybrid
**Hierarchy Depth:** 3-5 levels
**Propulsion Headcount:** ~200-400 (estimated; Engines BU)
**Primary Products:** BE-4 (LOx/LNG ORSC), BE-3U, BE-7

Blue Origin separates propulsion into a dedicated Engines Business Unit led by VP William Kruse (as of 2025). This is distinct from the vehicle programs (New Glenn, New Shepard, Blue Moon); the Engines BU operates as a supplier to the vehicle BUs with its own P&L and engineering hierarchy.

Within the Engines BU, the structure is more traditional than SpaceX but flatter than defense primes: VP → Directors (by engine program or functional area) → Managers → Team Leads → Engineers. Functional areas for BE-4 include: main injector and combustion chamber, oxygen-rich staged combustion preburner, turbopumps, valves and actuators, engine controls, propulsion test, and engine assembly.

Blue Origin's 2025 workforce pivot from R&D to manufacturing; driven by BE-4 deliveries for Vulcan and New Glenn; is shifting team composition. Manufacturing engineering, quality, and production test roles are growing relative to design engineering. Each functional area is estimated at 10-20 engineers for BE-4.

---

### New-Space Mid

#### Rocket Lab

**Org Model:** Compact functional; manufacturing deeply integrated with design
**Hierarchy Depth:** 3-5 levels
**Propulsion Headcount:** ~100-200 (estimated)
**Primary Products:** Rutherford (electric pump-fed LOx/RP-1), Archimedes (LOx/LNG ORSC)

Rocket Lab's propulsion team is organized functionally but with notably tight integration between design and manufacturing. Rutherford engines are 3D-printed (electron beam melting for the combustion chamber, regenerative cooling channels), which means the propulsion design team works directly with additive manufacturing engineers rather than handing off to a separate production organization.

Key leadership roles include VP Propulsion and Director of Propulsion Test Complex. The Archimedes engine development (for Neutron) has expanded the team significantly from the smaller Rutherford-era headcount. Rocket Lab received an AFRL digital engineering award for their propulsion development process, reflecting investment in model-based systems engineering.

The team structure covers: combustion devices, turbomachinery, propellant feed systems, propulsion test, engine controls, and propulsion manufacturing. The Archimedes team is structured similarly to BE-4 teams at Blue Origin but at smaller scale.

---

### Government

#### NASA Marshall Space Flight Center (MSFC)

**Org Model:** Functional bureaucracy with program overlay
**Hierarchy Depth:** 6-8 levels
**Propulsion Headcount:** ~500-800 civil servants in propulsion-related branches + ~2,000-3,000 contractors
**Primary Programs:** SLS core stage, RS-25 adaptation, upper stages, technology development

NASA MSFC is the US government's center of excellence for propulsion. The organizational structure is the deepest on this list: Engineering Directorate (ED) → Propulsion Systems Department (ER) → Division → Branch (coded ER01, ER02, etc.) → Team Lead → Engineers, with contractor teams embedded at every level.

The branch structure includes: liquid engine systems, combustion devices, turbomachinery, propellant management (feed systems), solid propulsion, propulsion test, engine health management, and advanced propulsion concepts. Each branch has a civil servant branch chief who directs both civil servant and contractor engineers. Contractor organizations (Jacobs, ERC, Syncom) provide the majority of engineering labor.

Total MSFC workforce is ~6,000-7,000; of which the Engineering Directorate is the largest organization. Propulsion-related branches (ER codes) collectively employ several hundred civil servants and several thousand contractors.

Key structural features:

- Civil servant + contractor model: civil servants provide technical authority and institutional memory; contractors provide engineering capacity
- Knowledge preservation mandate: procedures, reviews, and documentation requirements are extensive
- Program overlay: engineers in functional branches are assigned to programs (SLS, technology development) but report functionally to branch chiefs
- Review-heavy process: PDR, CDR, TRR, FRR gates with formal board structure

#### NASA Jet Propulsion Laboratory (JPL)

**Org Model:** FFRDC; functional sections
**Hierarchy Depth:** 5-7 levels
**Propulsion Headcount:** ~50-100 (propulsion is a small fraction of JPL)
**Primary Work:** In-space propulsion only (electric, monoprop, biprop); no launch vehicle engines

JPL's propulsion work is fundamentally different from the other organizations listed here. JPL does not build launch vehicles or large rocket engines. The propulsion team works on spacecraft propulsion: electric thrusters (ion, Hall-effect), monopropellant (hydrazine), and bipropellant systems for deep space missions.

The team is organized as a functional section within JPL's Engineering and Science Directorate. The structure is research-oriented rather than production-oriented: Section Manager → Group Supervisor → Technical Staff. JPL propulsion engineers tend to be specialists in a narrow domain (e.g., Hall thruster physics, propellant management in microgravity) rather than the broader systems-level generalists found at launch vehicle companies.

---

### Startups

#### Ursa Major

**Org Model:** Engine-centric; full-lifecycle mandate
**Hierarchy Depth:** 2-3 levels
**Propulsion Headcount:** ~15-40 (propulsion engineers; total company ~250)
**Primary Products:** Hadley (35 klbf LOx/RP-1), Lynx (under development)

Ursa Major is the closest structural analog to a generic 10-engineer propulsion group. Founded by former SpaceX and Blue Origin engineers, the company explicitly adopted the Responsible Engineer model but applied it to a "merchant engine" business model (selling engines to multiple vehicle integrators rather than building their own vehicle).

The primary technical authority is the "Engine Lead": a senior engineer who owns the full engine system. Below the Engine Lead, individual engineers own subsystems (injector, turbopump, valves, controls) with full-lifecycle responsibility from design through test through production support. The hierarchy is minimal: Engineer / Engine Lead → Director of Propulsion → VP / CTO.

Key structural features:

- Full-lifecycle mandate: each engineer is expected to support their subsystem from concept through production
- Engine-centric organization: the team is organized around the engine, not around functional disciplines
- Small teams force role compression: one person may cover combustion devices and thermal management
- SpaceX/Blue Origin cultural heritage: emphasis on speed, ownership, and direct VP access

#### Firefly Aerospace

**Org Model:** Mid-scale functional
**Hierarchy Depth:** 3-4 levels
**Propulsion Headcount:** ~25-75 (estimated)
**Primary Products:** Reaver (LOx/RP-1 tap-off), Lightning (upper stage), MLM (medium launch)

Firefly represents the transition from startup-flat to mid-scale functional organization. With ~700 employees total, the company has grown past the point where a purely flat structure works for propulsion. The propulsion team is organized functionally with dedicated sub-teams for combustion devices, turbomachinery, valves, propulsion test, and engine assembly.

The hierarchy is: Propulsion Engineer → Lead / Senior Engineer → Manager → Director → VP Engineering. This is deeper than Ursa Major but shallower than defense primes. The Reaver engine has been in production for Alpha launches; the team is now splitting focus between sustaining Reaver production and developing the new MLM engine.

#### Relativity Space

**Org Model:** AM-integrated propulsion team
**Hierarchy Depth:** 2-4 levels
**Propulsion Headcount:** ~30-60 (estimated)
**Primary Products:** Aeon R (LOx/LNG), Terran R upper stage engine

Relativity Space's propulsion team is uniquely structured around additive manufacturing integration. The Aeon R engine is designed for AM production (GRCop-42 copper alloy combustion chambers, a collaboration with NASA MSFC). This means the propulsion design team includes AM process engineers as core members rather than downstream production support.

The team structure reflects Relativity's overall flat culture inherited from SpaceX alumni. Engineers own subsystems end-to-end with AM-specific constraints baked into the design process from day one.

---

## Comparison Tables

### Organizational Model Comparison

| Company Type | Org Model | Hierarchy Depth (Eng to VP) | Primary Driver |
| --- | --- | --- | --- |
| Defense primes (NG, Aerojet, LM) | Strong matrix | 5-7 levels | DoD acquisition structure; deep specialization |
| Government NASA (MSFC) | Functional + program overlay | 6-8 levels | Knowledge preservation; civil servant + contractor model |
| New-space large (SpaceX) | Flat functional; no matrix | 2-3 levels | Speed; individual accountability (RE model) |
| New-space large (Blue Origin) | BU + functional hybrid | 3-5 levels | Balance of speed and program maturity |
| New-space mid (Rocket Lab) | Compact functional | 3-5 levels | Manufacturing integration with design |
| Startup (Ursa Major) | Flat; engine-centric | 2-3 levels | Small headcount; full-lifecycle ownership |
| Startup (Firefly) | Mid-scale functional | 3-4 levels | Growth from flat to functional |
| Generic Group (10) | Flat; lead compression | 2-3 levels | Small headcount; role compression |

### Sub-Team Size Comparison (Liquid Propulsion Engine Programs)

The "Generic Group (10)" column describes the archetype of a very early-stage propulsion
group (~10 engineers) operating at role compression.

| Sub-Team | Defense Prime | New-Space Large | New-Space Mid | Startup | Generic Group (10) |
| --- | --- | --- | --- | --- | --- |
| Combustion Devices | 15-30 | 10-20 | 8-15 | 3-8 | Shares Combustion/Thermal Lead |
| Turbomachinery | 10-20 | 8-15 | 5-15 | 2-5 | Shares Turbo/Feed Lead |
| Feed Systems | 8-15 | 5-10 | 5-10 | 2-5 | Shares Turbo/Feed Lead |
| Thermal Management | 5-10 | 3-8 | 3-8 | merged | Shares Combustion/Thermal Lead |
| Analysis & Modeling | 8-15 | 5-10 | 5-10 | 2-5 | Often a dotted-line analyst |
| Test Operations | 15-30 | 8-15 | 8-15 | 3-8 | Often company-wide, outside Propulsion |
| Manufacturing Eng. | 8-15 | 3-8 | 3-8 | 2-5 | Often company-wide, outside Propulsion |
| **Total** | **~100-200** | **~50-100** | **~30-80** | **~15-40** | **~10** |

### Total Propulsion Headcount by Company

| Company | Estimated Propulsion Headcount | Notes |
| --- | --- | --- |
| Aerojet Rocketdyne | ~5,000 | Propulsion is the entire company |
| NASA MSFC (propulsion) | ~3,000-4,000 | Civil servants + contractors |
| Northrop Grumman (Elkton) | ~700 | Dedicated propulsion campus |
| SpaceX | ~150-300 | Hawthorne + McGregor |
| Blue Origin (Engines BU) | ~200-400 | Dedicated engines business unit |
| Rocket Lab | ~100-200 | Growing with Archimedes development |
| Firefly Aerospace | ~25-75 | Estimated from total headcount |
| Relativity Space | ~30-60 | AM-integrated team |
| Ursa Major | ~15-40 | Merchant engine focus |
| Generic Group (10) | ~10 | Earliest-stage propulsion group archetype |

---

## Structural Patterns

### Functional vs. Matrix vs. Flat

Three organizational models dominate aerospace propulsion:

**Functional (defense primes, NASA):** Engineers belong to discipline-specific groups (combustion, turbo, feed systems) and develop deep expertise in one area. The matrix overlay assigns them to programs. This works when: programs are large enough to justify dedicated sub-teams, knowledge preservation matters (heritage engines), and the acquisition structure requires formal review gates. The cost is communication overhead: every design decision crosses multiple organizational boundaries.

**Flat functional (SpaceX, startups):** Engineers belong to functional areas but there is no matrix overlay. The Responsible Engineer owns a subsystem end-to-end. This works when: the team is small enough that everyone knows everyone, iteration speed matters more than process documentation, and the company can hire engineers capable of operating across design/analysis/test/manufacturing boundaries. The cost is knowledge concentration: if an RE leaves, the subsystem knowledge walks out the door.

**Engine-centric (Ursa Major):** The team is organized around the engine product rather than around functional disciplines. This is a variant of flat functional where the primary organizing principle is "this is your engine" rather than "this is your discipline." Works for merchant engine companies where the engine is the product, not a subsystem of a vehicle.

### The Responsible Engineer Model

SpaceX pioneered and Ursa Major adopted the RE model where a single engineer owns a complete subsystem. This contrasts with the traditional model where a design engineer hands off to an analyst, who hands off to a test engineer, who hands off to a manufacturing engineer. The RE model:

- Eliminates handoff losses between discipline silos
- Requires broader-skilled engineers (design + analysis + test + manufacturing awareness)
- Creates single points of failure (one person holds all the knowledge)
- Scales poorly past ~50-100 propulsion engineers (SpaceX has added more structure as headcount grew)

### Lead Compression

When a team is too small for dedicated sub-team leads in every discipline, leads must cover multiple areas. This is "lead compression": one person does the work that a larger organization splits across 2-3 leads.

In the generic 10-engineer group archetype, one lead covers combustion devices and thermal management while a second lead covers turbomachinery and feed systems. This is significant lead compression; even most startups have at least 3-5 people per discipline area. The closest structural analog is early-stage Ursa Major before they scaled past ~20 propulsion engineers.

Lead compression creates three risks:

1. **Bandwidth:** a lead covering 2 disciplines spends half as much time on each as a dedicated lead would
2. **Knowledge depth:** compressed leads must be generalists; they cannot develop the specialist depth that defense prime discipline chiefs have
3. **Succession fragility:** if a compressed lead leaves, two disciplines lose their technical authority simultaneously

Lead compression also has advantages at small scale:

1. **Interface simplicity:** fewer leads means fewer interfaces and faster decision-making
2. **Systems thinking:** a lead who owns combustion and thermal inherently integrates those disciplines rather than optimizing each in isolation
3. **Cost efficiency:** propulsion directors at startups cannot justify 7 separate sub-team leads for a 10-person team

### Manufacturing Integration vs. Separation

Defense primes and NASA traditionally separate design engineering from manufacturing engineering with a formal "throw it over the wall" handoff at CDR. New-space companies increasingly integrate manufacturing engineers into the design team from day one.

Rocket Lab is the strongest example: Rutherford engine design and additive manufacturing are inseparable. Relativity Space's GRCop-42 AM process for Aeon R combustion chambers is similar. At SpaceX, REs are expected to understand and support Raptor production.

### Test Operations: Embedded vs. Standalone

Test operations can be organized as part of the propulsion engineering team (embedded) or as a separate operations function reporting to VP Operations (standalone). Both models exist:

- **Embedded (SpaceX, Ursa Major):** propulsion test engineers report to the propulsion lead. REs support their own testing. This keeps the feedback loop tight but limits test infrastructure independence.
- **Standalone (defense primes, NASA MSFC):** test operations is a separate organization with its own hierarchy, facilities, and budget. The propulsion design team writes test requirements; the test organization executes. This scales better for large test campaigns but adds coordination overhead.
- **Hybrid (Rocket Lab, Blue Origin):** a Director of Propulsion Test Complex operates semi-independently but within the broader propulsion organization.

---

## Fluids and Propulsion Across Development Types

### Liquid Bi-Propellant: Full Fluids Scope for Reference

Liquid bi-propellant engines have the largest feed system scope. Both fuel and oxidizer must be stored, conditioned, pressurized, pumped (for pump-fed engines), routed through feedlines, metered through valves, and delivered to the injector. The feed system is duplicated for each propellant with additional cross-coupling through the engine cycle.

For a pump-fed liquid engine the feed system scope includes:

**Tank-to-pump:**

- Tank pressurization system (autogenous, helium blowdown, or regulated helium)
- Tank outlet and feedline (including anti-vortex devices, screens, and low-point drains)
- Prevalves and isolation valves
- Propellant conditioning (subcooling, thermal stratification management, slosh baffles at vehicle level)
- NPSH management: ensuring adequate net positive suction head at the pump inlet to prevent cavitation

**Pump-to-injector:**

- High-pressure feedlines downstream of the pump
- Main propellant valves (fuel and oxidizer)
- Trim orifices and flow balancing hardware
- Regenerative cooling jacket routing (if the feed system includes the cooling circuit)
- Bleed, bypass, and recirculation lines for pump start and shutdown transients
- Ignition system propellant feeds (for torch igniters or augmented spark igniters)

**Support systems:**

- Purge and drain systems (GN2 or GHe purges for pre-start conditioning and post-shutdown safing)
- Vent and relief systems
- Instrumentation (pressure, temperature, flow rate, vibration at key stations)
- Ground support equipment interfaces (fill, drain, vent, purge disconnects)

This full scope is why liquid bi-propellant programs at defense primes staff 8-15 engineers on feed systems alone; and why turbomachinery is a separate sub-team of similar size. The two propellant legs, the cycle coupling, and the start/shutdown transient choreography create enough work for dedicated teams on each.

A pressure-fed or single-leg propulsion team needs a feed systems lead, but the role can be roughly half the scope of a feed systems lead on a pump-fed liquid bi-propellant engine. A single propellant leg is comparable in complexity to one side of a bi-propellant engine's feed system; it needs pressurization, a main valve, feedlines, and instrumentation. A bi-propellant engine requires a full fuel-side mirror of all of those components in addition to the oxidizer side, which is what doubles the scope.

### Turbopump Integration Across System Types

Turbopumps are the highest-energy-density rotating machines in existence. A turbopump for a large liquid rocket engine can deliver tens of megawatts of shaft power from a package that weighs less than 100 kg. The turbopump is also the component most likely to cause an engine failure: bearing seizure, seal degradation, blade liberation, rotor dynamic instability, and cavitation-induced damage are all failure modes that have destroyed engines on the test stand and in flight.

The presence or absence of a turbopump is the sharpest dividing line in propulsion team structure:

**No turbopump (pressure-fed systems, solid motors, most small hybrids):**

- No turbomachinery sub-team needed
- Feed system complexity is lower (no high-pressure leg, no pump start/shutdown transients)
- Thermal management is decoupled from the feed system (no regenerative cooling circuit driven by pump pressure)
- Team can be 30-50% smaller than a pump-fed equivalent

**Turbopump present (pump-fed liquid, pump-fed hybrid, expander cycle):**

- Dedicated turbomachinery sub-team or at minimum a dedicated lead
- Rotor dynamics, bearing/seal design, blade aerodynamics, structural analysis of rotating components
- Pump-turbine matching: the turbine must deliver exactly the shaft power the pump requires at the design operating point
- Start and shutdown transient management: the pump must spin up through cavitation-prone low-speed regimes and shut down without destructive pressure surges
- Hot gas or supercritical fluid management on the turbine side
- Integration with the engine cycle (where does the turbine drive fluid come from; where does it go after the turbine?)

**Turbopump in a gas generator cycle (Merlin, Reaver, Hadley):**

- Turbine driven by a small, fuel-rich combustion gas generator
- Turbine exhaust is dumped overboard (open cycle) or into the nozzle at low pressure
- Turbomachinery team must design for hot (~800-1000 K) fuel-rich gas on the turbine side
- Feed system is relatively conventional: tank → pump → high-pressure feedlines → injector/chamber

**Turbopump in a staged combustion cycle (Raptor, BE-4, RS-25, Archimedes):**

- Turbine driven by preburner exhaust at very high pressure
- All turbine exhaust is routed into the main combustion chamber (closed cycle)
- Turbomachinery team must design for extreme pressures: pump discharge pressures of 30-70 MPa
- Seal requirements are severe: hot preburner gas must not leak into bearing cavities
- Interpropellant seals prevent fuel and oxidizer from mixing in the turbopump housing
- The turbomachinery team is typically the largest sub-team on a staged combustion engine program

**Turbopump in an expander cycle (RL-10, BE-3):**

- Turbine driven by propellant heated in the regenerative cooling jacket; no combustion upstream of the main chamber
- This creates a unique coupling: the thermal management system IS the turbine drive system
- Turbomachinery and thermal management cannot be designed independently; the heat pickup in the cooling jacket determines the turbine inlet conditions, which determine the available shaft power, which determines the pump discharge pressure, which determines the cooling jacket flow velocity, which determines the heat pickup. This is a closed loop.
- Turbopump speeds are typically lower than staged combustion (less energy available from heated propellant vs. preburner exhaust)
- Bearing and seal requirements are less severe than staged combustion (lower pressures, no hot gas) but still demanding

### Expander Cycle: Where Turbopumps and Thermal Are Inseparable

The expander cycle deserves specific attention because it creates an organizational challenge that other cycles do not. In a gas generator or staged combustion cycle, the turbine drive source (combustor or preburner) is a separate component from the cooling system. A turbomachinery engineer can design the turbine based on inlet conditions provided by the combustion devices team. The interface is a set of numbers: pressure, temperature, mass flow rate, gas composition.

In an expander cycle, the turbine drive source IS the cooling jacket. The propellant enters the cooling channels as a subcritical or supercritical liquid, absorbs heat from the chamber and nozzle walls, exits as a heated supercritical fluid, drives the turbine, and then flows to the injector. Every variable is coupled:

1. **Chamber heat flux** (owned by combustion devices) sets the total energy available to drive the turbine
2. **Cooling channel geometry** (owned by thermal management) determines the propellant exit temperature and pressure drop
3. **Turbine design** (owned by turbomachinery) extracts shaft power from the heated propellant and delivers it to the pump
4. **Pump design** (owned by turbomachinery) raises propellant pressure from tank conditions to cooling jacket inlet conditions
5. **Feedline and valve losses** (owned by feed systems) reduce the available pressure budget at every station

If any one of these is changed, the entire cycle balance shifts. A thermal engineer who increases cooling channel roughness to improve heat transfer also increases pressure drop, which changes the pump discharge pressure requirement, which changes the turbine power requirement, which changes the required turbine inlet temperature, which feeds back to the cooling channel design.

This coupling means that on an expander cycle engine, the turbomachinery lead, thermal management lead, and feed systems lead must work as a tightly integrated triad. At a defense prime with 50+ propulsion engineers, these three sub-teams hold frequent interface meetings and maintain a shared cycle balance model. At a startup with ~10 engineers, this triad often collapses into one or two people.

---

## Feed Systems and Turbomachinery Lead Responsibilities

The following sections comprehensively list the responsibilities that a lead of feed systems and turbomachinery would have. These are compiled from job descriptions, industry standards, and organizational patterns observed across the companies profiled above. At a defense prime, each list would map to a dedicated sub-team lead managing 8-20 engineers.

### Feed Systems Lead Responsibilities

#### System Architecture and Design

- Define the propellant feed system architecture: pressure-fed vs. pump-fed, pressurant selection (helium, autogenous, other), feedline routing and sizing
- Size and specify all feedlines, flex joints, bellows, and couplings for pressure, flow rate, thermal cycling, and vibration
- Perform hydraulic analysis: pressure drop budgets from tank outlet to injector inlet across all operating conditions (nominal, off-nominal, start transient, shutdown transient, throttle extremes)
- Design or specify the tank pressurization system: pressurization schedule, pressurant mass budget, heat exchange between pressurant gas and propellant, ullage collapse during acceleration
- Define NPSH requirements and margins for pump inlet conditions across the flight envelope including vehicle acceleration, slosh, and thermal stratification effects
- Select and specify propellant valves: main valves, isolation valves, check valves, relief valves, burst discs. Define requirements for flow coefficient, leakage rate, actuation speed, cycle life, and material compatibility
- Design purge, vent, and drain systems for pre-test conditioning, post-test safing, and ground operations
- Define ground support equipment (GSE) interfaces: fill and drain disconnects, vent connections, purge inlets, instrumentation feedthroughs

#### Analysis and Modeling

- Own the system-level hydraulic model: predict pressures, temperatures, and flow rates at every station in the feed system across all operating conditions
- Perform water hammer and pressure surge analysis for valve opening/closing transients
- Model propellant conditioning: subcooling requirements, two-phase flow management, geysering prevention, thermodynamic vent system sizing
- Analyze cavitation risk at pump inlets and valve seats under off-design conditions
- Perform thermal analysis of feedlines: heat leak, boil-off, chill-down timelines, pre-start conditioning sequences
- Model start and shutdown transient sequences: valve timing, pump spin-up, ignition sequence, chamber prime, safe shutdown
- Maintain the propellant budget: track mass, density, temperature, and quality at every station from tank to injector

#### Component Development and Test

- Develop or procure valve assemblies: manage valve supplier relationships or in-house valve development programs
- Define component-level acceptance test requirements for valves, regulators, filters, flex joints, and instrumentation
- Design and execute flow testing: characterize pressure drop, flow coefficient, and leakage for all feedline components
- Support propellant compatibility testing: verify material compatibility with propellants (LOx cleanliness, fuel compatibility, seal material selection)
- Manage instrumentation specification and calibration: pressure transducers, thermocouples, RTDs, flow meters, level sensors

#### Integration and Operations

- Define assembly procedures for feed system components: torque specs, seal installation, cleanliness requirements, LOx cleaning procedures
- Write the propellant loading and conditioning procedures for test stand and vehicle operations
- Define the start and shutdown sequences in coordination with the engine controls lead
- Support hot-fire test campaigns: monitor feed system pressures and temperatures in real time, call anomalies, participate in test readiness reviews
- Perform post-test data reduction: compare measured pressures, temperatures, and flow rates to predictions; update models based on test data
- Own the leak check and proof pressure test procedures for all feedline and fitting joints
- Define contamination control requirements: particulate cleanliness levels, flush procedures, inspection criteria

#### Interface Management

- Own the feed system interfaces with the vehicle: tank outlet conditions, structural mounting, thermal protection, vehicle-level propellant management
- Own the feed system interfaces with the turbopump: pump inlet conditions (pressure, temperature, quality, flow rate)
- Coordinate with combustion devices on injector inlet conditions
- Coordinate with thermal management on the regenerative cooling circuit if it is part of the feed system flow path (as it is in an expander cycle)
- Coordinate with test operations on test stand fluid systems, propellant storage, and GSE

### Turbomachinery Lead Responsibilities

#### Pump Design

- Define pump type and configuration: centrifugal (single or multi-stage), axial, inducer design for cavitation suppression
- Design impeller geometry: blade angles, number of blades, tip clearance, shroud vs. open impeller, specific speed selection
- Perform pump hydraulic analysis: head rise, efficiency, cavitation performance (NPSH required vs. available), off-design performance mapping
- Design inducer for low-NPSH operation: blade geometry, sweep, tip clearance, cavitation breakdown characteristics
- Analyze pump structural integrity: impeller stress (centrifugal, pressure, thermal), fatigue life, burst speed margin
- Manage pump housing and volute design: pressure containment, flow collection, diffusion, structural mounting

#### Turbine Design

- Define turbine type and configuration: axial (single or multi-stage), radial inflow, partial admission vs. full admission
- Design turbine blading: nozzle and rotor blade geometry, reaction ratio, work coefficient, loading parameter
- Perform turbine aerodynamic analysis: efficiency prediction, off-design performance, secondary flow losses
- Analyze turbine structural integrity: blade stress (centrifugal, gas bending, thermal), fatigue life, creep (if high temperature), blade vibration modes and Campbell diagram
- Define turbine inlet conditions based on the cycle: gas generator exhaust (hot, fuel-rich), preburner exhaust (very hot, high pressure), or heated propellant from cooling jacket (expander cycle: warm, supercritical)

#### Rotor Dynamics and Bearings

- Perform rotordynamic analysis: critical speed map, mode shapes, unbalance response, stability analysis (sub-synchronous whirl, cross-coupled stiffness)
- Select and design bearings: ball bearings (for lower-speed applications), hydrostatic bearings, hydrodynamic bearings, or hybrid. Define load capacity, speed limits, lubrication (propellant-cooled vs. dedicated lubricant), and life
- Design seals: labyrinth seals, floating ring seals, face seals, or lift-off seals. Define leakage rates, wear life, and thermal management
- For staged combustion cycles: design interpropellant seals that prevent fuel and oxidizer from mixing in the turbopump housing. This is among the most challenging seal design problems in propulsion.
- Define shaft material, heat treatment, and manufacturing process. Analyze shaft stress under combined bending, torsion, and axial loads
- Manage rotor balance requirements: initial balance grade, in-situ trim balance, allowable residual unbalance

#### Pump-Turbine Matching and Cycle Integration

- Perform pump-turbine matching: ensure the turbine delivers the required shaft power at the design operating point and across the throttle range
- Own the turbopump performance map: head-flow characteristic, efficiency map, power-speed curves
- Coordinate with the feed systems lead on pump inlet conditions (NPSH available, inlet pressure, inlet temperature)
- Coordinate with the thermal management lead on turbine inlet conditions (for expander cycles: propellant temperature and pressure exiting the cooling jacket)
- Coordinate with the combustion devices lead on injector inlet conditions (pump discharge feeds the injector through the cooling circuit or directly)
- Support cycle balance iteration: as chamber pressure, mixture ratio, or cooling design changes, re-match the turbopump to the updated cycle requirements
- Analyze start transient: pump spin-up through cavitation-prone low-speed regime, turbine power-speed buildup, bootstrap to steady-state

#### Structural and Manufacturing

- Define turbopump housing structural requirements: pressure containment, bolt pattern, seal gland geometry, instrumentation ports
- Specify materials for rotating and static components: impeller alloys (Inconel, titanium, aluminum depending on propellant and speed), turbine blade alloys (nickel superalloys for hot gas; Inconel or titanium for expander cycle), housing materials
- Define manufacturing processes: 5-axis machining for impellers and turbine blades, casting, forging, additive manufacturing for complex flow passages, EDM for small features
- Specify inspection and quality requirements: NDI (dye penetrant, X-ray, CT scan), dimensional inspection, surface finish requirements for flow passages, dynamic balance verification

#### Test and Validation

- Define turbopump acceptance test requirements: performance mapping, vibration survey, seal leakage check, bearing temperature monitoring
- Design water-flow test programs for pump hydraulic characterization before propellant testing
- Design spin test programs for rotor integrity verification
- Support engine-level hot-fire tests: monitor turbopump performance parameters (speed, pressures, temperatures, vibrations), identify anomalies
- Perform post-test teardown inspection: bearing wear, seal condition, blade erosion, housing erosion, particulate generation
- Maintain the turbopump failure modes and effects analysis (FMEA): identify credible failure modes, assess severity and likelihood, define mitigations

### Combined Feed Systems and Turbomachinery Lead

At companies with small propulsion teams (startups), one person can cover both feed systems and turbomachinery. The combined scope means a single lead is responsible for:

**Everything from tank outlet to injector inlet:** pressurization, feedlines, valves, turbopumps (fuel and oxidizer), high-pressure lines, purge/vent/drain, instrumentation, and GSE interfaces. The only propulsion subsystems NOT in this scope are the combustion chamber/nozzle and the injector face (owned by combustion devices/thermal) and the engine controller (typically a separate function or shared with avionics).

The combined lead must be qualified across both domain areas but does not need the same depth as a dedicated specialist at a defense prime. The practical reality is triage: a combined lead at a startup spends 80% of their time on the highest-risk items (turbopump rotor dynamics, cavitation, valve timing, NPSH margins) and 20% on the lower-risk items (feedline sizing, purge system design, instrumentation selection). The lower-risk items still need to be done correctly, but they are more forgiving of less-detailed analysis.

Key qualifications for the combined role:

- **Fluid mechanics fundamentals:** compressible and incompressible flow, two-phase flow, cavitation physics, water hammer
- **Turbomachinery fundamentals:** pump and turbine aerodynamics, rotordynamics, bearing and seal design
- **Thermodynamics:** supercritical fluid behavior (critical for expander cycles), heat transfer in cooling channels, propellant conditioning
- **Structural analysis:** rotating component stress, pressure vessel design, fatigue and fracture mechanics for high-cycle components
- **System-level thinking:** ability to maintain the full pressure/temperature/flow budget from tank to injector and iterate cycle balance with thermal and combustion leads
- **Test support:** ability to write test procedures, monitor real-time data, and diagnose anomalies across the full feed system and turbopump
- **Propellant handling knowledge:** LOx cleanliness, material compatibility, cryogenic handling safety, hazardous operations procedures
- **Manufacturing awareness:** turbopump machining, casting, and inspection processes; valve and fitting procurement and quality control

The combined role is viable at small scale because many of the analysis tools and physical intuitions transfer between feed systems and turbomachinery. The domains are more continuous than they appear from a defense-prime org chart where they are separate sub-teams with separate leads.

The risk of the combined role is that turbomachinery is deep enough to be a full career specialty. Rotor dynamics alone has caused more engine program delays than almost any other single discipline. A combined lead must know when they are approaching the limits of their turbomachinery knowledge and need external consultation; whether from analysis contractors, bearing/seal vendors, or advisory engineers with dedicated turbomachinery backgrounds.

---

## Fluids as a Separate Department from Propulsion

At most aerospace companies, fluid systems engineering is a sub-team within propulsion. Feed systems, propellant management, and turbomachinery report to the propulsion lead. This is the model described throughout this document.

However, some organizations treat "fluids" as a separate peer-level department to propulsion: a distinct team at the same organizational level, coordinating with propulsion rather than reporting into it. This separation is worth understanding because it changes the interface structure, hiring, and scope of what the propulsion team actually owns.

### Where Fluids Is a Peer Department

#### Rocket Lab: Fluid Systems Department

Rocket Lab explicitly separates vehicle-level fluid systems from engine propulsion. The "Fluid Systems department" is named as a standalone team that "coordinates with component design, GSE, propulsion, GNC and other interrelated teams to solve multidisciplinary issues." The propulsion team (Archimedes engine development) owns engine internals; the Fluid Systems department owns the vehicle-level fluid network: pressurant systems, propellant management, ignition systems, facility fluids, and HVAC systems on the launch vehicle.

This separation means the propulsion team at Rocket Lab does not own vehicle-level feedlines, tank pressurization, or propellant conditioning. Those belong to Fluid Systems. The interface between the two teams is at the engine inlet and outlet: the Fluid Systems department delivers propellant at specified conditions to the engine inlet, and the propulsion team owns everything downstream of that interface.

#### Relativity Space: Fluids as a CTO-Level Domain

Relativity Space's CTO oversees "structures & mechanisms, propulsion, fluids, avionics, flight sciences, technology development, and program management." This explicitly places "fluids" and "propulsion" as separate peer-level domains under the CTO. Relativity has a dedicated Senior Manager for Vehicle Fluid Systems and a separate Vehicle Fluid Systems Supply Chain manager; these are distinct from propulsion leadership.

The separation at Relativity follows the same pattern as Rocket Lab: the propulsion team owns the engine (Aeon R); the fluids team owns vehicle-level fluid distribution, pressurant systems, and propellant management.

#### Blue Origin: Vehicle Fluid Systems Separate from Engines BU

Blue Origin has a dedicated Fluid Systems team for the New Glenn vehicle that is organizationally separate from the Engines Business Unit (which owns BE-4 and BE-3U development). Vehicle-level Fluid Systems roles include "Fluid Systems Engineer" and "Fluid Systems Integrator" for upper stage and booster work. The scope covers cryogenic propellant storage, high-pressure gas transport, regulation and supply networks, pneumatically actuated valves, and pressurized fluid systems.

At the engine level, feed systems and turbomachinery remain within the Engines BU. The organizational boundary is at the engine interface: the vehicle Fluid Systems team delivers propellant to the engine, and the Engines BU owns everything from engine inlet to nozzle exit. Blue Origin also has a "Technical Fellow, New Glenn Fluid Systems" position, indicating senior standalone discipline leadership at the vehicle level.

Blue Origin maintains a combined early-career role ("Fluid Systems & Propulsion Engineer I"), suggesting that at junior levels both areas may be covered; but at senior levels the tracks diverge.

#### NASA KSC: Propellants and Life Support Branch

NASA Kennedy Space Center's Propellants and Life Support (PLS) Branch operates under the Spaceport Integration and Services Directorate; entirely outside any propulsion engineering chain. This branch is NASA's Responsible Center for agency-wide aerospace fluids acquisition and management. It handles receiving, storing, and delivering over 22 liquid propellants, pressurants, chemicals, and special fluids. The PLS Branch is a ground operations and safety organization, not a flight propulsion organization.

#### NASA Glenn Research Center: Fluids and Cryogenic Systems Branch

NASA Glenn has a named Fluids and Cryogenic Systems Branch that sits alongside (not within) the propulsion research division. Its scope includes cross-cutting fluids engineering, cryogenic fluid management (CFM) systems research, fluid component specification, and cryogenic system performance analysis. Glenn's 2014 reorganization established separate divisions for power, propulsion, materials and structures, communications, and systems engineering; cryogenic fluid management is a standalone function.

#### NASA Goddard: Cryogenics and Fluids Branch

NASA Goddard's Cryogenics and Fluids Branch resides within the Instrument Systems and Technology Division (Code 550), not within the propulsion division (Code 520). The branch designs and develops low-temperature cooling systems and cryogenic fluid management for spaceflight applications. Propulsion and fluids are in different divisions of the same Engineering and Technology Directorate.

### Where Fluids Reports to Propulsion

The traditional model: fluids and feed systems report to the propulsion lead.

- **NASA MSFC:** The Fluid Dynamics Branch (ER42) is within the Propulsion Systems Department. Roughly 50 engineers work on propellant delivery CFD, combustion-driven flows, unsteady flows, and acoustics; all under propulsion.
- **ULA:** Hydraulics, pneumatics, and cryogenic fluid systems all fall under the Propulsion Analysis team. A single "Senior Propulsion and Thermodynamics Analysis Engineer" role covers cryogenic, non-cryogenic, hydraulic, and pneumatic systems.
- **NASA JSC:** The Energy Systems Division (EP) combines propulsion systems, fluid systems, pyrotechnics, and power systems under one division.
- **Aerojet Rocketdyne:** As a propulsion-only company, all fluid handling is part of propulsion by definition.
- **SpaceX:** Vehicle-level feedline design (e.g., Raptor engine feedline for Starship) remains within the propulsion organization, though launch site fluid systems have some functional separation.

### The Separation Pattern

The pattern is consistent: when fluids splits from propulsion, the boundary is at the engine interface.

| Scope | Stays With Propulsion | Moves to Fluids Department |
| --- | --- | --- |
| Engine-internal feed systems | Yes | No |
| Turbopump | Yes | No |
| Engine-to-injector plumbing | Yes | No |
| Vehicle-level feedlines | Sometimes | Yes |
| Tank pressurization | Sometimes | Yes |
| Propellant conditioning | Sometimes | Yes |
| Pressurant systems (GHe, GN2) | No | Yes |
| Vehicle pneumatics | No | Yes |
| Launch pad fluid systems | No | Yes |
| GSE propellant handling | No | Yes |

Companies that make the split tend to be vehicle-level integrators building their own launch vehicle (Rocket Lab, Relativity, Blue Origin, SpaceX at the launch site level). The engine is a self-contained product with clear inlet/outlet interfaces; everything upstream of the engine inlet belongs to the vehicle fluids team.

Companies where propulsion IS the product (Aerojet Rocketdyne, Ursa Major) never make this split because there is no vehicle-level scope to separate out. Government centers split based on historical organizational structure and mission: MSFC (flight propulsion center) keeps fluids under propulsion; KSC (launch operations center) keeps fluids under spaceport integration; Glenn and Goddard split fluids into standalone research branches.

### Implications for Team Structure Decisions

The fluids-vs-propulsion boundary matters for three reasons:

1. **Hiring:** a vehicle Fluid Systems department hires fluid mechanics generalists who understand pressurization, cryogenics, pneumatics, and plumbing across the whole vehicle. A propulsion feed systems sub-team hires propulsion specialists who understand how the feed system integrates with the engine cycle. The skill profiles overlap but are not identical.

2. **Interface ownership:** when fluids is separate, the engine inlet interface becomes a formal boundary with an ICD (Interface Control Document). When fluids is within propulsion, the "interface" between tank and engine is internal to the team and is managed informally.

3. **Scaling trigger:** companies tend to separate fluids from propulsion as they grow past ~50-100 propulsion engineers. At small scale (Ursa Major and similar startups), the vehicle fluid scope is small enough that it fits within propulsion. At vehicle-integrator scale (Rocket Lab Neutron, Blue Origin New Glenn), the vehicle fluid network is complex enough to justify a dedicated team.

### Director of Fluids (Peer-Level to Propulsion)

At companies where fluids is a separate department at the same organizational level as propulsion, the Director of Fluids (or equivalent: Senior Manager of Vehicle Fluid Systems, VP Fluid Systems) owns a fundamentally different scope than a feed systems lead who reports into propulsion. The role is vehicle-scoped rather than engine-scoped, and the team operates as an independent engineering organization with its own headcount, budget, and technical authority.

**Core responsibilities of a Director of Fluids:**

- Own the complete vehicle-level fluid architecture: every fluid pathway from tank through vehicle feedlines to the engine interface, plus all pressurant, pneumatic, vent, drain, and purge lines
- Define and maintain the engine inlet Interface Control Document (ICD): pressure, temperature, flow rate, quality (vapor fraction), cleanliness, and dynamic environment at the engine interface boundary
- Own the tank pressurization system end-to-end: pressurant source (GHe, autogenous), pressurant storage and regulation, pressurization schedule across the flight profile, ullage collapse modeling, and pressurant mass budget
- Design vehicle-level propellant conditioning: subcooling systems, recirculation loops, thermal stratification management, slosh baffle specification, and chill-down procedures
- Own vehicle pneumatic systems: valve actuation gas, separation system pneumatics, and any pneumatically driven mechanisms
- Specify and procure vehicle-level fluid components: propellant valves, check valves, relief valves, regulators, filters, flex joints, disconnects, and instrumentation (pressure transducers, temperature sensors, flow meters, level sensors)
- Own launch pad and GSE fluid interfaces: fill and drain systems, propellant loading procedures, ground-side pressurization, pre-launch chill-down, and pad abort safing sequences
- Manage cryogenic fluid handling safety: LOx cleanliness protocols, material compatibility reviews, hazardous operations procedures, and cryogenic PPE requirements
- Coordinate with the propulsion director on engine-level feed system and turbopump design to ensure vehicle-level delivery matches engine inlet requirements across all operating conditions
- Coordinate with structures on tank design interfaces: tank outlet geometry, anti-vortex devices, slosh baffle integration, and structural loads from fluid mass
- Coordinate with avionics on fluid system instrumentation and control: valve commanding, propellant level sensing, leak detection, and automated safing logic
- Own vehicle-level hydraulic analysis: pressure drop budgets from tank to engine interface, water hammer analysis for valve events, two-phase flow and geysering risk, and coupled fluid-structural dynamics (POGO)
- Support launch operations: develop propellant loading timelines, monitor fluid system health during countdown, define abort criteria for fluid anomalies

**How the Director of Fluids differs from a feed systems lead within propulsion:**

| Dimension | Feed Systems Lead (Under Propulsion) | Director of Fluids (Peer to Propulsion) |
| --- | --- | --- |
| Scope boundary | Tank outlet to injector inlet (engine-centric) | Tank through vehicle to engine interface (vehicle-centric) |
| Turbopump ownership | Typically shares ownership or coordinates closely with a turbomachinery lead in the same propulsion team | Does not own the turbopump; that stays with the propulsion/engine team |
| Engine internals | Owns or co-owns engine-internal feed passages, manifolds, and injector supply | Does not touch anything downstream of the engine interface |
| Tank pressurization | Owns if within propulsion; sometimes shared with structures | Always owns: this is the core of the vehicle fluids scope |
| Vehicle pneumatics | Rarely owns; usually belongs to a separate vehicle systems team | Always owns: vehicle pneumatics are part of the fluid architecture |
| GSE and launch ops fluids | Sometimes owns; depends on company structure | Always owns: pad-side fluid handling is a primary responsibility |
| Interface formality | Informal internal interface within the propulsion team | Formal ICD at the engine boundary; changes require cross-team review |
| Reporting chain | Reports to Director or VP of Propulsion | Reports to VP Engineering or CTO at the same level as the propulsion director |
| Headcount | Typically 5-15 engineers within propulsion | 10-30 engineers as a standalone department at vehicle-integrator scale |
| Budget authority | Operates within the propulsion team budget | Owns a separate departmental budget for fluid components, test articles, and GSE |

**When does the Director of Fluids role emerge?**

The role appears when three conditions converge:

1. The company is a vehicle integrator (not just an engine supplier): there is a vehicle-level fluid network complex enough to warrant a dedicated team
2. The propulsion team has grown past ~50-100 engineers: the vehicle fluids scope is large enough that it can no longer be handled as a side responsibility of the propulsion feed systems lead
3. The engine has a well-defined interface: the engine is treated as a "black box" by the vehicle team, receiving propellant at specified conditions and returning thrust. This clean interface enables the organizational split

At companies like Ursa Major or Aerojet Rocketdyne where the product IS the engine, this role never exists because there is no vehicle-level scope. At generic 10-engineer group scale (~10 propulsion engineers), the vehicle fluids scope is small enough that it fits within the combined feed systems and turbomachinery lead role. If and when a team scales to vehicle-integrator size with a dedicated launch vehicle program, the vehicle fluids scope becomes a natural candidate for separation.

---

## Where a Generic 10-Engineer Group Fits

The generic 10-engineer group archetype sits at the small end of the industry spectrum. With ~10 engineers and 2 leads covering 4 disciplines, such a group operates with more lead compression than any other organization in this comparison.

**Closest structural analogs:**

- **Early Ursa Major (~2019-2020):** before scaling to 40+ propulsion engineers, Ursa Major operated with a similarly small team and significant role compression. The "Engine Lead" model at Ursa Major is the closest cultural match.
- **Early Firefly (~2018-2019):** before scaling to 700+ total employees, Firefly's propulsion team was in the 10-20 person range with compressed lead roles.

**Key structural observations:**

1. A 2-3 level hierarchy (Engineer → Propulsion Design Lead → VP Engineering) matches SpaceX and startup patterns
2. Lead compression (2 leads across 4 disciplines) is more aggressive than typical startups (which usually have 3-5 per discipline area even at small scale)
3. Analysis on a dotted line rather than embedded in the propulsion team is unusual; most organizations at every scale embed their analysts within the propulsion team
4. The team is organized functionally by discipline area rather than engine-centrically; this is the standard model at this scale

---

## Propulsion Management Structure Flowcharts

The following diagrams show the propulsion engineering management hierarchy for each company type, from executive level down to individual contributor. Each represents the typical reporting chain for a propulsion engineer.

### Defense Prime (Northrop Grumman, Aerojet Rocketdyne)

```mermaid
graph LR
    VP["VP Propulsion"]
    SD["Senior Director"]
    PD1["Program Director A"]
    PD2["Program Director B"]
    DC1["Discipline Chief:<br/>Combustion"]
    DC2["Discipline Chief:<br/>Turbomachinery"]
    DC3["Discipline Chief:<br/>Feed Systems"]
    DC4["Discipline Chief:<br/>Thermal"]
    DC5["Discipline Chief:<br/>Test Engineering"]
    TL1["Team Lead<br/>(10-20 eng)"]
    TL2["Team Lead<br/>(10-20 eng)"]
    TL3["Team Lead<br/>(8-15 eng)"]
    TL4["Team Lead<br/>(5-10 eng)"]
    TL5["Team Lead<br/>(15-30 eng)"]
    ENG["Engineers"]

    VP --> SD
    SD --> PD1
    SD --> PD2
    PD1 -.->|matrix| DC1
    PD1 -.->|matrix| DC2
    PD2 -.->|matrix| DC3
    DC1 --> TL1
    DC2 --> TL2
    DC3 --> TL3
    DC4 --> TL4
    DC5 --> TL5
    TL1 --> ENG
    TL2 --> ENG
    TL3 --> ENG
    TL4 --> ENG
    TL5 --> ENG

    style VP fill:#d9a34a,color:#000
    style SD fill:#1a4a6e,color:#fff
    style PD1 fill:#7cb342,color:#000
    style PD2 fill:#7cb342,color:#000
    style DC1 fill:#2d5016,color:#fff
    style DC2 fill:#2d5016,color:#fff
    style DC3 fill:#2d5016,color:#fff
    style DC4 fill:#2d5016,color:#fff
    style DC5 fill:#2d5016,color:#fff
```

*5-7 levels. Strong matrix: engineers report functionally to discipline chiefs but are matrixed to program directors. Deep specialization per discipline. ~100-200 propulsion engineers.*

### NASA MSFC (Government)

```mermaid
graph LR
    AD["Associate Administrator"]
    DIR["Center Director"]
    ED["Engineering Directorate<br/>Director"]
    PSD["Propulsion Systems<br/>Department (ER)"]
    DIV1["Liquid Engine<br/>Systems Division"]
    DIV2["Solid Propulsion<br/>Division"]
    BR1["Branch Chief:<br/>Combustion Devices"]
    BR2["Branch Chief:<br/>Turbomachinery"]
    BR3["Branch Chief:<br/>Propellant Mgmt."]
    BR4["Branch Chief:<br/>Propulsion Test"]
    TL["Team Lead"]
    CS["Civil Servant<br/>Engineers"]
    CTR["Contractor<br/>Engineers"]

    AD --> DIR
    DIR --> ED
    ED --> PSD
    PSD --> DIV1
    PSD --> DIV2
    DIV1 --> BR1
    DIV1 --> BR2
    DIV1 --> BR3
    DIV1 --> BR4
    BR1 --> TL
    TL --> CS
    TL --> CTR

    style AD fill:#d9a34a,color:#000
    style DIR fill:#d9a34a,color:#000
    style ED fill:#1a4a6e,color:#fff
    style PSD fill:#1a4a6e,color:#fff
    style DIV1 fill:#2d5016,color:#fff
    style DIV2 fill:#2d5016,color:#fff
    style BR1 fill:#4a9926,color:#fff
    style BR2 fill:#4a9926,color:#fff
    style BR3 fill:#4a9926,color:#fff
    style BR4 fill:#4a9926,color:#fff
    style CS fill:#555,color:#fff
    style CTR fill:#555,color:#fff
```

*6-8 levels. Functional bureaucracy with program overlay. Civil servants direct contractor teams. Branch codes (ER01, ER02) identify each discipline. ~500-800 civil servants + ~2,000-3,000 contractors in propulsion.*

### SpaceX (New-Space Large, Flat)

```mermaid
graph LR
    VP["VP Propulsion"]
    TL1["Team Lead:<br/>Combustion Devices"]
    TL2["Team Lead:<br/>Turbomachinery"]
    TL3["Team Lead:<br/>Valves & Feed Systems"]
    TL4["Team Lead:<br/>Propulsion Test"]
    TL5["Team Lead:<br/>Ignition Systems"]
    TL6["Team Lead:<br/>Propulsion Mfg."]
    RE1["RE<br/>(subsystem owner)"]
    RE2["RE<br/>(subsystem owner)"]
    RE3["RE<br/>(subsystem owner)"]

    VP --> TL1
    VP --> TL2
    VP --> TL3
    VP --> TL4
    VP --> TL5
    VP --> TL6
    TL1 --> RE1
    TL2 --> RE2
    TL3 --> RE3

    style VP fill:#d9a34a,color:#000
    style TL1 fill:#2d5016,color:#fff
    style TL2 fill:#2d5016,color:#fff
    style TL3 fill:#2d5016,color:#fff
    style TL4 fill:#2d5016,color:#fff
    style TL5 fill:#2d5016,color:#fff
    style TL6 fill:#2d5016,color:#fff
    style RE1 fill:#4a9926,color:#fff
    style RE2 fill:#4a9926,color:#fff
    style RE3 fill:#4a9926,color:#fff
```

*2-3 levels. No matrix. Responsible Engineers own subsystems cradle to grave. ~5-10 REs per functional area. ~150-300 propulsion engineers total.*

### Blue Origin (New-Space Large, Hybrid)

```mermaid
graph LR
    VP["VP Engines BU"]
    DIR1["Director:<br/>BE-4 Program"]
    DIR2["Director:<br/>BE-3U / BE-7"]
    MGR1["Manager:<br/>Injector & Chamber"]
    MGR2["Manager:<br/>Turbopumps"]
    MGR3["Manager:<br/>Valves & Actuators"]
    MGR4["Manager:<br/>Engine Controls"]
    MGR5["Manager:<br/>Propulsion Test"]
    TL["Team Lead<br/>(10-20 eng)"]
    ENG["Engineers"]

    VP --> DIR1
    VP --> DIR2
    DIR1 --> MGR1
    DIR1 --> MGR2
    DIR1 --> MGR3
    DIR1 --> MGR4
    DIR1 --> MGR5
    MGR1 --> TL
    TL --> ENG

    style VP fill:#d9a34a,color:#000
    style DIR1 fill:#1a4a6e,color:#fff
    style DIR2 fill:#1a4a6e,color:#fff
    style MGR1 fill:#2d5016,color:#fff
    style MGR2 fill:#2d5016,color:#fff
    style MGR3 fill:#2d5016,color:#fff
    style MGR4 fill:#2d5016,color:#fff
    style MGR5 fill:#2d5016,color:#fff
```

*3-5 levels. Dedicated Engines Business Unit with own P&L. More structured than SpaceX but flatter than defense primes. ~200-400 propulsion engineers.*

### Rocket Lab (New-Space Mid)

```mermaid
graph LR
    VP["VP Propulsion"]
    DIR["Director:<br/>Propulsion Test Complex"]
    TL1["Team Lead:<br/>Combustion"]
    TL2["Team Lead:<br/>Turbomachinery"]
    TL3["Team Lead:<br/>Feed Systems"]
    TL4["Team Lead:<br/>Engine Controls"]
    TL5["Team Lead:<br/>Propulsion Mfg."]
    ENG["Engineers<br/>(5-15 per area)"]

    VP --> DIR
    VP --> TL1
    VP --> TL2
    VP --> TL3
    VP --> TL4
    VP --> TL5
    DIR --> ENG
    TL1 --> ENG
    TL2 --> ENG

    style VP fill:#d9a34a,color:#000
    style DIR fill:#1a4a6e,color:#fff
    style TL1 fill:#2d5016,color:#fff
    style TL2 fill:#2d5016,color:#fff
    style TL3 fill:#2d5016,color:#fff
    style TL4 fill:#2d5016,color:#fff
    style TL5 fill:#2d5016,color:#fff
```

*3-5 levels. Compact functional with manufacturing deeply integrated into design. Test complex as semi-independent organization. ~100-200 propulsion engineers.*

### Startup (Ursa Major, Early Firefly)

```mermaid
graph LR
    CTO["VP / CTO"]
    DOP["Director of Propulsion"]
    EL["Engine Lead<br/>(full system owner)"]
    E1["Engineer:<br/>Injector + Combustion"]
    E2["Engineer:<br/>Turbopump"]
    E3["Engineer:<br/>Valves + Feed"]
    E4["Engineer:<br/>Controls"]
    E5["Engineer:<br/>Test"]

    CTO --> DOP
    DOP --> EL
    EL --> E1
    EL --> E2
    EL --> E3
    EL --> E4
    EL --> E5

    style CTO fill:#d9a34a,color:#000
    style DOP fill:#1a4a6e,color:#fff
    style EL fill:#2d5016,color:#fff
    style E1 fill:#4a9926,color:#fff
    style E2 fill:#4a9926,color:#fff
    style E3 fill:#4a9926,color:#fff
    style E4 fill:#4a9926,color:#fff
    style E5 fill:#4a9926,color:#fff
```

*2-3 levels. Engine-centric: organized around the engine product. Engine Lead is primary technical authority. Full-lifecycle ownership per engineer. ~15-40 propulsion engineers.*

### Generic Small Group (Lead Compression)

```mermaid
graph LR
    VPE["VP Engineering"]
    PDL["Propulsion Design Lead"]
    L1["Combustion/Thermal Lead"]
    L2["Turbo/Feed Systems Lead"]
    A["Analyst<br/>(dotted line)"]
    E1["Turbopump RE"]
    E2["Igniter RE"]
    E3["Nozzle RE"]
    E4["Injector RE"]
    E5["Propulsion Engineer"]
    E6["Propulsion Engineer"]

    VPE --> PDL
    PDL --> L1
    PDL --> L2
    PDL -.- A
    L1 --> E2
    L1 --> E3
    L1 --> E4
    L1 --> E5
    L1 --> E6
    L2 --> E1

    style VPE fill:#d9a34a,color:#000
    style PDL fill:#ffb300,color:#000
    style L1 fill:#2d5016,color:#fff
    style L2 fill:#2d5016,color:#fff
    style A fill:#555,color:#fff
    style E1 fill:#4a9926,color:#fff
    style E2 fill:#4a9926,color:#fff
    style E3 fill:#4a9926,color:#fff
    style E4 fill:#4a9926,color:#fff
    style E5 fill:#4a9926,color:#fff
    style E6 fill:#4a9926,color:#fff
```

*2-3 levels. Lead compression: 2 leads across 4 disciplines (combustion + thermal, turbomachinery + feed systems). Analysis on dotted line. Test operations and manufacturing engineering external. ~10 engineers. Roles shown are generic placeholders.*

---

## References

Data is drawn from publicly available sources. Key sources by company:

- **Northrop Grumman:** Corporate propulsion systems page; Elkton Propulsion Innovation Center news (2025)
- **Aerojet Rocketdyne / L3Harris:** Wikipedia; 2026 Missile Solutions restructuring coverage
- **Lockheed Martin:** The Official Board org chart; Space division structure
- **SpaceX:** Fortune organizational analysis; Valispace engineering blog; job posting data
- **Blue Origin:** Wikipedia; org chart sources; BE-4 program coverage
- **Rocket Lab:** Corporate structure; AFRL digital engineering award; Archimedes development news
- **NASA MSFC:** Capabilities page; fact sheet; Engineering Directorate structure
- **NASA JPL:** Electric Propulsion Lab page; institutional structure
- **Ursa Major:** Corporate about page; Wikipedia; funding and headcount data
- **Firefly Aerospace:** Wikipedia; Contrary Research analysis; employee headcount data
- **Relativity Space:** GRCop-42 / NASA MSFC collaboration; AM propulsion publications

---

## Liquid Bi-Propellant Engine Component Breakdown

The following charts show the component hierarchy of a generic pump-fed liquid bi-propellant rocket engine on a gas-generator cycle. In this architecture both propellants are liquid: there are two propellant legs (fuel and oxidizer), each with its own turbopump, feedline, tank, and tank-pressurization system. A gas generator burns a small fuel-rich propellant flow to drive the turbine(s); turbine exhaust dumps overboard or into the nozzle at low pressure. The main combustion chamber is a regeneratively cooled liquid thrust chamber; regenerative cooling provides thermal management of the chamber and nozzle walls and is not the turbine power source. This is the most broadly applicable liquid engine architecture and maps cleanly onto the discipline structure described above.

Each branch can be mapped to a Responsible Engineer ownership area; see `REroleSummaries.md` for the compact role definitions.

### Combustion Assembly

```mermaid
graph LR
    CA["Combustion<br/>Assembly"]

    INJ["Bi-Propellant Injector"]
    FG["Combustion Chamber<br/>(regen-cooled)"]
    NOZ["Nozzle"]
    IGN["Igniter System"]
    GG["Gas Generator<br/>(drives turbine)"]
    CJ["Regenerative<br/>Cooling Jacket"]

    CA --> INJ
    CA --> FG
    CA --> NOZ
    CA --> IGN
    CA --> GG
    CA --> CJ

    %% Bi-Propellant Injector (both fuel and oxidizer manifolds)
    INJB["Injector Body<br/>& Faceplate"]
    ELEM["Injection Elements<br/>(impinging, coaxial,<br/>pintle, swirl)"]
    OMAN["Oxidizer Manifold"]
    FMAN["Fuel Manifold"]
    DOME["Propellant Domes<br/>(fuel & oxidizer)"]
    STAB["Stability Devices<br/>(baffles, acoustic<br/>cavities, resonators)"]
    FCOOL["Face Cooling<br/>(film, transpiration)"]
    ISEAL["Injector-to-Chamber<br/>Seal & Bolts"]

    INJ --> INJB
    INJ --> ELEM
    INJ --> OMAN
    INJ --> FMAN
    INJ --> DOME
    INJ --> STAB
    INJ --> FCOOL
    INJ --> ISEAL

    %% Combustion Chamber (regeneratively cooled liquid thrust chamber)
    GRAIN["Chamber Barrel<br/>/ Liner"]
    PORT["Regenerative Cooling<br/>Channels"]
    BOND["Throat<br/>(highest heat flux)"]
    CASE["Chamber Structural<br/>Jacket / Shell"]
    AFT["Chamber-to-Nozzle<br/>Interface"]
    GINSUL["Thermal Barrier<br/>Coating"]

    FG --> GRAIN
    FG --> PORT
    FG --> BOND
    FG --> CASE
    FG --> AFT
    FG --> GINSUL

    %% Nozzle
    THROAT["Throat Section<br/>(highest heat flux)"]
    CONV["Convergent Section"]
    DIV["Divergent Bell<br/>(Rao optimum,<br/>truncated ideal)"]
    NCOOL["Nozzle Regen Channels<br/>(fuel coolant;<br/>thermal management)"]
    NEXT["Nozzle Extension<br/>(radiation-cooled<br/>or ablative)"]
    STIFF["Stiffening Ribs<br/>& Exit Lip"]

    NOZ --> THROAT
    NOZ --> CONV
    NOZ --> DIV
    NOZ --> NCOOL
    NOZ --> NEXT
    NOZ --> STIFF

    %% Igniter
    ITYPE["Igniter Type<br/>(torch, pyrotechnic,<br/>or catalytic)"]
    SPARK["Spark Plug /<br/>Exciter"]
    IFEED["Igniter Propellant<br/>Feed & Valves"]
    IPORT["Igniter Port<br/>& Flame Tube"]

    IGN --> ITYPE
    IGN --> SPARK
    IGN --> IFEED
    IGN --> IPORT

    %% Gas Generator (burns fuel-rich flow to drive the turbine)
    GGCH["GG Combustor<br/>(fuel-rich)"]
    GGINJ["GG Injector<br/>(fuel & oxidizer taps)"]
    GGIGN["GG Igniter"]
    GGEXH["Turbine Exhaust Duct<br/>(overboard or nozzle dump)"]

    GG --> GGCH
    GG --> GGINJ
    GG --> GGIGN
    GG --> GGEXH

    %% Regenerative Cooling Jacket (thermal management only; not turbine drive)
    CJIN["Coolant Inlet<br/>Manifold<br/>(fuel from pump)"]
    CHAN["Cooling Channels<br/>(milled, printed,<br/>or tubular)"]
    CJOUT["Coolant Outlet<br/>Manifold<br/>(heated fuel to injector)"]
    CJLIN["Channel Liner<br/>(GRCop, CuCrZr,<br/>or Inconel)"]
    CJSTR["Structural Jacket<br/>(Inconel, electroformed<br/>nickel)"]

    CJ --> CJIN
    CJ --> CHAN
    CJ --> CJOUT
    CJ --> CJLIN
    CJ --> CJSTR

    style CA fill:#d9a34a,color:#000
    style INJ fill:#1a4a6e,color:#fff
    style FG fill:#1a4a6e,color:#fff
    style NOZ fill:#1a4a6e,color:#fff
    style IGN fill:#1a4a6e,color:#fff
    style GG fill:#1a4a6e,color:#fff
    style CJ fill:#1a4a6e,color:#fff
    style INJB fill:#2d5016,color:#fff
    style ELEM fill:#2d5016,color:#fff
    style OMAN fill:#2d5016,color:#fff
    style FMAN fill:#2d5016,color:#fff
    style DOME fill:#2d5016,color:#fff
    style STAB fill:#2d5016,color:#fff
    style FCOOL fill:#2d5016,color:#fff
    style ISEAL fill:#2d5016,color:#fff
    style GRAIN fill:#2d5016,color:#fff
    style PORT fill:#2d5016,color:#fff
    style BOND fill:#2d5016,color:#fff
    style CASE fill:#2d5016,color:#fff
    style AFT fill:#2d5016,color:#fff
    style GINSUL fill:#2d5016,color:#fff
    style GGCH fill:#2d5016,color:#fff
    style GGINJ fill:#2d5016,color:#fff
    style GGIGN fill:#2d5016,color:#fff
    style GGEXH fill:#2d5016,color:#fff
    style THROAT fill:#2d5016,color:#fff
    style CONV fill:#2d5016,color:#fff
    style DIV fill:#2d5016,color:#fff
    style NCOOL fill:#2d5016,color:#fff
    style NEXT fill:#2d5016,color:#fff
    style STIFF fill:#2d5016,color:#fff
    style ITYPE fill:#2d5016,color:#fff
    style SPARK fill:#2d5016,color:#fff
    style IFEED fill:#2d5016,color:#fff
    style IPORT fill:#2d5016,color:#fff
    style CJIN fill:#2d5016,color:#fff
    style CHAN fill:#2d5016,color:#fff
    style CJOUT fill:#2d5016,color:#fff
    style CJLIN fill:#2d5016,color:#fff
    style CJSTR fill:#2d5016,color:#fff
```

### Turbopumps (Fuel & Oxidizer)

```mermaid
graph LR
    TPA["Turbopumps<br/>(Fuel & Oxidizer)"]

    FPUMP["Fuel Pump"]
    PUMP["Oxidizer Pump"]
    TURB["Turbine<br/>(driven by gas<br/>generator exhaust)"]
    BRG["Bearings"]
    SEAL["Seals"]
    TPHS["Turbopump Housing<br/>& Structure"]

    TPA --> FPUMP
    TPA --> PUMP
    TPA --> TURB
    TPA --> BRG
    TPA --> SEAL
    TPA --> TPHS

    %% Fuel Pump
    FIND["Inducer<br/>(suppresses cavitation)"]
    FIMP["Impeller<br/>(centrifugal,<br/>single or multi-stage)"]
    FDIF["Diffuser<br/>(vaned / vaneless)"]
    FVOL["Volute / Scroll"]

    FPUMP --> FIND
    FPUMP --> FIMP
    FPUMP --> FDIF
    FPUMP --> FVOL

    %% Oxidizer Pump
    OIND["Inducer<br/>(suppresses cavitation)"]
    OIMP["Impeller<br/>(centrifugal,<br/>single or multi-stage)"]
    ODIF["Diffuser<br/>(vaned / vaneless)"]
    OVOL["Volute / Scroll"]
    OSHFT["Shaft & Coupling"]
    OBAL["Axial Balance<br/>Piston / Disc"]

    PUMP --> OIND
    PUMP --> OIMP
    PUMP --> ODIF
    PUMP --> OVOL
    PUMP --> OSHFT
    PUMP --> OBAL

    %% Turbine (driven by gas generator exhaust)
    TSTAT["Turbine Stator<br/>Nozzle Ring"]
    TROT["Turbine Rotor<br/>& Blades"]
    TINLET["Turbine Inlet<br/>(hot fuel-rich gas<br/>from gas generator)"]
    TEXH["Turbine Exhaust<br/>(overboard or<br/>nozzle dump)"]

    TURB --> TSTAT
    TURB --> TROT
    TURB --> TINLET
    TURB --> TEXH

    %% Bearings
    BBALL["Ball Bearings<br/>(angular contact)"]
    BROLL["Roller Bearings<br/>(cylindrical)"]
    BHYDR["Hydrostatic /<br/>Hydrodynamic<br/>Bearings"]
    BCART["Bearing Housing<br/>& Cartridge"]
    BCOOL["Bearing Coolant<br/>Supply & Drain"]

    BRG --> BBALL
    BRG --> BROLL
    BRG --> BHYDR
    BRG --> BCART
    BRG --> BCOOL

    %% Seals (interpropellant seal separates fuel and oxidizer)
    TGSEAL["Turbine Gas Seals<br/>(labyrinth, floating<br/>ring, carbon face)"]
    IPSEAL["Interpropellant Seal<br/>(separates fuel<br/>& oxidizer)"]
    PSEAL["Pump Seals<br/>(wear rings,<br/>face seals)"]
    SSEAL["Static Seals<br/>(O-rings, C-seals,<br/>spiral wound)"]

    SEAL --> TGSEAL
    SEAL --> IPSEAL
    SEAL --> PSEAL
    SEAL --> SSEAL

    %% Housing
    PEND["Pump End Housing"]
    MIDHSG["Mid-Housing /<br/>Center Body"]
    TEND["Turbine End<br/>Housing"]
    TPFLN["Mounting Flanges<br/>& Bosses"]

    TPHS --> PEND
    TPHS --> MIDHSG
    TPHS --> TEND
    TPHS --> TPFLN

    style TPA fill:#d9a34a,color:#000
    style FPUMP fill:#1a4a6e,color:#fff
    style PUMP fill:#1a4a6e,color:#fff
    style TURB fill:#1a4a6e,color:#fff
    style BRG fill:#1a4a6e,color:#fff
    style SEAL fill:#1a4a6e,color:#fff
    style TPHS fill:#1a4a6e,color:#fff
    style FIND fill:#2d5016,color:#fff
    style FIMP fill:#2d5016,color:#fff
    style FDIF fill:#2d5016,color:#fff
    style FVOL fill:#2d5016,color:#fff
    style OIND fill:#2d5016,color:#fff
    style OIMP fill:#2d5016,color:#fff
    style ODIF fill:#2d5016,color:#fff
    style OVOL fill:#2d5016,color:#fff
    style OSHFT fill:#2d5016,color:#fff
    style OBAL fill:#2d5016,color:#fff
    style TSTAT fill:#4a9926,color:#fff
    style TROT fill:#4a9926,color:#fff
    style TINLET fill:#4a9926,color:#fff
    style TEXH fill:#4a9926,color:#fff
    style BBALL fill:#2d5016,color:#fff
    style BROLL fill:#2d5016,color:#fff
    style BHYDR fill:#2d5016,color:#fff
    style BCART fill:#2d5016,color:#fff
    style BCOOL fill:#2d5016,color:#fff
    style TGSEAL fill:#2d5016,color:#fff
    style IPSEAL fill:#2d5016,color:#fff
    style PSEAL fill:#2d5016,color:#fff
    style SSEAL fill:#2d5016,color:#fff
    style PEND fill:#2d5016,color:#fff
    style MIDHSG fill:#2d5016,color:#fff
    style TEND fill:#2d5016,color:#fff
    style TPFLN fill:#2d5016,color:#fff
```

### Propellant Feed System (Fuel & Oxidizer)

```mermaid
graph LR
    FEED["Propellant<br/>Feed System"]

    FLINES["Oxidizer Feedlines"]
    FFLINES["Fuel Feedlines"]
    VALVES["Valves"]
    FILT["Filters &<br/>Strainers"]
    FLEX["Flex Joints<br/>& Bellows"]
    COND["Propellant<br/>Conditioning"]

    FEED --> FLINES
    FEED --> FFLINES
    FEED --> VALVES
    FEED --> FILT
    FEED --> FLEX
    FEED --> COND

    %% Oxidizer feedlines
    OFEED["Ox Feed Line<br/>(tank to pump inlet)"]
    ODISC["Ox HP Discharge<br/>(pump to injector)"]
    INSUL["Cryogenic Insulation<br/>(MLI, foam)"]
    SUPP["Feedline Supports<br/>& Brackets"]

    FLINES --> OFEED
    FLINES --> ODISC
    FLINES --> INSUL
    FLINES --> SUPP

    %% Fuel feedlines (mirrors oxidizer leg)
    FFEED["Fuel Feed Line<br/>(tank to pump inlet)"]
    FDISC["Fuel HP Discharge<br/>(pump to cooling jacket)"]
    CJFEED["Cooling Jacket<br/>Supply Line<br/>(HP fuel to jacket inlet)"]
    CJRET["Cooling Jacket<br/>Return Line<br/>(heated fuel to injector)"]
    GGFEED["Gas Generator<br/>Feed Lines<br/>(fuel & ox taps)"]

    FFLINES --> FFEED
    FFLINES --> FDISC
    FFLINES --> CJFEED
    FFLINES --> CJRET
    FFLINES --> GGFEED

    %% Valves (both propellant legs)
    MOV["Main Oxidizer Valve"]
    MFV["Main Fuel Valve"]
    PREV["Prevalves<br/>(pump inlet shutoff,<br/>both legs)"]
    TCV["Thrust Control /<br/>Throttle Valve"]
    GGV["Gas Generator<br/>Valves (fuel & ox)"]
    BLEED["Bleed / Cool-Down<br/>Valves"]
    VENT["Vent & Relief<br/>Valves"]
    CHK["Check Valves<br/>(anti-backflow)"]
    SOL["Solenoid Pilot<br/>Valves"]
    FDV["Fill & Drain Valves<br/>(GSE interface)"]
    BURST["Burst Discs"]

    VALVES --> MOV
    VALVES --> MFV
    VALVES --> PREV
    VALVES --> TCV
    VALVES --> GGV
    VALVES --> BLEED
    VALVES --> VENT
    VALVES --> CHK
    VALVES --> SOL
    VALVES --> FDV
    VALVES --> BURST

    %% Filters (both legs)
    OINF["Ox Inlet Filter"]
    OHPF["Ox HP Filter<br/>(protects injector)"]
    FINF["Fuel Inlet Filter"]
    FHPF["Fuel HP Filter<br/>(protects injector)"]

    FILT --> OINF
    FILT --> OHPF
    FILT --> FINF
    FILT --> FHPF

    %% Flex Joints
    GFLEX["Gimbal Flex Joints<br/>(accommodate TVC)"]
    TFLEX["Thermal Expansion<br/>Bellows"]
    HOSE["Braided Flex Hoses<br/>(low-pressure lines)"]

    FLEX --> GFLEX
    FLEX --> TFLEX
    FLEX --> HOSE

    %% Conditioning (both propellants)
    PRECOOL["Pre-Cooling /<br/>Recirculation Circuits"]
    CHILL["Chill-Down<br/>Flow Paths"]

    COND --> PRECOOL
    COND --> CHILL

    style FEED fill:#d9a34a,color:#000
    style FLINES fill:#1a4a6e,color:#fff
    style FFLINES fill:#1a4a6e,color:#fff
    style VALVES fill:#1a4a6e,color:#fff
    style FILT fill:#1a4a6e,color:#fff
    style FLEX fill:#1a4a6e,color:#fff
    style COND fill:#1a4a6e,color:#fff
    style OFEED fill:#2d5016,color:#fff
    style ODISC fill:#2d5016,color:#fff
    style INSUL fill:#2d5016,color:#fff
    style SUPP fill:#2d5016,color:#fff
    style FFEED fill:#2d5016,color:#fff
    style FDISC fill:#2d5016,color:#fff
    style CJFEED fill:#2d5016,color:#fff
    style CJRET fill:#2d5016,color:#fff
    style GGFEED fill:#2d5016,color:#fff
    style MOV fill:#2d5016,color:#fff
    style MFV fill:#2d5016,color:#fff
    style PREV fill:#2d5016,color:#fff
    style TCV fill:#2d5016,color:#fff
    style GGV fill:#2d5016,color:#fff
    style BLEED fill:#2d5016,color:#fff
    style VENT fill:#2d5016,color:#fff
    style CHK fill:#2d5016,color:#fff
    style SOL fill:#2d5016,color:#fff
    style FDV fill:#2d5016,color:#fff
    style BURST fill:#2d5016,color:#fff
    style OINF fill:#2d5016,color:#fff
    style OHPF fill:#2d5016,color:#fff
    style FINF fill:#2d5016,color:#fff
    style FHPF fill:#2d5016,color:#fff
    style GFLEX fill:#2d5016,color:#fff
    style TFLEX fill:#2d5016,color:#fff
    style HOSE fill:#2d5016,color:#fff
    style PRECOOL fill:#2d5016,color:#fff
    style CHILL fill:#2d5016,color:#fff
```

### Tank Pressurization (Fuel & Oxidizer)

```mermaid
graph LR
    PRESS["Tank Pressurization<br/>(Fuel & Oxidizer)"]

    PSTOR["Pressurant Storage"]
    PDIST["Pressurant<br/>Distribution"]
    AUTO["Autogenous<br/>Pressurization"]
    PNEU["Pneumatic Control<br/>Gas System"]

    PRESS --> PSTOR
    PRESS --> PDIST
    PRESS --> AUTO
    PRESS --> PNEU

    %% Storage (helium and/or autogenous for both tanks)
    COPV["COPVs<br/>(He bottles, CF/Ti)"]
    GUMB["Ground Pressurization<br/>Umbilical Interface"]

    PSTOR --> COPV
    PSTOR --> GUMB

    %% Distribution (both fuel and oxidizer tanks)
    HPLINE["High-Pressure<br/>Supply Lines"]
    ISOV["Isolation Valve<br/>(solenoid / pyro)"]
    REG["Pressure Regulators<br/>(single / two-stage)"]
    PCHK["Check Valves"]
    PREL["Relief Valves"]
    TPORT["Oxidizer Tank<br/>Pressurization Port"]
    FPORT["Fuel Tank<br/>Pressurization Port"]

    PDIST --> HPLINE
    PDIST --> ISOV
    PDIST --> REG
    PDIST --> PCHK
    PDIST --> PREL
    PDIST --> TPORT
    PDIST --> FPORT

    %% Autogenous (vaporized propellant pressurizes each tank)
    HEX["Heat Exchanger /<br/>Cooling Jacket Tap<br/>(vaporizes propellant)"]
    GRET["Oxidizer Ullage<br/>Return Line<br/>(GOx to ox tank)"]
    FGRET["Fuel Ullage<br/>Return Line<br/>(gasified fuel to fuel tank)"]
    ACTRL["Control Valves<br/>(regulate ullage flow)"]
    GORIFICE["Metering Orifices<br/>(set pressurization rate)"]

    AUTO --> HEX
    AUTO --> GRET
    AUTO --> FGRET
    AUTO --> ACTRL
    AUTO --> GORIFICE

    %% Pneumatic
    PACC["Pneumatic<br/>Accumulator / Bottle"]
    PLINE["Pneumatic<br/>Distribution Lines"]
    PSOL["Pneumatic Solenoid<br/>Valves"]
    PFILT["Pneumatic Filters"]

    PNEU --> PACC
    PNEU --> PLINE
    PNEU --> PSOL
    PNEU --> PFILT

    style PRESS fill:#d9a34a,color:#000
    style PSTOR fill:#1a4a6e,color:#fff
    style PDIST fill:#1a4a6e,color:#fff
    style AUTO fill:#1a4a6e,color:#fff
    style PNEU fill:#1a4a6e,color:#fff
    style COPV fill:#2d5016,color:#fff
    style GUMB fill:#2d5016,color:#fff
    style HPLINE fill:#2d5016,color:#fff
    style ISOV fill:#2d5016,color:#fff
    style REG fill:#2d5016,color:#fff
    style PCHK fill:#2d5016,color:#fff
    style PREL fill:#2d5016,color:#fff
    style TPORT fill:#2d5016,color:#fff
    style FPORT fill:#2d5016,color:#fff
    style HEX fill:#2d5016,color:#fff
    style GRET fill:#2d5016,color:#fff
    style FGRET fill:#2d5016,color:#fff
    style ACTRL fill:#2d5016,color:#fff
    style GORIFICE fill:#2d5016,color:#fff
    style PACC fill:#2d5016,color:#fff
    style PLINE fill:#2d5016,color:#fff
    style PSOL fill:#2d5016,color:#fff
    style PFILT fill:#2d5016,color:#fff
```

### TVC, Engine Controls, and Structure

```mermaid
graph LR
    TVC["Thrust Vector<br/>Control"]
    CTRL["Engine Controls<br/>& Avionics"]
    STRUCT["Engine Structure<br/>& Thermal Protection"]

    %% TVC
    GIMBAL["Gimbal Mount<br/>(spherical bearing<br/>or flex bearing)"]
    ACT["Actuators<br/>(hydraulic, EMA,<br/>or pneumatic)"]
    HPSU["Hydraulic Power<br/>Supply (if hydraulic)"]
    ACTBKT["Actuator Brackets<br/>& Clevises"]

    TVC --> GIMBAL
    TVC --> ACT
    TVC --> HPSU
    TVC --> ACTBKT

    %% Engine Controls
    ECU["Engine Controller<br/>(processor, I/O,<br/>power distribution)"]
    SENS["Sensors &<br/>Instrumentation"]
    WIRE["Wiring Harness<br/>& Connectors"]

    CTRL --> ECU
    CTRL --> SENS
    CTRL --> WIRE

    %% Sensors detail (bi-propellant: dual-leg flow, gas generator monitoring)
    PT["Pressure<br/>Transducers"]
    TC["Temperature<br/>Sensors"]
    FM["Flow Meters<br/>(fuel & oxidizer)"]
    ACC["Vibration<br/>Accelerometers"]
    SPD["Speed Sensors<br/>(turbopump)"]
    POS["Position Sensors<br/>(valve, actuator)"]
    FLDET["Ignition / Flame<br/>Detectors"]
    GREG["Gas Generator<br/>Monitoring (P, T,<br/>mixture ratio)"]

    SENS --> PT
    SENS --> TC
    SENS --> FM
    SENS --> ACC
    SENS --> SPD
    SENS --> POS
    SENS --> FLDET
    SENS --> GREG

    %% Structure
    TFRAME["Thrust Frame /<br/>Interface Ring"]
    STRUT["Mounting Struts<br/>& Bracing"]
    TRUNN["Gimbal Trunnions<br/>& Pivot Hardware"]
    HSHIELD["Heat Shield /<br/>Thermal Protection"]
    PURGE["Engine Bay<br/>Purge & Inerting"]

    STRUCT --> TFRAME
    STRUCT --> STRUT
    STRUCT --> TRUNN
    STRUCT --> HSHIELD
    STRUCT --> PURGE

    style TVC fill:#d9a34a,color:#000
    style CTRL fill:#d9a34a,color:#000
    style STRUCT fill:#d9a34a,color:#000
    style GIMBAL fill:#2d5016,color:#fff
    style ACT fill:#2d5016,color:#fff
    style HPSU fill:#2d5016,color:#fff
    style ACTBKT fill:#2d5016,color:#fff
    style ECU fill:#2d5016,color:#fff
    style SENS fill:#1a4a6e,color:#fff
    style WIRE fill:#2d5016,color:#fff
    style PT fill:#4a9926,color:#fff
    style TC fill:#4a9926,color:#fff
    style FM fill:#4a9926,color:#fff
    style ACC fill:#4a9926,color:#fff
    style SPD fill:#4a9926,color:#fff
    style POS fill:#4a9926,color:#fff
    style FLDET fill:#4a9926,color:#fff
    style GREG fill:#4a9926,color:#fff
    style TFRAME fill:#2d5016,color:#fff
    style STRUT fill:#2d5016,color:#fff
    style TRUNN fill:#2d5016,color:#fff
    style HSHIELD fill:#2d5016,color:#fff
    style PURGE fill:#2d5016,color:#fff
```

### Reaction Control System

```mermaid
graph LR
    RCS["Reaction Control<br/>System"]

    RTHR["RCS Thrusters"]
    RSTOR["RCS Propellant<br/>Storage"]
    RFEED["RCS Feed System"]
    RPRESS["RCS Pressurization"]

    RCS --> RTHR
    RCS --> RSTOR
    RCS --> RFEED
    RCS --> RPRESS

    %% Thrusters (type depends on selection: cold gas, monoprop, biprop)
    RCHAM["Thruster Chamber<br/>(radiation-cooled<br/>refractory metal)"]
    RINJ["Thruster Injector<br/>(pintle, doublet,<br/>or catalyst bed)"]
    RNOZ["Thruster Nozzle<br/>(conical or bell,<br/>radiation-cooled)"]
    RMNT["Thruster Mounting<br/>Brackets & Alignment"]
    RHEAT["Catalyst Bed Preheater<br/>(monoprop only)"]

    RTHR --> RCHAM
    RTHR --> RINJ
    RTHR --> RNOZ
    RTHR --> RMNT
    RTHR --> RHEAT

    %% Storage
    RTANK["Propellant Tanks<br/>(Ti or COPV,<br/>with bladder / PMD)"]
    RFILL["Fill & Drain<br/>Valves"]

    RSTOR --> RTANK
    RSTOR --> RFILL

    %% Feed System
    RLINE["Propellant Lines<br/>(tank to thrusters)"]
    RISO["Isolation Valves"]
    RTVAL["Thruster Valves<br/>(solenoid, fast response)"]
    RFILT["Filters"]
    RORIF["Orifices /<br/>Flow Restrictors"]

    RFEED --> RLINE
    RFEED --> RISO
    RFEED --> RTVAL
    RFEED --> RFILT
    RFEED --> RORIF

    %% Pressurization (blowdown or regulated)
    RCOPV["Pressurant Bottle<br/>(if regulated)"]
    RREG["Regulator<br/>(if regulated)"]
    RBLOW["Blowdown Ullage<br/>(if blowdown)"]

    RPRESS --> RCOPV
    RPRESS --> RREG
    RPRESS --> RBLOW

    style RCS fill:#d9a34a,color:#000
    style RTHR fill:#1a4a6e,color:#fff
    style RSTOR fill:#1a4a6e,color:#fff
    style RFEED fill:#1a4a6e,color:#fff
    style RPRESS fill:#1a4a6e,color:#fff
    style RCHAM fill:#2d5016,color:#fff
    style RINJ fill:#2d5016,color:#fff
    style RNOZ fill:#2d5016,color:#fff
    style RMNT fill:#2d5016,color:#fff
    style RHEAT fill:#2d5016,color:#fff
    style RTANK fill:#2d5016,color:#fff
    style RFILL fill:#2d5016,color:#fff
    style RLINE fill:#2d5016,color:#fff
    style RISO fill:#2d5016,color:#fff
    style RTVAL fill:#2d5016,color:#fff
    style RFILT fill:#2d5016,color:#fff
    style RORIF fill:#2d5016,color:#fff
    style RCOPV fill:#2d5016,color:#fff
    style RREG fill:#2d5016,color:#fff
    style RBLOW fill:#2d5016,color:#fff
```

### Top-Level Propulsion System Summary

```mermaid
graph LR
    PROP["Propulsion System<br/>(pump-fed liquid<br/>bi-propellant, gas-generator cycle)"]

    CA["Combustion<br/>Assembly"]
    TPA["Turbopumps<br/>(Fuel & Oxidizer)"]
    FEED["Propellant<br/>Feed System"]
    PRESS["Tank Pressurization<br/>(Fuel & Oxidizer)"]
    TVC["Thrust Vector<br/>Control"]
    RCS["Reaction Control<br/>System"]
    CTRL["Engine Controls<br/>& Avionics"]
    STRUCT["Engine Structure<br/>& Thermal Protection"]

    PROP --> CA
    PROP --> TPA
    PROP --> FEED
    PROP --> PRESS
    PROP --> TVC
    PROP --> RCS
    PROP --> CTRL
    PROP --> STRUCT

    %% Combustion Assembly breakdown
    INJ["Bi-Propellant Injector"]
    FG["Combustion Chamber<br/>(regen-cooled)"]
    NOZ["Nozzle"]
    IGN["Igniter"]
    GG["Gas Generator<br/>(drives turbine)"]
    CJ["Regenerative<br/>Cooling Jacket"]

    CA --> INJ
    CA --> FG
    CA --> NOZ
    CA --> IGN
    CA --> GG
    CA --> CJ

    %% Turbopump breakdown (fuel pump + oxidizer pump + turbine)
    PUMP["Fuel & Oxidizer Pumps<br/>(inducer, impeller,<br/>volute, shaft)"]
    TURB["Turbine<br/>(driven by gas<br/>generator exhaust)"]
    BRG["Bearings<br/>(ball, hydrostatic,<br/>hydrodynamic)"]
    SEAL["Seals<br/>(turbine gas, interpropellant,<br/>pump wear ring, face)"]

    TPA --> PUMP
    TPA --> TURB
    TPA --> BRG
    TPA --> SEAL

    %% Feed breakdown (both fuel and oxidizer legs)
    FLINE["Fuel & Oxidizer Feedlines<br/>(LP & HP, coolant<br/>circuit lines)"]
    VALV["Valves<br/>(main fuel/ox, isolation,<br/>check, relief, throttle, GG)"]
    FILT["Filters &<br/>Strainers"]
    FLEX["Flex Joints<br/>& Bellows"]

    FEED --> FLINE
    FEED --> VALV
    FEED --> FILT
    FEED --> FLEX

    %% Pressurization breakdown (both fuel and oxidizer tanks)
    COPV["Pressurant Bottles<br/>(COPVs)"]
    REG["Regulators"]
    AUTOP["Autogenous<br/>Pressurization"]
    PNEU["Pneumatic<br/>Control Gas"]

    PRESS --> COPV
    PRESS --> REG
    PRESS --> AUTOP
    PRESS --> PNEU

    %% TVC breakdown
    GIMB["Gimbal / Flex<br/>Bearing"]
    ACTU["Actuators<br/>(EMA / hydraulic)"]

    TVC --> GIMB
    TVC --> ACTU

    %% RCS breakdown (vehicle-scope, self-contained subsystem)
    RTHR["Thrusters<br/>(cold gas, monoprop,<br/>or biprop)"]
    RSTOR["Propellant Storage<br/>(tanks, bladders)"]
    RFEED["RCS Feed System<br/>(lines, valves, filters)"]

    RCS --> RTHR
    RCS --> RSTOR
    RCS --> RFEED

    %% Controls breakdown
    ECU["Engine Controller"]
    SENS["Sensors<br/>(P, T, flow, vib,<br/>speed, gas generator)"]
    HARN["Wiring Harness"]

    CTRL --> ECU
    CTRL --> SENS
    CTRL --> HARN

    %% Structure breakdown
    TFRM["Thrust Frame"]
    SHLD["Heat Shield /<br/>Thermal Protection"]
    PRGE["Engine Bay<br/>Purge System"]

    STRUCT --> TFRM
    STRUCT --> SHLD
    STRUCT --> PRGE

    style PROP fill:#ffb300,color:#000
    style CA fill:#d9a34a,color:#000
    style TPA fill:#d9a34a,color:#000
    style FEED fill:#d9a34a,color:#000
    style PRESS fill:#d9a34a,color:#000
    style TVC fill:#d9a34a,color:#000
    style RCS fill:#d9a34a,color:#000
    style CTRL fill:#d9a34a,color:#000
    style STRUCT fill:#d9a34a,color:#000
    style INJ fill:#1a4a6e,color:#fff
    style FG fill:#1a4a6e,color:#fff
    style NOZ fill:#1a4a6e,color:#fff
    style IGN fill:#1a4a6e,color:#fff
    style GG fill:#1a4a6e,color:#fff
    style CJ fill:#1a4a6e,color:#fff
    style PUMP fill:#1a4a6e,color:#fff
    style TURB fill:#1a4a6e,color:#fff
    style BRG fill:#1a4a6e,color:#fff
    style SEAL fill:#1a4a6e,color:#fff
    style FLINE fill:#1a4a6e,color:#fff
    style VALV fill:#1a4a6e,color:#fff
    style FILT fill:#1a4a6e,color:#fff
    style FLEX fill:#1a4a6e,color:#fff
    style COPV fill:#1a4a6e,color:#fff
    style REG fill:#1a4a6e,color:#fff
    style AUTOP fill:#1a4a6e,color:#fff
    style PNEU fill:#1a4a6e,color:#fff
    style GIMB fill:#1a4a6e,color:#fff
    style ACTU fill:#1a4a6e,color:#fff
    style RTHR fill:#1a4a6e,color:#fff
    style RSTOR fill:#1a4a6e,color:#fff
    style RFEED fill:#1a4a6e,color:#fff
    style ECU fill:#1a4a6e,color:#fff
    style SENS fill:#1a4a6e,color:#fff
    style HARN fill:#1a4a6e,color:#fff
    style TFRM fill:#1a4a6e,color:#fff
    style SHLD fill:#1a4a6e,color:#fff
    style PRGE fill:#1a4a6e,color:#fff
```

The detailed charts above break each major assembly down to individual components. The summary chart shows the full propulsion system at two levels of depth for quick reference. Defining features of this gas-generator-cycle bi-propellant architecture: there are two liquid propellant legs (fuel and oxidizer), each with its own turbopump, feedline, tank, and tank-pressurization system; a gas generator burns a small fuel-rich propellant flow to drive the turbine(s), with turbine exhaust dumped overboard or into the nozzle at low pressure; and the main combustion chamber is a regeneratively cooled liquid thrust chamber. The regenerative cooling jacket appears in the combustion assembly because it wraps the nozzle and chamber, but it is thermal management only; the turbine power comes from the gas generator, not the cooling circuit, which decouples turbomachinery from thermal management relative to an expander cycle. The reaction control system (RCS) is included as a vehicle-scope propulsion subsystem that reports to the combustion/thermal lead; it is a self-contained miniature propulsion system with its own thrusters, propellant storage, feed system, and pressurization.

---

Written February 2026
