# Claude Best Practices

A guide for engineers onboarding to Claude as a development productivity tool.

---

## Quick Reference

### Do / Don't

| Do                                         | Don't                                        |
| ------------------------------------------ | -------------------------------------------- |
| Paste full error messages and stack traces | Say "it didn't work" without details         |
| State constraints upfront                  | Let Claude guess what you want               |
| Correct Claude with specific feedback      | Restart a session when iteration would do    |
| Start a new session for each new task      | Carry unrelated context across tasks         |
| Use `@file` to load specific files       | Ask Claude to read everything in the project |
| Verify code before running it              | Accept output as correct without review      |
| Match model tier to task complexity        | Default to Opus for everything               |
| Put stable preferences in CLAUDE.md        | Re-explain your conventions every session    |

### Model Selection at a Glance

| Model            | Use When                                                           |
| ---------------- | ------------------------------------------------------------------ |
| **Opus**   | Deep reasoning, architecture decisions, detailed technical writing |
| **Sonnet** | Everyday coding, debugging, moderate tasks — default              |
| **Haiku**  | Quick lookups, simple edits, fast iteration                        |

### When to Start a New Session

Start fresh when Claude:

- Ignores instructions you gave earlier in the conversation
- Repeats itself or contradicts a prior response
- Loses track of file contents it read earlier
- Is starting on an unrelated task

### File and Tool Quick Reference

| Tool                    | What It Does                                             |
| ----------------------- | -------------------------------------------------------- |
| `@filename` in chat   | Loads a specific file into context                       |
| `CLAUDE.md` (global)  | Persistent preferences loaded every session              |
| `CLAUDE.md` (project) | Project-specific context loaded when that folder is open |
| `~/.claude/skills/`   | Skill files invoked with `/skill-name`                 |
| `objectives.md`       | Complex task instructions Claude reads and executes      |

### Common First-Week Mistakes

- **Vague feedback.** "That's wrong" tells Claude nothing. Describe exactly what's incorrect and what you expected.
- **Running Opus on everything.** Match the model to the task. Sonnet handles most engineering work fine.
- **Never starting fresh.** Long sessions degrade. Start a new conversation when you move to a new task or notice quality slipping.
- **Skipping CLAUDE.md.** If you find yourself re-explaining your coding conventions or preferences at the start of sessions, that content belongs in CLAUDE.md.
- **Treating output as ground truth.** Claude can hallucinate APIs, misread files, or produce logically plausible but incorrect code. Always review before running.

---

## 1. What is Claude Code

Claude is an AI assistant built by Anthropic. It is not a search engine, an autocomplete tool, or a chatbot — think of it as a capable peer engineer you can have a real, iterative conversation with. It reasons through problems, writes and edits code, reads documentation, and asks clarifying questions when something is unclear.

### Access Points

A Claude Pro license gives you access through three interfaces:

- **Claude Code (VS Code extension)** — the primary interface for engineering work. Claude Code runs directly inside VS Code and has access to your codebase, terminal, and file system. It can read files, make edits, run commands, search across the project, and fetch external information from the web.
- **claude.ai (browser)** — useful for tasks outside of a coding environment: drafting documents, asking general questions, or working through ideas without a codebase attached.
- **Mobile app** — available for quick lookups or conversations on the go.

### What Claude Code Can Do

When working inside VS Code, Claude can:

- Read and edit files across your project
- Run terminal commands and interpret their output
- Search the codebase for relevant context
- Fetch external documentation and search the web to supplement what exists in the repo
- Debug errors, explain code behavior, and propose refactors
- Write reports, documentation, and technical content

### A Note on Context

Claude operates within a finite context window — a limit on how much information it can hold in a single session. Burning through context carelessly leads to degraded responses or a session that needs to be restarted. Section 5 covers how to manage this effectively.

---

## 2. Getting Started

### Prerequisites

