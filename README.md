
# codeAssistantTools

A shared repository of Claude Code skills and onboarding resources for engineers.
Skills are reusable, pre-loaded knowledge bases that give Claude deep domain context on demand —
turning every engineer's session into one that already knows how the team thinks.

---

## What This Repository Contains

| Path | Contents |
| --- | --- |
| `skills/` | Domain knowledge skills, each invoked with a slash command |
| `claudeBestPractices.md` | Full onboarding guide for engineers new to Claude Code |
| `CLAUDE.md` | Project-level Claude configuration (auto-loaded when this folder is open) |

---

## The Case for a Shared Skill Library

### The problem skills solve

Every engineer who picks up Claude starts from zero. They re-explain their codebase, their
conventions, their domain vocabulary, and their project context at the start of every session.
This works — but it is wasteful, and it doesn't scale.

A skill inverts that dynamic. Instead of the engineer teaching Claude, the skill teaches Claude
before the engineer says a word. The engineer starts the session already understood.

### Why shared skills matter at the team level

When domain expertise lives only in individual heads — or individual `~/.claude/skills/`
directories — it's not really shared. A structures engineer who has built up a rich materials
reference benefits only themselves. A propulsion engineer's injector design intuitions disappear
when they leave a session.

Shared skills change this. When the team maintains a common skill library:

- **New engineers start with context.** A new hire who installs the team's skill set gets years
  of accumulated knowledge on day one, not after months of osmosis.
- **Senior engineers stop repeating themselves.** The first time an SME explains a domain concept
  to Claude carefully, it can go into a skill. Every subsequent session already knows it.
- **Institutional memory persists.** Skills outlast individual tenures. The knowledge a departing
  engineer has encoded into a skill stays with the team.
- **Everyone's Claude is more useful.** A skill contributed by the structures team benefits the
  propulsion engineer who needs to interpret stress reports. Cross-discipline fluency scales.

### What makes a skill worth creating

A skill earns its keep when the material:

- Covers a topic that comes up repeatedly across sessions
- Would take meaningful effort to re-explain from scratch each time
- Represents curated, vetted knowledge — not rough working notes
- Is stable enough to serve as a reference rather than something actively in flux

A one-off calculation does not need a skill. A structured domain reference that you'd want
pre-loaded for an entire class of tasks does.

---

## Current Skill Inventory

| Skill | Invoke | Domain |
| --- | --- | --- |
| `propulsion` | `/propulsion` | Rocket engine design, combustion, feed systems, injectors, nozzles, turbopumps |
| `thermo-fluids` | `/thermo-fluids` | Fluid dynamics, heat transfer, thermodynamics, CFD, SPH simulation |
| `code-style` | `/code-style` | Personal coding standards: naming, formatting, language-specific rules |
| `model-validation` | `/model-validation` | Validating physics and engineering models against verified sources; acceptance criteria, sanity checks, disclosure when validation is impossible |
| `writing-style` | `/writing-style` | Prose voice for documents, reports, and comments; banned AI constructions; self-contained deliverables |
| `additive-manufacturing` | `/additive-manufacturing` | AM process selection, GRCop-42, LPBF/EB-PBF/DED, service bureaus, material qualification |
| `conceptual-vehicle-design` | `/conceptual-vehicle-design` | Vehicle sizing, staging trades, nozzle AR selection, PMF, CEA integration |
| `engineering-management` | `/engineering-management` | Org design, RE roles, career ladders, compensation benchmarking, leadership |
| `ml-classification` | `/ml-classification` | Supervised learning, scikit-learn pipelines, feature engineering, model evaluation |
| `frontend` | `/frontend` | React, Streamlit, auth, async, engineering tool UIs |
| `frontend-design` | `/frontend-design` | UI aesthetics, production-grade web components |
| `doc-coauthoring` | `/doc-coauthoring` | Structured workflow for co-authoring technical documents and proposals |
| `ai-landscape` | `/ai-landscape` | AI model comparison, tool selection, API pricing, compliance, export control |

---

## Use Cases

### Existing skills in practice

#### Debugging a hybrid engine feed system model

```text
/propulsion
/thermo-fluids
I'm seeing a pressure drop discontinuity in the oxidizer line at the injector inlet.
Here's the relevant section of the feed system model: @feedSystem.py
```

Both skills load simultaneously. Claude understands the feed system architecture, the relevant
fluid dynamic relationships, and the specific context before reading the first line of code.

---

#### Reviewing an AM print strategy for a GRCop-42 regenerative channel

```text
/additive-manufacturing
The channel cross-section is 1.2mm x 0.8mm. We're quoting LPBF with EOS M290.
What are the build orientation trade-offs for surface finish vs. support removal?
```

Without the skill, Claude would give generic AM advice. With it, Claude knows the GRCop-42
ecosystem, the specific surface finish constraints in small cooling channels, and which service
bureaus have qualified this material.

---

#### Drafting a Director of Propulsion job description

```text
/engineering-management
Draft a JD for a Director of Propulsion at a Series B launch vehicle startup.
Benchmark salary band against industry. Assume a team of ~8 engineers across combustion,
feed systems, and structures.
```

The skill carries the org structure, industry compensation data, and the RE role ladder,
so the output is calibrated to the actual market rather than generic job board language.

---

#### Standing up a new regen cooling model

```text
/thermo-fluids
/model-validation
Write a 1D regenerative cooling model for a rectangular channel: Dittus-Boelter on the
coolant side, 1D conduction through the wall, Bartz on the gas side.
```

