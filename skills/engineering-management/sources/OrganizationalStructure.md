# Aerospace Organizational Structure

## Where Propulsion Fits in a Launch Vehicle Company

---

## Purpose of This Guide

Understanding how a traditional launch vehicle company is organized — and where propulsion sits within that structure — is essential context for leading a propulsion team effectively. The org chart determines who a propulsion lead interfaces with, who controls resources, who makes trade decisions, and where communication breakdowns are most likely to happen.

This document maps the typical aerospace organizational structure with a focus on propulsion engineering, drawing on publicly available information from SpaceX, ULA, Blue Origin, Rocket Lab, Northrop Grumman, Aerojet Rocketdyne, NASA, and legacy defense contractors.

---

## The Traditional Launch Vehicle Organization

Most launch vehicle companies follow a similar high-level structure. The engineering organization is one of several major divisions, and within engineering, propulsion is one of several discipline teams; but it is among the most interface-heavy and technically complex.

### Company Hierarchy

```mermaid
graph TD
    CEO["CEO / President"]
    CEO --> VPE["VP Engineering"]
    CEO --> VPP["VP Programs"]
    CEO --> VPO["VP Operations"]
    CEO --> VPB["VP Business"]

    VPE --> PROP["Propulsion"]
    VPE --> STRUCT["Structures"]
    VPE --> THERM["Thermal"]
    VPE --> AVI["Avionics & Software"]
    VPE --> GNC["GN&C"]
    VPE --> SE["Systems Engineering"]

    VPP --> PROGA["Vehicle A Program"]
    VPP --> PROGB["Vehicle B Program"]

    VPO --> TEST["Test Operations"]
    VPO --> LAUNCH["Launch Operations"]
    VPO --> MFG["Manufacturing"]

    VPB --> FIN["Finance"]
    VPB --> SC["Supply Chain"]
    VPB --> QA["Quality & Reliability"]

    style PROP fill:#2d5016,color:#fff,stroke:#4a9926,stroke-width:3px
    style CEO fill:#d9a34a,color:#000
    style VPE fill:#1a4a6e,color:#fff
    style VPP fill:#7cb342,color:#000
    style VPO fill:#d94a7a,color:#fff
    style VPB fill:#555555,color:#fff
    style STRUCT fill:#4a1a6e,color:#fff
    style THERM fill:#6e1a3a,color:#fff
    style AVI fill:#1a6e5a,color:#fff
    style GNC fill:#6e3a1a,color:#fff
    style SE fill:#4a90d9,color:#fff
    style PROGA fill:#7cb342,color:#000
    style PROGB fill:#7cb342,color:#000
    style TEST fill:#d94a7a,color:#fff
    style LAUNCH fill:#d94a7a,color:#fff
    style MFG fill:#9a4ad9,color:#fff
    style FIN fill:#555555,color:#fff
    style SC fill:#555555,color:#fff
    style QA fill:#d9614a,color:#fff
```

**Key observations:**

- **VP Engineering** owns the functional disciplines (propulsion, structures, thermal, avionics, GN&C, systems engineering). These are the "columns" of the matrix.
- **VP Programs** owns the vehicle programs (Vehicle A, Vehicle B). These are the "rows" of the matrix. Each program draws engineers from every discipline.
- **VP Operations** owns the execution infrastructure: test facilities, launch pads, and manufacturing. Propulsion interfaces heavily with all three.
- **Systems Engineering** sits at the intersection of everything. They translate mission requirements into subsystem specs, manage interfaces, and referee trade decisions.

---

## The Matrix: Programs vs. Disciplines

Aerospace companies almost universally use a **matrix organization**; and understanding the matrix is critical for navigating it as a propulsion director.

### How the Matrix Works

```mermaid
graph LR
    subgraph "Functional Disciplines (VP Engineering)"
        PROP["Propulsion"]
        STRUCT["Structures"]
        THERM["Thermal"]
        AVI["Avionics"]
        GNC["GN&C"]
    end

    subgraph "Programs (VP Programs)"
        PA["Vehicle A PM"]
        PB["Vehicle B PM"]
    end

    PA -.-> PROP
    PA -.-> STRUCT
    PA -.-> THERM
    PA -.-> AVI
    PA -.-> GNC
    PB -.-> PROP
    PB -.-> STRUCT
    PB -.-> THERM
    PB -.-> AVI
    PB -.-> GNC

    style PROP fill:#2d5016,color:#fff,stroke:#4a9926,stroke-width:3px
    style STRUCT fill:#4a1a6e,color:#fff
    style THERM fill:#6e1a3a,color:#fff
    style AVI fill:#1a6e5a,color:#fff
    style GNC fill:#6e3a1a,color:#fff
    style PA fill:#7cb342,color:#000
    style PB fill:#7cb342,color:#000
```