- [Visual Studio Code](https://code.visualstudio.com/) installed
- Claude Pro account credentials (provided by IT)

### Installing Claude Code

1. Open VS Code
2. Click the **Extensions** icon in the left sidebar (or press `Ctrl+Shift+X`)
3. Search for **Claude Code** in the marketplace
4. Click **Install**

### Signing In

Once installed, a Claude icon will appear in the left sidebar. Click it to open the Claude panel, then follow the sign-in prompt to authenticate with your Anthropic account credentials.

### The Claude Panel

The Claude panel is your main interface. It contains:

- **Chat input** at the bottom — type your message here and press `Enter` to send
- **Conversation history** above — the full back-and-forth for the current session
- **New conversation button** — starts a fresh session and clears the context window (more on why this matters in Section 5)

### Opening a Project First

Claude's file access is scoped to whatever folder or workspace you have open in VS Code. Before starting a session, open your project folder (`File → Open Folder`) so Claude can read and navigate your code. If no folder is open, Claude has no visibility into your files.

### Referencing Files Directly

You can pull a specific file into the conversation using the `@` syntax. Typing `@filename` in the chat input will prompt Claude to read that file and use it as context for your request. This is useful when you want Claude to focus on a particular file without asking it to search the whole project.

### Permissions

Claude will ask for your approval before taking actions like editing files or running terminal commands. This is expected behavior — you are always in control of what gets executed. Review what Claude proposes before approving.

---

## 3. Compliance and Data Handling

### The Core Rule

Do not share ITAR-controlled or CUI-designated information with Claude. This applies to all interfaces — Claude Code, claude.ai, and the mobile app. Claude Pro is a commercial consumer product. It does not have a Data Processing Agreement, is not FedRAMP certified, and is not cleared for controlled technical data. Treat it accordingly.

If you would not post something in a public channel or send it to an uncleared external collaborator, do not put it in a Claude session.

### What ITAR and CUI Mean in Practice

**ITAR (International Traffic in Arms Regulations)** controls the export of defense articles and services listed on the US Munitions List (USML). Disclosure of ITAR-controlled technical data to any foreign national — including inside the US — without a license violates the regulations.

**CUI (Controlled Unclassified Information)** is a federal designation for sensitive government information that requires safeguarding under NIST SP 800-171. Defense contractors handling CUI must include any AI tool that touches it in their system security plan. Consumer AI subscriptions do not meet this requirement.

### What Not to Put in Claude

The following categories of information should not be shared with Claude under any circumstances:

- **Specific engine performance parameters** at or above USML thresholds — actual Isp, thrust, mixture ratio, chamber pressure, or burn time for controlled systems
- **Propellant formulations** beyond open literature — novel compositions, burn rate modifiers, performance additives (potentially ITAR Category V)
- **Combustion stability analysis tied to specific hardware** — injector geometry, acoustic mode data, damping device design for controlled propulsion systems
- **Turbopump internals and controlled component design** — combustion chamber dimensions, nozzle contours for USML-threshold engines (ITAR Category IV)
- **GNC algorithms for controlled vehicles** — specific guidance law parameters, INS calibration data, flight termination system logic
- **Defense payload or upper stage integration details** — dispenser mechanisms, separation timing, payload adapter specs for government or defense payloads
- **Any document marked CUI, ITAR, or Export Controlled**

### What Is Permissible

Standard propulsion R&D, structural simulation, and software engineering at the level of open-literature physics and publicly available methods are permissible. Writing Python tooling, debugging simulation code, drafting technical documentation using non-controlled parameters, and researching publicly available engineering references are all appropriate uses.

When in doubt, omit the specific numbers and ask Claude about the underlying method instead.

### Training Data Setting

By default on Claude Pro, conversations may be used to improve Anthropic's models. **Turn this off before using Claude for any work-related sessions.** To disable it:

1. Log in to claude.ai
2. Go to **Settings → Privacy**
3. Disable **"Improve Claude for everyone"** (or equivalent training data opt-out setting)

This setting is per-account and persists across sessions once disabled. Verify it is off before your first work session.

Note: even with training disabled, Claude Pro remains a commercial product without a DPA. The training setting controls model improvement use of your data — it does not make the product compliant for CUI or ITAR-controlled workflows.

### If You Are Unsure

Contact your export compliance officer before sharing any technical data you are uncertain about. The guidance in this section is informational and does not constitute legal advice. ITAR and EAR classifications can change — verify current USML and CCL entries with qualified counsel for any compliance determination.

---

## 4. How to Get Good Results

The quality of Claude's output is directly proportional to the quality of the input. Claude has no knowledge of your work, your codebase, or your intent unless you provide it. A well-informed, specific request will consistently outperform a vague one.

### Be Specific

Describe the problem in full: what the code is supposed to do, what it's actually doing, and what you've already tried. The more context you give, the less Claude has to guess.

**Instead of:**

> "it didn't work"

**Do this:**

> "The function returns `None` instead of the expected list. Here's the full traceback:"

```text
Traceback (most recent call last):
  File "main.py", line 42, in <module>
    result = process_data(df)
TypeError: 'NoneType' object is not iterable
```

Paste error messages verbatim. A copied stack trace gives Claude the exact information it needs to diagnose the problem. A paraphrase does not.

### Define Constraints

Tell Claude what you don't want as well as what you do. If you need the solution to use a specific library, stay within a certain file, avoid modifying an interface, or follow a particular pattern — say so upfront. Constraints narrow the solution space and prevent Claude from going in an unhelpful direction.

### Iterate, Don't Restart

Claude is conversational. If the first response isn't right, correct it directly in the same session. When correcting, be specific:

- "The function name should be `calculateThrust`, not `compute_thrust`" — good
- "That's not right" — not useful

The more precisely you describe what's wrong, the faster Claude converges on the right answer.

### Break Large Tasks Down

One focused request per message is more reliable than one massive request. If you have a complex task, break it into steps and work through them sequentially. This also makes it easier to catch errors before they compound.

### Verify the Output

Claude can be wrong. It can misread a file, hallucinate an API that doesn't exist, or make a logic error that looks plausible. Review code before running it, check facts it cites, and don't treat its output as ground truth without a sanity check.

---

## 5. Context Management

### What the Context Window Is

Every Claude session operates within a context window — a fixed-size memory that holds the entire conversation: your messages, Claude's responses, any files it has read, and the output of every tool call it has made. There is a hard limit on how much fits. When that limit is approached, older content is compressed or dropped, and Claude's ability to reference earlier parts of the session degrades.

This is not a bug. It is a fundamental property of how large language models work, and managing it deliberately is one of the most important habits to develop.

### What Degrades First

As a session grows, Claude will start to:

- Lose track of instructions given early in the conversation
- Repeat itself or contradict earlier responses
- Fail to recall details about files it read earlier
- Produce less coherent responses overall

If you notice any of these, the session has likely consumed most of its context budget. The right move is to start a new session, not to keep pushing.

### What Eats Context Fast

- Reading large files in full
- Long stack traces or log dumps
- Many sequential tool calls (file reads, searches, terminal output)
- Extended back-and-forth without progress

### How to Manage It

**Be selective about what you load.** Use `@file` references for specific files rather than asking Claude to read everything in the project. Only load what's directly relevant to the current task.

**Start fresh for new tasks.** Don't carry a session from one unrelated task into the next. Each new task should start with a new conversation.

**Re-establish context efficiently at the start of a new session.** You don't need to re-paste everything from the prior session. A brief summary of where you left off and what you're working on next is enough.

**Use CLAUDE.md for persistent context.** Information that should be available in every session — coding conventions, project structure, your preferences — belongs in CLAUDE.md, not in the chat. It reloads automatically at the start of every session without consuming conversation context. See Section 7.

### Monitoring Usage

The Claude Code panel displays a context usage indicator. Keep an eye on it during long sessions. When it approaches the limit, wrap up the current task and start a new session before quality degrades.

### Tokens and Usage Limits

Tokens are the unit Claude uses to measure all text it processes — every character in your messages, Claude's responses, file contents read, and tool call outputs all count. This matters in two ways:

**Short-term limit (5-hour rolling window).** Claude Pro enforces a usage cap within any rolling 5-hour window. If you burn through a large number of tokens in a concentrated session — heavy tool use, many file reads, long responses — you may hit this limit before the window resets. Claude will notify you when this happens. The fix is simply to wait for the window to roll over before continuing.

**Monthly budget.** Beyond the short-term window, Claude Pro includes a monthly token allocation. Normal day-to-day use rarely exhausts this, but intensive sessions — especially those involving large codebases, bulk file reads, or extended multi-step tasks — can compound quickly.

**Model choice affects token consumption.** More capable models are more expensive per token. Running a high-capability model on a simple task burns budget faster than necessary. Section 6 covers how to match model selection to task complexity.

The practical takeaway: don't treat tokens as unlimited. Focused, well-structured sessions are more efficient than long, exploratory ones that read many files and iterate without direction.

---

## 6. Model Selection

Claude Pro gives access to multiple models within the same interface. Bigger is not always better — matching the model to the task preserves your token budget and keeps response times reasonable.

### How to Switch Models

In the Claude Code panel, a model selector is available at the top of the chat interface. Click it to switch between available models. The selection persists for the session.

### The Model Tiers

As of early 2026, the Claude model family consists of three tiers. Anthropic releases updates periodically, so specific version numbers will change over time — the tiers themselves are stable.

| Model                   | Tier              | Best For                                                                                   |
| ----------------------- | ----------------- | ------------------------------------------------------------------------------------------ |
| **Claude Opus**   | Most capable      | Complex reasoning, architecture decisions, multi-step analysis, detailed technical writing |
| **Claude Sonnet** | Balanced          | Everyday coding, debugging, moderate complexity tasks — good default for most work        |
| **Claude Haiku**  | Fast, lightweight | Quick lookups, simple edits, short questions where speed matters more than depth           |

### Matching Model to Task

**Use Opus when:**

- The task requires deep reasoning across many constraints
- You're making a significant design or architecture decision
- You're writing a detailed technical document or analysis
- Earlier models gave unsatisfying results on the same task

**Use Sonnet when:**

- You're doing routine development work — writing functions, debugging, refactoring
- The task is well-defined and moderately complex
- You want a reliable default without burning through budget

**Use Haiku when:**

- You have a quick, narrow question
- You need a fast turnaround on a simple edit
- You're iterating rapidly and depth isn't the priority

### Why This Matters for Budget

More capable models consume more tokens per interaction. Using Opus for every task — including simple ones — will drain your 5-hour window significantly faster than necessary. Developing a sense for which tier fits which task is one of the more impactful habits for sustainable daily use.

---

## 7. Advanced: CLAUDE.md

### What It Is

`CLAUDE.md` is a markdown file that Claude reads automatically at the start of every session. It is persistent — unlike the chat window, which resets when you start a new conversation, CLAUDE.md reloads every time. Use it to store anything you'd otherwise have to re-explain at the start of each session.

### Where It Lives

There are two scopes:

- **Global** (`~/.claude/CLAUDE.md`) — applies to every Claude session regardless of which project is open. Use this for personal preferences, coding conventions, and general instructions that should always be in effect.
- **Project-level** (`<project-root>/CLAUDE.md`) — applies only when that folder is open in VS Code. Use this for project-specific context: file structure, how to run tests, architecture notes, team conventions.

Both files are read together when you open a project. Project-level settings take precedence over global ones where they conflict — global provides the baseline, project-level overrides it.

### What Belongs In It

Good candidates for CLAUDE.md:

- Preferred programming language and version
- Naming conventions (e.g., camelCase for variables, PascalCase for classes)
- Code style preferences (e.g., single quotes, type hints, no unnecessary comments)
- How the project is structured and where key files live
- How to run, test, or build the project
- Things Claude should never do (e.g., don't commit without asking, don't modify certain files)
- Communication preferences (e.g., concise responses, no preamble, peer-engineer tone)

### What Doesn't Belong In It

- Task-specific instructions for the current session
- In-progress work or status updates
- Anything that will change frequently — CLAUDE.md is for stable, durable context

### Example Structure

Below is an abbreviated example based on a real CLAUDE.md used in this project:

```markdown
# About Me

- **Name:** [Your Name]
- **Role:** Propulsion Engineer
- **Organization:** [Your Organization]

## Coding Defaults

- Primary language: Python
- Naming: camelCase variables/functions, PascalCase classes
- Style: single quotes, type hints, no unnecessary docstrings
- IDE: VSCode, Windows 11, bash terminal

## Communication Preferences

- Concise and technical — peer-engineer level
- Skip preamble, get to the answer
- If I'm wrong, say so directly
```

### Starting Simple

You don't need a complete CLAUDE.md on day one. Start with one or two preferences that you find yourself repeating, and add to it over time. The file compounds in value the more you use Claude — every piece of stable context you move into CLAUDE.md is context you never have to re-type again.

---

## 8. Advanced: Skills

### What Skills Are

Skills are reusable, pre-written instruction sets stored as markdown files that Claude loads on demand. Where CLAUDE.md provides always-on context, a skill is loaded only when explicitly invoked — keeping the default context window clean while making deep domain knowledge available when you need it.

### How They Work

Skills live in `~/.claude/skills/` as individual markdown files. They are invoked in the chat using a slash command:

```text
/skill-name
```

Claude reads the skill file and applies its instructions for the remainder of the session. Skills can also be configured to auto-trigger based on the nature of a request — for example, a `code-style` skill might load automatically whenever Claude is asked to write or review code.

To make Claude aware of available skills, list them in your CLAUDE.md with a brief description of when each applies.

### Skill Examples

The following skills are active in this project and illustrate what a mature skill library looks like:

| Skill                      | Invoke                      | Loads                                                                              |
| -------------------------- | --------------------------- | ---------------------------------------------------------------------------------- |
| `propulsion`             | `/propulsion`             | Rocket engine design knowledge, hybrid engine context, project-specific conventions |
| `code-style`             | `/code-style`             | Personal coding standards: naming, formatting, language-specific rules             |
| `thermo-fluids`          | `/thermo-fluids`          | Fluid dynamics, heat transfer, thermodynamics, CFD reference knowledge             |
| `additive-manufacturing` | `/additive-manufacturing` | AM process selection, GRCop-42 ecosystem, service bureaus, qualification standards |

### What Makes a Good Skill

A skill is worth creating when the material:

- Covers a topic likely to come up repeatedly across sessions
- Would take significant effort to re-explain from scratch each time
- Represents curated, vetted knowledge — not rough notes
- Is stable enough to serve as a reference rather than something in active flux

A one-off calculation does not warrant a skill. A structured domain reference that you'd want pre-loaded for a whole class of tasks does.

### Skills as Institutional Knowledge

This is where skills become more than a personal productivity tool. When an engineer codifies their domain expertise into a skill, that knowledge becomes available to every team member who installs it. A structures engineer's materials and loads reference, a controls engineer's GNC knowledge, a propulsion engineer's engine cycle expertise — each of these, once written as a skill, stops being siloed in one person's head and becomes part of a shared library.

Over time, a team-maintained skill library means new engineers start with access to accumulated institutional knowledge on day one, and experienced engineers spend less time re-explaining fundamentals in every conversation.

### Creating a Skill

1. Create a markdown file in `~/.claude/skills/` — e.g., `my-domain.md`
2. Write the reference content: domain knowledge, conventions, decision frameworks, lookup tables
3. Add an entry to your CLAUDE.md listing the skill name, invoke command, and what it covers
4. Test it by invoking `/my-domain` in a session and verifying Claude applies the knowledge correctly

Skills improve with use — treat them as living documents and update them as your understanding deepens.

### Sharing Skills Across the Team

Skills live in each engineer's local `~/.claude/skills/` directory. To share a skill with the team, the simplest approach is to maintain a shared repository (e.g., a git repo or shared network folder) where skill files are stored. Team members clone or copy the files into their own `~/.claude/skills/` directory and add the corresponding entries to their CLAUDE.md. This is a manual process — there is no automatic sync mechanism.

---

## 9. Advanced: objectives.md Pattern

### The Pattern

For complex tasks, write your instructions into a dedicated markdown file and tell Claude to read it, rather than typing the request directly in chat. The invoke is simple:

> "Read `objectives.md` and do what it says."

Claude reads the file, loads the full context, and executes. The file can be named anything — `objectives.md` is a convention, not a requirement.

### Why It Works

Typing a complex request in the chat box invites shortcuts. Writing it into a structured file forces you to think through the task clearly before Claude sees it — what you want, what you don't want, what Claude should and shouldn't do, and what the expected output looks like. The act of writing the file often surfaces ambiguities before they become problems.

It also gives you a file you can iterate on. If Claude misses something, update the objectives file and re-run rather than trying to course-correct mid-conversation.

### What a Good Objectives File Looks Like

Structure it with numbered top-level goals and nested bullets for detail. Be explicit about scope boundaries — what Claude should produce, and what it should leave alone. Include output format expectations if they matter.

Example:

```markdown
# Objectives

1. Refactor the `feedSystem` module to separate the pressure drop calculation
   from the valve sizing logic.

   - Create a new function `calcPressureDrop()` that takes flow rate, fluid
     properties, and line geometry as inputs
   - The valve sizing logic in `sizeValve()` should remain unchanged
   - Do not modify any function signatures that are called externally

2. Add type hints to all functions in the module.

   - Follow existing naming conventions in the file
   - Do not add docstrings unless a function has none at all

3. Write a brief summary of the changes made to `refactorNotes.md`.

   - I will handle the commit — do not run any git commands
```

### When to Use It

The objectives file pattern is most valuable when:

- The task has multiple distinct steps
- There are explicit constraints on what Claude should and shouldn't touch
- You want to review and refine the instructions before executing
- You're kicking off a session where you want Claude to work through a substantial piece of work with minimal back-and-forth

For simple, single-step requests, a direct chat message is faster. Reserve this pattern for tasks where the structure earns its overhead.

---

## Appendix: How This Document Was Written

This guide was co-authored with Claude using a structured workflow that itself demonstrates several of the practices described above. The process is worth documenting — both as a concrete example of what effective Claude use looks like, and as a template for producing similar documentation in the future.

### The Workflow

**Stage 1 — Context Gathering.** Rather than asking Claude to "write a best practices guide," the session started with a structured information transfer. Claude asked targeted questions about the audience (engineers with no prior Claude exposure), the primary interface (Claude Code in VS Code), the use cases (debugging, research, documentation), and the specific behaviors to instill or prevent (e.g., vague feedback, context mismanagement). The author provided context in shorthand, including concrete examples like the objectives.md pattern and the existing skill library.

**Stage 2 — Section-by-Section Drafting.** The document was built incrementally. For each section, Claude brainstormed candidate content, the author curated what to keep or drop, and Claude drafted. Refinements were made with specific surgical feedback ("add the 5-hour window," "move the quick reference to the top") rather than broad rewrites. No section was finalized until the author was satisfied.

**Stage 3 — Reader Testing.** Once all sections were drafted, Claude ran the completed document through a fresh sub-agent — a separate Claude instance with no prior context — and asked it to answer realistic reader questions. This simulates what happens when a new engineer opens the doc: does it answer their questions without assumed knowledge? Two gaps surfaced and were fixed before the doc was finalized.

### Why This Matters

This workflow is an instance of the objectives.md pattern at the session level: the author provided structured, layered context at the start, and Claude executed iteratively from that foundation. The document also demonstrates context management in practice — the session spanned many exchanges and file edits, with context kept focused by working section by section rather than attempting to draft everything at once.

The entire session that produced this document is available for reference upon request.
