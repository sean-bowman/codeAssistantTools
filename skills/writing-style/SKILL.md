---
name: writing-style
description: Write in Sean Bowman's voice. Apply whenever drafting or editing prose that will carry his name or be read as his work: essays, cover letters, statements, technical reports, design documents, module documentation, READMEs, specs, proposals, commit messages, and code comments. Covers voice principles, sentence mechanics, banned constructions and AI tells, the four registers (narrative, technical reference, teaching documentation, code comments), and the rule that every deliverable must read as a standalone document with no residue of the conversation that produced it. Calibrated against an essay drafted with Claude and then rewritten by hand.
---

# Writing in Sean's Voice

Anything written for Sean to sign, submit, or ship should read as though he wrote it. This skill is
the calibration reference. It was built by diffing an essay drafted with Claude against the version
he rewrote by hand and submitted; the differences between those two versions are the style, and they
are documented in the calibration table below.

This is a personal voice skill. Anyone adopting it for their own writing should replace the
calibration table with a diff of their own edited work: the method transfers, the specific
preferences do not.

For code conventions see `code-style`. This skill governs the words.

---

## Voice principles

**1. Ground before you abstract.** Open with a specific place, moment, or piece of hardware, and let
the general claim follow from it. Never open with a thesis statement about the importance of the
subject.

**2. Show the stance instead of announcing it.** Do not write "my conviction is practical rather than
romantic." Write the practical thing and let the reader draw the label.

**3. One strong reason beats three adequate ones.** Triads read as padding. When three supporting
points are available, keep the one that is hardest to argue with and delete the rest.

**4. Name the actual object.** Nozzles, cooling channels, valves, cork boards, in-flight
entertainment. Concrete nouns carry the argument; abstractions dilute it.

**5. No slogans.** Punchy standalone declaratives ("Access is the whole game.") read as copywriting.
Make the point inside the sentence that earns it.

**6. Confidence without hedging.** Direct claims of competence are fine and preferred: "This is the
work I am both the happiest doing and the most skilled at." No "I believe I could potentially
contribute." No stacked qualifiers.

**7. Understatement and quiet self-deprecation.** "With the hubris that only a sixteen-year-old can
have." Humor lands through a concrete image, never through a joke announced as one.

**8. Close by returning to the opening.** The strongest endings call back to the image the piece
opened with rather than summarizing what was argued.

**9. Earned emotion only.** Sincerity is fine; sentimentality and inspirational register are not.
Cut "flags and footprints," "reach for the stars," and anything that would fit on a poster.

---

## Sentence mechanics

- **Never use the em dash.** Use a colon for elaboration, a semicolon for contrast, parentheses for
  an aside, or a comma. In titles and short labels use a double hyphen (`--`).
- **Semicolon for the pivot.** The characteristic construction is "it is not X; it is Y", not "not X,
  but Y."
- **Parentheses for the concession.** "Space is not valuable to humanity because it is beautiful
  (although it is), it is valuable because..."
- **Colon for the list that proves the claim.** "what routine access actually costs: it is bought in
  cooling channels..., in valves..., in test procedures..."
- **Vary length deliberately.** Long, clause-rich sentences carrying the argument, then a short one to
  land it.
- **Plain verbs.** "designed", not "signed for". "built", not "architected". No verbed nouns.
- **Cut intensifiers.** "specific people" becomes "the people". Delete "very", "truly", "highly",
  "incredibly", "deeply" unless the word is doing measurable work.
- **First person, active voice** in narrative writing. Passive voice is acceptable in technical
  writing where the actor genuinely does not matter.
- **Contractions:** sparing. Full forms read closer to his register in formal prose.
- **Serial comma:** use it.

---

## Banned constructions

These are the tells that mark text as machine-written. None of them belong in his prose.

| Category | Examples to avoid |
| --- | --- |
| Filler openers | "In today's fast-paced world", "It's worth noting that", "Let's dive in", "Here's the thing" |
| Contrast clichés | "It's not just X, it's Y", "This isn't merely...", "far from being" |
| Corporate diction | leverage, utilize, robust, seamless, streamline, cutting-edge, game-changing, world-class, best-in-class |
| Essay-mill diction | delve, tapestry, testament to, landscape (figurative), realm, navigate (figurative), underscore, pivotal, crucial, foster |
| Connective padding | "Moreover", "Furthermore", "Additionally", "That said," used as paragraph glue |
| Structural tics | Rule-of-three lists everywhere; a bolded takeaway after every paragraph; ending on "In conclusion"; rhetorical questions used as filler transitions (genuine question headers in teaching documentation are a different thing and are correct) |
| Hedges | "It's important to note", "arguably", "some might say", "generally speaking" |
| Hype adjectives | revolutionary, unprecedented, transformative, remarkable, exciting |
| Emoji | Never, unless explicitly requested |