### Dual Reporting

In a matrix, a propulsion engineer has two bosses:

| Reporting Line | Reports To | Accountable For |
| --- | --- | --- |
| **Primary (solid line)** | Functional discipline manager (e.g., Propulsion Director) | Technical quality, career development, engineering standards, skill growth |
| **Secondary (dotted line)** | Program manager (e.g., Vehicle A PM) | Day-to-day task assignments, schedule delivery, program-level trade decisions |

### Why Aerospace Uses the Matrix

The matrix evolved in aerospace because:

- **Programs need diverse expertise**: a vehicle program needs propulsion, structures, thermal, avionics, and GN&C engineers, but each program can't sustain a full-time specialist in every sub-discipline
- **Disciplines need critical mass**: turbopump design is a deep specialization. Concentrating turbopump engineers in a functional group (rather than scattering them across programs) maintains expertise depth and enables knowledge transfer
- **Resource efficiency**: senior specialists can split time across multiple programs rather than being underutilized on one
- **Career development**: engineers develop within their discipline under a manager who understands their technical growth path, not under a program manager focused on schedule

### The Matrix Tension

The matrix creates inherent tension between:

- **Program urgency** ("We need the analysis done by Friday for the review") and **technical rigor** ("The analysis needs another week to get the boundary conditions right")
- **Program priorities** ("Vehicle A needs your turbopump lead full-time") and **discipline allocation** ("Vehicle B also needs turbopump expertise")
- **Program identity** ("I work on Vehicle A") and **discipline identity** ("I'm a propulsion engineer")

**The propulsion director's job is to navigate this tension** -- advocating for technical quality while meeting program commitments, and shielding the team from the worst of the matrix friction. In a matrix, clear communication about priorities, expectations, and rationale is not just good leadership, it's survival.

---

## Inside the Propulsion Organization

A liquid propulsion team is one of the most internally complex discipline teams in a launch vehicle company. Unlike structures or thermal (which are primarily analysis disciplines), propulsion designs, builds, and tests hardware with multiple interacting subsystems.

### Liquid Propulsion Sub-Teams

```mermaid
mindmap
  root((Propulsion Engineering))
    Combustion Devices
      Injector design
      Chamber design
      Nozzle design
      Combustion stability
    Turbomachinery
      Pump design
      Turbine design
      Bearings and seals
      Rotordynamics
    Feed Systems
      Pressurization
      Propellant management
      Valve design
      Mixture ratio control
    Thermal Management
      Regenerative cooling
      Film cooling
      Thermal transient analysis
      Material selection
    Analysis & Modeling
      Engine cycle analysis
      System performance
      CFD and simulation
      Trade studies
    Test Operations
      Component testing
      Engine hot fire
      Data acquisition
      Post-test analysis
    Manufacturing Eng.
      Additive manufacturing
      Process development
      Assembly procedures
      Supplier quality
```

### Typical Team Sizes

For a major liquid engine development program (e.g., RS-25, Raptor, BE-4 class):

| Sub-Team | Typical Size | Notes |
| --- | --- | --- |
| Combustion Devices | 8-15 engineers | Injector, chamber, and nozzle design/analysis |
| Turbomachinery | 5-15 engineers | Pump-side and turbine-side specialists |
| Feed Systems | 5-10 engineers | Pressurization, valves, propellant conditioning |
| Thermal Management | 3-8 engineers | Often overlaps with combustion devices |
| Analysis & Modeling | 5-10 engineers | System-level performance and trades |
| Test Operations | 8-15 engineers + technicians | Test planning, execution, data reduction |
| Manufacturing Eng. | 3-8 engineers | Process development, supplier management |
| **Total** | **~50-100 engineers** | Plus technicians, drafters, admin support |

For smaller engine programs (Rutherford-class) or early-stage development, these numbers shrink proportionally and sub-teams merge. A small team might have 10-20 engineers covering all functions with significant role overlap.

### The Reporting Chain

A typical propulsion hierarchy from individual contributor to VP:

```text
VP Engineering
└── Director of Propulsion
    ├── Combustion Devices Lead
    │   ├── Senior Engineers (5-10 yr)
    │   └── Engineers / Junior Engineers
    ├── Turbomachinery Lead
    │   ├── Senior Engineers
    │   └── Engineers
    ├── Feed Systems Lead
    ├── Thermal Lead
    ├── Analysis Lead
    ├── Test Operations Lead
    └── Manufacturing Eng. Lead
```

Directors typically oversee 5-7 sub-team leads, each of whom manages 5-8 engineers. This is the level where technical credibility and organizational influence intersect -- close enough to the work to engage substantively, positioned to make decisions that shape the entire propulsion program.

---

## Propulsion's Cross-Functional Interfaces

Propulsion is one of the most interface-heavy disciplines on a launch vehicle. The engine doesn't exist in isolation -- it connects to every major vehicle subsystem.

### Interface Network

```mermaid
graph LR
    PROP((Propulsion))

    PROP <--> STRUCT["Structures"]
    PROP <--> THERM["Thermal"]
    PROP <--> SE["Systems Eng."]
    PROP <--> GNC["GN&C"]
    PROP <--> AVI["Avionics"]
    PROP <--> TEST["Test Ops"]
    PROP <--> MFG["Manufacturing"]
    PROP <--> QA["Quality"]

    STRUCT <--> THERM
    STRUCT <--> MFG
    AVI <--> GNC
    MFG <--> QA

    style PROP fill:#2d5016,color:#fff,stroke:#4a9926,stroke-width:3px
    style STRUCT fill:#4a1a6e,color:#fff
    style THERM fill:#6e1a3a,color:#fff
    style SE fill:#4a90d9,color:#fff
    style GNC fill:#6e3a1a,color:#fff
    style AVI fill:#1a6e5a,color:#fff
    style TEST fill:#d94a7a,color:#fff
    style MFG fill:#9a4ad9,color:#fff
    style QA fill:#d9614a,color:#fff
```

### Interface Details

| Interface Team | What Propulsion Shares | Critical Deliverables | Failure Mode |
| --- | --- | --- | --- |
| **Test Operations** | Test requirements, instrumentation, facility constraints, post-test analysis | Test plans, test readiness reviews, data packages | Engine test failure, facility damage |
| **Structures** | Engine mount loads, nozzle pressure vessel loads from chamber pressure, vibration environments, thermal-structural interaction | Interface Control Documents (ICDs), loads analysis, bolt patterns | Structural failure at engine interface |
| **Systems Engineering** | Vehicle-level requirements, performance specs, trade study inputs | Propulsion performance models, mass/power budgets, interface specs | Requirements mismatch, missed margins |
| **Thermal** | Engine heat rejection from regen-cooled nozzle, coolant outlet conditions, vehicle thermal environment, insulation requirements | Thermal models, heat load predictions, cooling system specs | Overheating, propellant boiloff |
| **Manufacturing** | AM build parameters, design for manufacturability, assembly sequences, supplier management | Manufacturing drawings, process specs, first article inspections | Parts that can't be built or assembled |
| **Avionics** | Engine telemetry, health monitoring, sensor integration | Sensor lists, signal interfaces, flight software requirements | Engine health data lost or misinterpreted |
| **GN&C** | Throttle commands via propellant flow control, TVC requirements, engine response characteristics | Engine response models, throttle tables, gimbal specs | Loss of vehicle control |
| **Quality** | Failure mode analysis (FMEA), AM inspection requirements, non-conformances | Quality plans, inspection records, root cause analysis | Undetected defects in flight hardware |

**For the propulsion director, these interfaces are where communication and clarity get tested daily.** Every ICD, every trade study, every design review is a cross-functional conversation. Clear, documented agreements prevent the assumptions that cause integration failures.

---

## Liquids vs. Solids vs. Hybrids

The propulsion type fundamentally shapes how the team is organized. A liquid bi-propellant team looks very different from a solid motor team -- not because one is better, but because the engineering challenges are structurally different.

### Organizational Complexity Comparison