The result comes back with a validation section rather than just a wall temperature. The
correlation implementations are checked against their published worked examples, the solver is
checked against a closed-form conduction case, and any part of the model with no available
reference is called out as unvalidated with the specific test that would close the gap. Without
the skill, the model runs and prints a number that nobody has any reason to trust.

---

#### Classifying test anomalies from sensor data

```text
/ml-classification
We have 200 labeled hot fire events — 40 are anomalies. Features are chamber pressure
time series statistics. I want to build a classifier and understand which features matter.
```

The skill knows the constraints of small, imbalanced datasets, the right evaluation metrics,
and the scikit-learn pipeline patterns the team uses. It won't recommend architectures that
require 100k training samples for a 200-sample dataset.

---

### Potential new skills — high value targets

These represent disciplines where the same pattern would pay off:

| Skill Concept | What It Would Contain | Who Benefits |
| --- | --- | --- |
| `structures` | Material allowables, failure criteria (von Mises, Tsai-Wu), FEA mesh guidelines, margin of safety conventions for aerospace hardware | Propulsion engineers interpreting structural reports; structures team reviewing each other's work |
| `gnc` | Trajectory optimization concepts, attitude control fundamentals, TVC sizing relationships, relevant open-source tools (OpenRocket, 6DOF sims) | Propulsion engineers sizing TVC loads; anyone working on trajectory-driven performance budgets |
| `test-operations` | Hot fire test procedure templates, DAQ channel naming conventions, instrumentation selection criteria, data reduction practices | New engineers running or supporting tests; post-test anomaly investigations |
| `systems-engineering` | Interface control document (ICD) conventions, requirements traceability, MBSE vocabulary, mass budget tracking | Anyone writing ICDs, defining interfaces, or conducting system-level reviews |
| `thermal-analysis` | Thermal environments, coating emissivity/absorptivity, nozzle thermal model assumptions, steady-state vs. transient considerations | Propulsion and structures engineers sizing thermal protection or estimating heat loads |
| `manufacturing` | Machining tolerances by feature type, GD&T conventions, surface finish specifications, DFM rules for common propulsion hardware | Engineers writing drawings or evaluating fabrication quotes |

---

## Installation

Skills live in each engineer's local `~/.claude/skills/` directory. Claude Code reads them
from there when invoked.

### Install all skills from this repo

```bash
# Clone or pull the repo, then copy skills to your local Claude skills directory
cp -r skills/* ~/.claude/skills/

# On Windows (Git Bash):
cp -r skills/* /c/Users/$USER/.claude/skills/
```

### Register skills in your CLAUDE.md

Add the following block to your `~/.claude/CLAUDE.md` so Claude knows which skills are
available and when to apply them:

```markdown
## Active Skills

| Skill | Invoke | Auto-triggers on |
| --- | --- | --- |
| `propulsion` | `/propulsion` | Engine design, combustion, feed systems, nozzles |
| `thermo-fluids` | `/thermo-fluids` | Fluid dynamics, heat transfer, thermodynamics, CFD |
| `code-style` | `/code-style` | Code review, new code, style questions |
| `model-validation` | `/model-validation` | Writing or reporting any physics/engineering model result |
| `writing-style` | `/writing-style` | Any prose you will sign or ship: reports, docs, READMEs, comments |
| `additive-manufacturing` | `/additive-manufacturing` | AM process selection, GRCop-42, LPBF/DED |
| `conceptual-vehicle-design` | `/conceptual-vehicle-design` | Vehicle sizing, staging trades, nozzle AR |
| `engineering-management` | `/engineering-management` | Org design, roles, compensation, leadership |
| `ml-classification` | `/ml-classification` | Supervised learning, scikit-learn, class imbalance |
| `frontend` | `/frontend` | React, Streamlit, engineering UIs |
```

Adjust the list to the disciplines you work in.

---

## Contributing a New Skill

### Structure

Each skill lives in its own subdirectory under `skills/`:

```text
skills/
  my-domain/
    SKILL.md          # Required — the skill content
    sources/          # Optional — reference documents the skill summarizes
      reference1.md
      reference2.md
```

The `SKILL.md` file requires a frontmatter block:

```markdown
---
name: my-domain
description: One sentence describing what this skill covers and when it should load.
---

# My Domain Knowledge Base

[Skill content here]
```

The description field is what Claude uses to decide whether to auto-trigger the skill, so make
it specific: describe the topics covered and the types of tasks it supports.

### What to include in a skill

- Domain vocabulary and conventions the team uses (not just textbook definitions)
- Decision frameworks and rules of thumb that experienced engineers apply
- Lookup tables, reference values, or threshold criteria used regularly
- Links to or summaries of key reference documents
- What Claude should and should not do in this domain (scope guards)

### What not to include

- ITAR-controlled or CUI-designated information
- Specific controlled performance parameters, formulations, or hardware dimensions
- In-progress work, task-specific notes, or anything that will change week to week
- Content that belongs in a project CLAUDE.md rather than a reusable skill

### Review and merge

Open a pull request. Skills that introduce new domains should include a brief description
of what questions the skill answers and at least one example invocation demonstrating the value.
Skills that update existing domains can be merged with a short description of what changed.

---

## Reference

For a full guide to Claude Code — model selection, context management, CLAUDE.md setup,
and the objectives file pattern — see [claudeBestPractices.md](claudeBestPractices.md).