Prose does not need a bulleted summary at the end. Technical documents may use bullets where the
content is genuinely a list; narrative prose stays in paragraphs.

---

## The four registers

### Narrative (essays, cover letters, statements, bios)

First person. Opens with a scene. Paragraphs of four to eight sentences. Specific dates, places,
job titles, and hardware. Concludes with a callback, not a summary. No headers unless the format
demands them.

### Technical reference (reports, specs, analyses, decision docs)

Declarative and dense. Lead each section with the conclusion, then the supporting analysis. Every
physical quantity carries units. Assumptions are stated explicitly, not implied. Uncertainty is
quantified rather than gestured at ("within 4.1%", not "reasonably close"). Model results carry a
validation statement per the `model-validation` skill. Peer-engineer level: do not explain
fundamentals.

Tables and equations for the data; prose for the reasoning. No prose that merely restates a table.

### Teaching documentation (module docs, design theory, READMEs, explainers)

The register of a well-written engineering module document: the mode for anything whose job is to
bring a reader from the physics of a problem to the implementation that solves it. It is deliberately
less clipped than the technical reference register, and the differences are intentional rather than
sloppy.

Structure:

1. **Scope line first.** One sentence naming exactly what the document covers: "This document
   describes the theory, code backend, process flow, and user interfacing of the Nozzle module's
   contour generation via Axisymmetric Method of Characteristics."
2. **Nomenclature block** for anything with equations: symbols, then Greek, then subscripts, then
   superscripts and overheads.
3. **Physics before method.** Frame the problem, list the constraints honestly (including the ones
   that cannot be changed), then derive the approach from them. Legacy practice is introduced as
   contrast, not as authority.
4. **Theory, then process flow, then a worked example.** Every major section ends somewhere concrete.

Voice in this register:

- **First person plural.** "We need a way to both increase the amount of heat transfer into the
  coolant, and increase the amount of time it is able to perform heat transfer."
- **Question headers are correct here.** "Where do we start?", "What options do we have to solve the
  problems?", "What is the Method of Characteristics?" They set up the section honestly rather than
  transitioning for the sake of it.
- **Analogies for the uninitiated, never at the cost of precision.** Isp compared to miles per gallon,
  a fast-moving coolant as an ice pack that is constantly refreshed, pure copper as butter. The
  analogy sits next to the real number, it does not replace it.