| Dimension | Liquid Bi-Propellant | Solid Motor | Hybrid |
| --- | --- | --- | --- |
| **Sub-team count** | 7-8 distinct sub-teams | 5-6 sub-teams | 6-7 sub-teams |
| **Cross-functional interfaces** | Very high (engine interfaces with every vehicle system) | Moderate (simpler vehicle integration) | High (liquid oxidizer systems + combustion) |
| **Design iteration cycles** | Very high (hot-fire, redesign, repeat) | Low-moderate (grain design set early, manufacturing focus) | High (iterative hot-fire testing) |
| **Active control complexity** | Very high (throttle, mixture ratio, TVC, health monitoring) | Very low (fixed thrust profile, no active control) | Moderate-high (throttle/shutoff via oxidizer flow) |
| **Manufacturing intensity** | Moderate (precision machining, additive mfg) | Very high (propellant processing, casting, curing) | Low-moderate (simpler solid-phase fuel processing) |
| **Test campaign complexity** | Very high (component tests, subsystem tests, engine tests, vehicle tests) | Moderate (mostly static fire of full motors) | High (component + integrated hot-fire) |

### Why Bi-Propellant Teams Are the Most Complex

A liquid bi-propellant team carries the broadest sub-team structure of any propulsion organization because:

- **Two liquid propellant legs** -- both fuel and oxidizer require their own tanks, feedlines, valves, tank pressurization, and turbopumps, doubling the feed-system and turbomachinery scope
- **Active throttle, mixture-ratio, and shutoff control** -- modulating both propellant flows gives full control authority but demands dedicated control-systems engineering
- **Regenerative cooling** -- managing thrust-chamber thermal loads with one propellant as coolant is a core liquid propulsion problem
- **Iterative hot-fire testing** -- the design-test-redesign cycle dominates liquid engine development and drives a large, persistent test organization
- **Cross-functional coordination** -- the interface set (structures, thermal, avionics, GNC, test ops) is the densest of any propulsion type

A liquid bi-propellant team needs a dedicated turbomachinery sub-team because each propellant has its own turbopump (fuel pump, oxidizer pump) driven by a turbine, and a gas generator or preburner supplies the turbine power. This rotating-machinery specialization is what most distinguishes a bi-propellant team from a solid motor team, which has no pumps at all.

### Worked Example: Mapping a Bi-Propellant Engine to Sub-Teams

The generic liquid team structure above maps directly onto a specific engine program. As an
illustrative example, consider a pump-fed liquid bi-propellant engine on a gas-generator cycle, with
fuel and oxidizer turbopumps and a regeneratively cooled thrust chamber. Its major components map to
the sub-team structure as follows:

| Engine Component | Owning Sub-Team | Key Challenge |
|---|---|---|
| Bi-propellant injector | Combustion Devices | Injection-element geometry, mixing efficiency, combustion stability |
| Regen-cooled thrust chamber | Combustion Devices | Chamber/throat thermal-structural design, cooling-channel integration |
| Fuel & oxidizer tanks & pressurization | Feed Systems | Storage, pressurant system, tank-to-pump feed lines for both legs |
| Fuel & oxidizer turbopumps | Turbomachinery | Pump sizing, rotordynamics, turbine and gas-generator integration with the engine cycle |
| Regen cooling jacket | Thermal Management | Cooling channel design, coolant heat capacity, channel pressure drop |
| Thermal analysis models | Thermal Management / Analysis & Modeling | Heat flux correlations, coolant property modeling |
| Cycle analysis & CFD | Analysis & Modeling | Gas-generator cycle energy balance, boundary layer corrections |
| AM nozzle | Manufacturing Engineering | Laser powder bed fusion, internal cooling geometry |
| Hot-fire testing | Test Operations | Instrumentation, safety protocols |

When an engine combines concepts not traditionally found together, **cross-functional communication
is even more critical than for a conventional system**. Partner teams (structures, thermal, vehicle
systems) may carry mental models that do not apply to a given architecture -- for example, when a
nozzle is additively manufactured with internal cooling geometry that cannot be inspected by
traditional methods, or when an unusual cycle changes the thermal and loads boundary conditions. The
lesson is general: novel architectures raise the communication burden at every interface.

### Structural Comparison

```mermaid
graph TD
    subgraph "Liquid Bi-Propellant Team"
        L1["Combustion Devices"]
        L2["Turbomachinery"]
        L3["Feed Systems"]
        L4["Thermal Mgmt"]
        L5["Analysis"]
        L6["Test Ops"]
        L7["Mfg Eng."]
    end

    subgraph "Solid Motor Team"
        S1["Propellant Formulation"]
        S2["Grain Design"]
        S3["Case & Insulation"]
        S4["Nozzle Design"]
        S5["Mfg & Process"]
        S6["Test Ops"]
    end

    subgraph "Hybrid Team (Operates Like Liquids)"
        H1["Combustion / Fuel Port"]
        H2["Oxidizer Feed System"]
        H3["Thermal Mgmt"]
        H4["Analysis"]
        H5["Test Ops"]
        H6["Mfg Eng."]
    end

    style L1 fill:#1a4a6e,color:#fff
    style L2 fill:#1a4a6e,color:#fff
    style L3 fill:#1a4a6e,color:#fff
    style L4 fill:#1a4a6e,color:#fff
    style L5 fill:#1a4a6e,color:#fff
    style L6 fill:#1a4a6e,color:#fff
    style L7 fill:#1a4a6e,color:#fff
    style S1 fill:#6e1a3a,color:#fff
    style S2 fill:#6e1a3a,color:#fff
    style S3 fill:#6e1a3a,color:#fff
    style S4 fill:#6e1a3a,color:#fff
    style S5 fill:#6e1a3a,color:#fff
    style S6 fill:#6e1a3a,color:#fff
    style H1 fill:#2d5016,color:#fff
    style H2 fill:#2d5016,color:#fff
    style H3 fill:#2d5016,color:#fff
    style H4 fill:#2d5016,color:#fff
    style H5 fill:#2d5016,color:#fff
    style H6 fill:#2d5016,color:#fff
```

---

## Modern vs. Traditional Structures

Not every aerospace company follows the traditional matrix. The "new space" companies have experimented with flatter structures that trade organizational formality for speed.

### Comparison

| Dimension | Traditional (ULA, Boeing, Lockheed) | Modern (SpaceX, Rocket Lab) | Mid-Scale (Blue Origin) |
| --- | --- | --- | --- |
| **Org model** | Strong matrix with functional + program reporting | Flat with "Responsible Engineers" owning full systems | Matrix with dedicated business units (Engines, Vehicles) |
| **Propulsion hierarchy** | VP → Director → Team Lead → Sr Eng → Eng | VP → Team Lead → Responsible Engineer | VP → Architect → Lead → Engineer |
| **Decision speed** | Slower (consensus-driven, review boards) | Very fast (RE authority, direct Musk access) | Moderate (business unit autonomy) |
| **Cross-functional coordination** | Formal (ICDs, interface reviews, configuration control) | Informal (co-located teams, hallway conversations) | Mixed (formal for engines, informal within teams) |
| **Team size per discipline** | Larger (15-30+ per sub-team) | Smaller (5-10 per area) | Moderate (10-20 per area) |
| **Career path clarity** | Very clear (defined levels, titles, progression) | Less defined (broad roles, rapid growth) | Moderate (structured but evolving) |
| **Knowledge transfer** | Formal (documentation, procedures, lessons learned) | Informal (tribal knowledge, osmosis) | Mixed (growing documentation culture) |

### SpaceX's "Responsible Engineer" Model

SpaceX deliberately eliminated traditional program management and systems engineering roles. Instead, they use "Responsible Engineers" (REs) who:

- Own an entire system or subsystem end-to-end
- Blend the functions of design engineer, systems engineer, and chief engineer
- Report to a single functional manager (no matrix dual-reporting)
- Make technical decisions with minimal bureaucratic overhead

**Tradeoffs:** This works well at SpaceX's pace and culture, but it concentrates risk on individual engineers, creates tribal knowledge dependencies, and can burn people out. Traditional matrix structures sacrifice speed for resilience and institutional knowledge preservation.

**For a liquid bi-propellant propulsion team at a growing company:** The right structure is probably somewhere in between -- lean enough to move fast, formal enough to capture knowledge and manage interfaces safely.

---

## Cross-Team Collaboration Through MBSE

Regardless of whether a company runs a traditional matrix or a flat SpaceX-style structure, the hardest organizational problem is the same: **how do cross-functional teams actually collaborate on a shared design?** Model-Based Systems Engineering (MBSE) is the aerospace industry's evolving answer to this question, and understanding it is essential context for anyone leading a team with heavy cross-functional interfaces -- which, as shown above, describes propulsion.

### What MBSE Is

MBSE replaces document-centric systems engineering with a **single, authoritative digital model** as the primary artifact for capturing requirements, architecture, design, and verification data. Instead of Word documents, PDF specs, and spreadsheet-based ICDs that are distributed to stakeholders and instantly begin diverging, MBSE maintains a living model that every team queries, contributes to, and trusts as the source of truth.