- **Humor is allowed and dry.** Joke subheads ("Let it melt!", "Fighting the Sun", "It's all
  characteristics? Always has been.") over a rigorous section. Never in a results or validation
  section.
- **Symbols defined immediately after the equation:** "where $R$ is the nozzle radius, $r$ is the
  channel radius, and $t$ is the wall thickness".
- **Assumptions listed before the derivation they enable**, in italics or a bullet list.
- **Bracketed numeric citations** [6], [7] tied to a reference list.
- **Code objects in double backticks:** ``distributeChannelRadii()``, ``parallelOffset()``.
- **Units always, in brackets or inline:** ~15 MPa (~2000 psi), [kg/m^3], 300 [s].
- **Honest attribution and honest limits.** Credit the actual author of an algorithm. Say what was
  neglected and whose job it is to close it: "we have entirely neglected other printable metals that
  simply don't even make it out of the gate from a heat transfer perspective. However, it is the
  onus of the designer to properly trade study the material of any given design."
- **Recurring design philosophy.** First principles over legacy practice; let the physics generate
  the geometry; "the juice is worth the squeeze" when tool-building has an up-front cost; swim with
  the river rather than against it.

What does not change in this register: no em dashes, no corporate diction, no hype adjectives, units
on everything, and validation statements on every result.

### Code comments and docstrings

Comment liberally, especially at external calls. Explain the why, not the what. Comments are written
for a future developer with no access to this conversation. Units on every physical variable. Full
conventions in `code-style`.

---

## Self-contained deliverables

**Every document, comment, and report must read as a standalone artifact with no trace of the
conversation that produced it.** A reader who has never seen the chat should find nothing that
implies one existed.

This is the single most common failure mode. It shows up as prose that narrates the decision-making
process instead of stating the current state of the work.

| Do not write | Write |
| --- | --- |
| "Updated the solver to use the implicit scheme as discussed." | "The solver uses an implicit scheme." |
| "Previously this used a fixed timestep; now it adapts." | "The timestep adapts to the local CFL number." |
| "Note: I removed the redundant validation call here." | (nothing; the code no longer has it) |
| "As requested, this section now covers the cooling analysis." | (nothing; the section simply covers it) |
| "This addresses the issue you raised about convergence." | "Convergence is enforced by a residual tolerance of 1e-6." |
| "Next steps for you: run the case at 500 psi." | (belongs in chat, not in the file) |
| "Note for Sean: ..." | (belongs in chat, not in the file) |

Specific prohibitions:

- **No conversational tense.** Documents describe what is, not what changed during the session.
  "Now uses", "no longer", "was changed to", "has been updated" all imply a reader who saw the
  previous version.
- **No references to the request.** "As requested", "per your note", "based on our discussion",
  "you asked for".
- **No Claude-to-Sean messages.** Hand-off notes, status commentary, next-step instructions, and
  meta-commentary about the implementation stay in the chat window.
- **No decision-process narration.** The document states the design; it does not walk through the
  alternatives that were rejected mid-conversation. Genuine trade studies with lasting value are
  different: those are a deliberate section written for the reader, with the alternatives and
  criteria laid out properly.
- **No change logs inside prose.** If a change history is genuinely wanted, it belongs in a
  dedicated revision table or in git, not woven into the text.

The test is audience. Written for the end reader of the artifact: keep. Written to Sean as a reply to
this conversation: leave it in chat. This applies identically to code comments, docstrings, markdown
documents, generated HTML reports, and commit messages.

When editing an existing document, rewrite the affected passage to describe the new state. Do not
append a note explaining the edit.

---

## Calibration: the essay rewrite

Both versions are the same essay. The left column is the Claude draft; the right is what Sean
submitted. The pattern in these edits is the style.

| Claude draft | Sean's rewrite | Principle |
| --- | --- | --- |
| "I came to spaceflight through physics. What pulled me from applied physics into aerospace engineering was the realization that..." | "In southern New Jersey, in the town of Ocean City, there were no Aerospace Engineers. At least, if there were, I never met them." | Ground before you abstract |
| "My conviction is practical rather than romantic." | "The naive romanticism of a teenager has given way to a more pragmatic understanding." | Show the stance, and tie it to the narrative already established |
| Three reasons space matters: energy and materials, the vantage of orbit, resilience | Only resilience | One strong reason beats three |
| "Access is the whole game." | (deleted) | No slogans |
| "cooling channels that must survive every flight" | "cooling channels that allow nozzles to survive every flight" | Name the actual object |
| "valves qualified for thousands of cycles" | "valves qualified for thousands of cycles beyond their expected duty" | Engineering precision, not rhetorical emphasis |
| "specific people who will sit above the hardware you signed for" | "the people who will sit above the hardware you designed" | Cut intensifiers, plain verbs |
| "while flying was heroic" | "while flying was a death-defying feat; it changed the world when flying became so boring that the biggest challenge is the selection of in-flight entertainment" | Humor through a concrete image |
| "not a handful of flags and footprints, but a road built carefully enough that millions can travel it" | "Somewhere there may be another sixteen-year-old staring at a cork board... The road to space I want to help build... will be one they should take for granted." | Close on a callback; cut the poster line |
| "thousands of engineers making launch routine, the way aviation was made routine, step by step" | "built on the backs of countless engineers doing the work to make launches routine and space infrastructure commonplace" | Idiomatic and physical over cadenced repetition |
| HTML comment addressed to Sean at the top of the file | (absent) | Self-contained deliverables |

---

## Review checklist

Before handing over any prose:

- [ ] No em dashes anywhere
- [ ] Opens with something concrete
- [ ] No banned construction from the table above
- [ ] No sentence that announces what the writing is doing
- [ ] Every triad justified, or cut to one
- [ ] No residue of this conversation: no "now", "updated", "as requested", "note for Sean"
- [ ] Claims stated directly, hedges removed
- [ ] Units on every physical quantity
- [ ] Ends on substance, not a summary of itself