The International Council on Systems Engineering (INCOSE) formally defines MBSE as *"the formalized application of modeling to support system requirements, design, analysis, verification, and validation activities beginning in the conceptual design phase and continuing throughout development and later life cycle phases."*

| Aspect | Document-Based (Traditional) | Model-Based (MBSE) |
| --- | --- | --- |
| **Source of truth** | Distributed documents (requirements docs, ICDs, drawing packages) | Central model (SysML, Capella, or similar) |
| **Interface definitions** | Static ICD documents exchanged at reviews | Queryable interface elements in a shared model |
| **Requirements traceability** | Manual cross-referencing between documents | Automated traceability links (requirement → design → verification) |
| **Change propagation** | Manual: update document, distribute, hope everyone reads it | Model update propagates; impact analysis is immediate |
| **Design review artifacts** | Slide decks summarizing documents | Views generated directly from the model |
| **Failure mode** | Stale documents, conflicting versions, broken references | Model governance overhead, tool learning curve, over-modeling |

### How MBSE Changes Cross-Functional Collaboration

The [interface network](#propulsions-cross-functional-interfaces) described earlier shows that propulsion connects to 8+ teams. In a document-based world, each interface is managed through an ICD -- a static document that freezes the interface definition at a point in time. Between ICD updates, teams work against potentially outdated assumptions.

MBSE changes this dynamic:

```mermaid
graph TD
    subgraph "Document-Based Collaboration"
        P1["Propulsion"] -->|"writes ICD rev B"| D1["ICD Document"]
        D1 -->|"distributed at PDR"| S1["Structures"]
        D1 -->|"distributed at PDR"| T1["Thermal"]
        D1 -->|"distributed at PDR"| SE1["Systems Eng."]
        S1 -->|"works from cached copy"| W1["Stale Assumptions"]
        T1 -->|"works from cached copy"| W1
    end

    subgraph "Model-Based Collaboration"
        P2["Propulsion"] -->|"updates interface element"| M["Shared System Model"]
        S2["Structures"] -->|"queries live interface"| M
        T2["Thermal"] -->|"queries live interface"| M
        SE2["Systems Eng."] -->|"queries live interface"| M
        M -->|"traceability link"| V2["Verification Matrix"]
    end

    style P1 fill:#2d5016,color:#fff
    style P2 fill:#2d5016,color:#fff
    style D1 fill:#6e1a3a,color:#fff
    style W1 fill:#8b0000,color:#fff
    style M fill:#1a4a6e,color:#fff
    style V2 fill:#4a90d9,color:#fff
    style S1 fill:#4a1a6e,color:#fff
    style T1 fill:#6e1a3a,color:#fff
    style SE1 fill:#4a90d9,color:#fff
    style S2 fill:#4a1a6e,color:#fff
    style T2 fill:#6e1a3a,color:#fff
    style SE2 fill:#4a90d9,color:#fff
```

**Concrete examples for a propulsion director:**

- **Requirements management** -- When the vehicle-level performance requirement changes (e.g., increased payload to orbit), the model traces that change through the propulsion performance spec, down to individual component requirements (chamber pressure, mass flow rate, mixture ratio). Instead of manually searching documents for downstream impacts, the propulsion director can query the model: *"What does this requirement change affect in my system?"*
- **Interface management** -- When propulsion updates the engine thrust vector control envelope, structures sees the change in the shared model rather than waiting for an ICD revision cycle. The new loads go directly into the structural model for the thrust structure.
- **Design reviews** -- Review artifacts are generated from the model rather than assembled in PowerPoint. This eliminates the failure mode where slides say one thing but the actual design data says another. The model *is* the review artifact.
- **Change control** -- When a propulsion engineer changes the oxidizer inlet pressure, the model's traceability links flag every connected element: feed system design, vehicle pressurization budget, thermal analysis boundary conditions, and the corresponding verification test cases.

### The Digital Thread and V-Model

MBSE enables the **digital thread** -- an unbroken chain of traceability from mission-level requirements down through subsystem design and back up through verification. This maps onto the systems engineering V-model that governs most aerospace development:

```mermaid
graph LR
    subgraph "Left Side: Decomposition"
        MR["Mission Requirements"] --> SR["System Requirements"]
        SR --> SS["Subsystem Specs"]
        SS --> CD["Component Design"]
    end

    subgraph "Right Side: Integration & Verification"
        CT["Component Test"] --> SI["Subsystem Integration"]
        SI --> SV["System Verification"]
        SV --> MV["Mission Validation"]
    end

    CD --> CT

    MR -.->|"traceability"| MV
    SR -.->|"traceability"| SV
    SS -.->|"traceability"| SI
    CD -.->|"traceability"| CT

    style MR fill:#d9a34a,color:#000
    style SR fill:#d9a34a,color:#000
    style SS fill:#1a4a6e,color:#fff
    style CD fill:#2d5016,color:#fff
    style CT fill:#2d5016,color:#fff
    style SI fill:#1a4a6e,color:#fff
    style SV fill:#d9a34a,color:#000
    style MV fill:#d9a34a,color:#000
```

In a document-based world, the traceability links (dotted lines) are maintained in spreadsheets or compliance matrices that quickly become stale. In an MBSE world, these links are structural elements of the model -- when a requirement changes on the left side, the corresponding verification case on the right side is automatically flagged for update.

**For propulsion specifically:** The engine sits at the subsystem and component levels of the V. A propulsion director needs to trace upward (what mission requirements does my engine performance satisfy?) and downward (what component test proves my injector meets its stability requirement?). MBSE makes this traceability queryable rather than archaeological.

### Industry Adoption

MBSE is not theoretical -- it is being adopted across the aerospace industry, though unevenly:

| Organization | MBSE Initiative | Status |
| --- | --- | --- |
| **NASA** | MIAMI (MBSE Infusion and Modernization Initiative) | Active across Artemis, Gateway, and Mars programs at JPL, MSFC, and JSC |
| **DoD** | Digital Engineering Strategy (2018) | Mandates MBSE for all new acquisition programs; MIL-STD-3022 establishes digital engineering standards |
| **ESA** | Agenda 2025 Digital Transformation | MBSE as standard practice for all new ESA missions; Concurrent Design Facility uses model-based approach |
| **JPL** | Europa Clipper, Mars Sample Return | Leading MBSE adoption within NASA; uses integrated SysML models for mission design |
| **SpaceX** | Proprietary digital engineering tools | Does not use SysML but employs model-based approaches through internal tools and databases |
| **Blue Origin** | Digital thread for BE-4 and New Glenn | Adopting MBSE for engine-to-vehicle interface management |
| **Lockheed Martin** | Enterprise-wide digital transformation | Corporate MBSE mandate for all new programs; model-based ICDs replacing document-based |

### MBSE Tools and Standards

The ecosystem that supports MBSE in aerospace:

- **SysML (Systems Modeling Language)** -- The standard modeling language for MBSE, maintained by OMG. SysML v2.0 (released 2024) represents a major overhaul with improved expressiveness and API-first design for tool interoperability.
- **Cameo Systems Modeler (Dassault)** -- The most widely used SysML tool in aerospace (formerly MagicDraw). Used by NASA, Lockheed Martin, and most defense contractors.
- **IBM DOORS** -- Requirements management tool that integrates with SysML models for traceability. Long-established in aerospace for requirements tracking.
- **Capella (Eclipse)** -- Open-source MBSE tool based on the Arcadia methodology. Gaining adoption in European aerospace (ESA, Thales, Airbus).
- **Valispace** -- Browser-based systems engineering platform designed for hardware teams. Supports real-time collaboration on requirements, design parameters, and verification matrices. Used by several commercial space companies.
- **INCOSE OOSEM** -- Object-Oriented Systems Engineering Method, the standard MBSE methodology. Defines how to structure and populate the system model.
- **ISO 15288** -- Systems and software engineering standard that MBSE implementations must satisfy. Defines lifecycle processes for system engineering.

### What This Means for a Propulsion Director

MBSE does not change *what* a propulsion team does -- it changes *how* they communicate with the rest of the organization. The practical impact:

| Without MBSE | With MBSE |
| --- | --- |
| "Check the ICD -- I think Rev C has the latest interface loads" | "Query the interface model -- it is always current" |
| "Did thermal get our updated heat rejection numbers?" | "The model updated when we committed the new analysis; thermal's boundary conditions updated automatically" |
| "We need to trace this engine requirement back to the mission spec" | "The traceability link shows this requirement derives from mission requirement MR-042 and is verified by test case TC-117" |
| "The design review package took two weeks to assemble" | "The review views are generated from the model in minutes" |
| "We discovered at integration that structures was working from old thrust loads" | "The shared model flagged structures when we updated thrust loads three months ago" |

**The critical insight is that MBSE primarily benefits teams at the interfaces** -- and propulsion has more interfaces than almost any other discipline. A propulsion director who understands MBSE can:

1. **Advocate for model-based interfaces** rather than accepting document-based ICDs that will inevitably go stale
2. **Demand traceability** from mission requirements to component verification, catching disconnects before they become integration failures
3. **Reduce review overhead** by generating design review artifacts directly from the model
4. **Improve change management** by ensuring that when propulsion makes a change, every affected team is notified through the model rather than through email chains

Even if the company has not fully adopted MBSE, understanding these principles helps a director recognize where document-based processes are failing and push for model-based alternatives incrementally. Many teams start with just **interface modeling** -- putting ICDs into a shared, queryable tool -- before expanding to full MBSE.

MBSE is a structural answer to the communication challenges that the matrix organization creates. Understanding it equips a director to push for better tools and processes, not just better meetings.

---

## Why the Org Chart Matters

Understanding the org chart is not an academic exercise. It directly affects how a propulsion lead operates:

| Organizational Reality | Leadership Implication |
| --- | --- |
| The team has dual reporting (discipline + program) | Communicate priorities clearly so engineers aren't torn between conflicting demands |
| Propulsion interfaces with 8+ other teams | Build relationships across disciplines, not just within the team |
| Matrix creates ambiguous authority | Advocate for the team's technical judgments even when they conflict with program schedule pressure |
| Cross-functional failures are the most dangerous | Ensure the team communicates assumptions clearly and documents interface agreements |
| Engineers grow through exposure to different programs and problems | Create stretch assignments that leverage the matrix rather than fighting it |
| Senior leadership makes resource allocation decisions | Articulate the team's value and needs in terms the broader org understands |
| A novel engine combines concepts that don't map to traditional textbooks | Ensure the team can explain the system clearly to cross-functional partners who may lack the relevant context |

---

## Quick Reference

### Company Structure at a Glance

```text
CEO
├── VP Engineering (functional disciplines)
│   ├── Propulsion
│   ├── Structures
│   ├── Thermal
│   ├── Avionics & Software
│   ├── GN&C
│   └── Systems Engineering
├── VP Programs (vehicle programs)
│   ├── Vehicle A Program
│   └── Vehicle B Program
├── VP Operations (execution)
│   ├── Test Operations
│   ├── Launch Operations
│   └── Manufacturing
└── VP Business (support)
    ├── Finance / Supply Chain
    └── Quality & Reliability
```

### A Propulsion Team's Internal Structure

```text
VP Engineering
└── Propulsion Director
    ├── Combustion Devices Lead (injector, regen-cooled thrust chamber, nozzle)
    ├── Turbomachinery Lead (fuel & oxidizer turbopumps, turbine, gas generator)
    ├── Feed Systems Lead (fuel & oxidizer tanks, pressurization, valves)
    ├── Thermal Management Lead (regen cooling jacket, thermal analysis)
    ├── Analysis & Modeling Lead (cycle analysis, CFD, performance)
    ├── Test Operations Lead (hot fire, data acquisition)
    └── Manufacturing Eng. Lead (AM nozzle, process development)
```

*Component ownership maps to the specific engine architecture a given team is developing.*

### Top Interfaces (by interaction strength)

```text
10/10  Test Operations      (constant joint testing)
 9/10  Structures           (engine loads, mounts, vibration)
 9/10  Systems Engineering  (requirements, trades, ICDs)
 8/10  Thermal              (heat rejection, cooling)
 8/10  Manufacturing        (building what is designed)
 7/10  Avionics             (telemetry, health monitoring)
 7/10  GN&C                 (throttle, TVC)
 6/10  Quality              (FMEA, inspections, non-conformances)
```

---

## Evidence Base

This guide is grounded in research from 45+ publicly available sources including organizational information from SpaceX, ULA, Blue Origin, Rocket Lab, Northrop Grumman, and Aerojet Rocketdyne; NASA organizational structures and technical reports; PMI matrix management research; AIAA and JANNAF propulsion engineering standards; MBSE standards and adoption data from INCOSE, NASA MIAMI, DoD Digital Engineering Strategy, and ESA; and aerospace industry role definitions.

---

Written February 2026
