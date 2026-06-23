---
name: ai-landscape
description: Apply current AI model landscape knowledge when advising on tool selection, model comparison, pricing, benchmark interpretation, API costs, subscription plans, or compliance considerations for AI use in engineering and aerospace workflows. Triggers on questions about which model to use, AI tool comparisons, Claude vs GPT vs Gemini, API pricing, context windows, or export control guidance for AI tools.
---

# AI Landscape Knowledge Base

Data as of **March 4, 2026**. Sources: provider docs, SWE-bench, GPQA Diamond, Artificial Analysis,
LM Arena. Update this file when major model releases or pricing changes occur.

---

## Current Model Roster

14 tools evaluated across 8 providers. Key benchmarks:
- **SWE-bench Verified**: % of 500 real GitHub issues resolved. Best practical coding measure.
- **GPQA Diamond**: Graduate-level STEM reasoning. Sharpest frontier differentiator.
- **MMLU**: Broad academic knowledge. Saturating — frontier models cluster 88–92%.

| Model | Provider | SWE-bench | GPQA | Input $/1M | Output $/1M | Context |
|-------|----------|-----------|------|-----------|------------|---------|
| Claude Opus 4.6 | Anthropic | 80.8% | 91.3% | $5.00 | $25.00 | 200K |
| Claude Sonnet 4.6 | Anthropic | 79.6% | 74.1% | $3.00 | $15.00 | 200K |
| Claude Haiku 4.5 | Anthropic | 73.3% | — | $1.00 | $5.00 | 200K |
| GPT-5.2 | OpenAI | — | — | $1.75 | $14.00 | 400K |
| GPT-5 mini | OpenAI | — | — | $0.25 | $2.00 | 128K |
| o3 | OpenAI | 71.7% | 87.7% | $10.00 | $40.00 | 200K |
| Gemini 3.1 Pro ★ | Google | 80.6% | 94.3% | $2.00 | $12.00 | 1M |
| Gemini 2.5 Pro | Google | 63.8% | 84.0% | $1.25 | $10.00 | 1M |
| Gemini 2.5 Flash | Google | — | — | $0.15 | $0.60 | 1M |
| Grok 4 | xAI | ~69.1% | ~83.3% | $3.00 | $15.00 | 256K |
| Llama 4 Maverick | Meta | — | — | Free* | Free* | 1M |
| Mistral Large 2 | Mistral AI | 35.0% | 59.6% | $2.00 | $6.00 | 128K |
| GitHub Copilot | Microsoft | — | — | subscription | — | — |
| Perplexity Pro | Perplexity AI | — | — | subscription | — | — |

★ Preview status (released Feb 19, 2026) — not yet GA. Production stability not guaranteed.
\* Llama 4 Maverick: free to self-host; third-party API ~$0.15–$0.60/1M. Llama 4 Scout offers 10M context.
~ marks community-sourced or estimated scores pending independent verification.
Gemini 2.5/3.1 apply a 2x price multiplier above 200K tokens per request.
GPT-5 nano: $0.05/$0.40/1M (ultra-budget, not in main table). o3 Pro: $150/1M.

---

## Top Picks by Category

### Subscription Plans
| Category | Winner | Price | Rationale |
|----------|--------|-------|-----------|
| Best value subscription | Google AI Premium | $20/mo | Gemini 2.5 Pro + 3.1 Pro, 2TB Google One, Workspace integration |
| Best developer subscription | GitHub Copilot | $0–$39/mo | Free tier: 2K completions + 50 chats/mo; $10/mo Individual = unlimited across all IDEs |
| Best AI chat subscription | Claude Pro | $20/mo | Sonnet 4.6 + Opus 4.6, extended thinking, projects, ~5x free usage |
| Best research subscription | Perplexity Pro | $20/mo | 600+ pro searches/day, inline citations, academic DB integration |
| Best power tier | Claude Max 5x | $100/mo | 5x Pro volume, highest priority, all Claude models, Claude Code |

### Model Performance
| Category | Winner | Rationale |
|----------|--------|-----------|
| Best overall model | Claude Sonnet 4.6 | 79.6% SWE-bench at 40% of Opus cost; best office productivity Elo (1633 GDPval-AA) |
| Best frontier benchmarks | Gemini 3.1 Pro | 94.3% GPQA Diamond (highest of any model), 80.6% SWE-bench; Preview status |
| Best API value | Gemini 2.5 Flash | $0.15/$0.60/1M with 1M context, full multimodal, thinking mode |
| Best long context | Gemini 2.5 Pro | 1M tokens (stable GA), 89.8% MMLU, audio/video input |
| Best open source | Llama 4 Maverick | Open-weight commercial license, vision, 1M context, 73.4% MMMU multimodal |

---

## Feature Matrix (key differentiators)

| Model | Vision | Audio | Web Search | Thinking | Image Gen | Open Source |
|-------|--------|-------|-----------|----------|-----------|-------------|
| Claude Opus 4.6 | Y | — | Y | Y | — | — |
| Claude Sonnet 4.6 | Y | — | Y | Y | — | — |
| Claude Haiku 4.5 | Y | — | Y | Y | — | — |
| GPT-5.2 | Y | Y | Y | Y | Y | — |
| o3 | Y | — | Y | Y | — | — |
| Gemini 3.1 Pro | Y | Y | Y | Y | Y | — |
| Gemini 2.5 Pro | Y | Y | Y | Y | — | — |
| Gemini 2.5 Flash | Y | Y | Y | Y | Y | — |
| Grok 4 | Y | — | Y | Y | — | — |
| Llama 4 Maverick | Y | — | — | — | — | Y |
| Mistral Large 2 | — | — | — | — | — | — |

All models above have tool/function use and API access except Perplexity Pro and GitHub Copilot
(which are product-layer platforms, not raw model APIs).

---

## Pricing Tiers

**Budget** (free–$1/1M input): Gemini 2.5 Flash, GPT-5 mini, Claude Haiku 4.5, Llama 4 Maverick
**Mid** ($1–$5/1M input or subscription): Claude Sonnet 4.6, GPT-5.2, Gemini 2.5 Pro, Gemini 3.1 Pro,
Grok 4, Mistral Large 2, GitHub Copilot, Perplexity Pro
**Premium** ($5–$10+/1M input): Claude Opus 4.6, o3

---

## Model Selection Logic for Engineering Workflows

**Daily coding / agentic work:** Claude Sonnet 4.6. Best SWE-bench per dollar; extended thinking; top office productivity Elo. Current recommended baseline.

**Hard scientific reasoning / complex agent architectures:** Claude Opus 4.6. 91.3% GPQA Diamond; 80.8% SWE-bench. Only step up when Sonnet is demonstrably insufficient — it's within 1.2% on SWE-bench at 2.5x the API cost.

**Frontier benchmark tasks (not yet production):** Gemini 3.1 Pro. Leads on both GPQA Diamond (94.3%) and SWE-bench (80.6%). Preview status — don't use for mission-critical stable workloads.

**Full codebase ingestion / long documents:** Gemini 2.5 Pro. 1M token context (stable GA). Claude's 200K is sufficient for most tasks; upgrade when context is the actual bottleneck.

**Multimodal (audio + video + image gen) at scale:** GPT-5.2 or Gemini 3.1/2.5 Pro. Claude has no audio I/O or image generation. If those are hard requirements, switch providers.

**High-volume pipelines / cost-sensitive:** Gemini 2.5 Flash ($0.15/$0.60/1M) or Claude Haiku 4.5 ($1/$5/1M). Flash wins on pure cost + features; Haiku wins on Anthropic ecosystem consistency.

**On-prem / data-sovereign / regulated:** Llama 4 Maverick (self-hosted). No per-token cost, no data leaves your infrastructure. Requires significant infrastructure investment.

**EU GDPR / data residency:** Mistral Large 2. EU-hosted by default, strong multilingual. Note: SWE-bench at 35% — well below 2026 frontier. Correct compliance choice, not a performance choice.

**Real-time social/news grounding:** Grok 4. Unique real-time X/Twitter and live web access. Grok 4 Fast variant offers 2M context at $0.20/$0.50/1M.

**IDE code completion:** GitHub Copilot. Purpose-built for inline completion; not a general reasoning API. Free tier covers light use; $10/mo Individual for unlimited completions.

**Source-grounded research:** Perplexity Pro. Best-in-class cited web search with academic DB integration. Not suitable for coding or agentic tasks.

---

## Subscription Plan Details

### Anthropic (Claude.ai)
- Free: Claude Sonnet 4.6, limited daily messages
- Pro ($20/mo): Sonnet 4.6 + Opus 4.6, ~5x free usage, extended thinking, Projects, Claude Code (limited)
- Max 5x ($100/mo): all Claude models, 5x Pro usage, highest priority, Claude Code, early access
- Max 20x ($200/mo): 20x Pro usage, same features as Max 5x

### OpenAI (ChatGPT)
- Free: limited GPT-5.2 access, GPT-4o mini default
- Plus ($20/mo): GPT-5.2 + o1, ~80 messages/3hr, DALL-E 3, advanced voice, code execution, web search
- Pro ($200/mo): unlimited o1 pro mode, extended thinking, all tools, early access

### Google (Gemini)
- Free: Gemini 2.0 Flash, standard limits, web search, Google app integration
- AI Premium ($20/mo): Gemini 2.5 Pro + 3.1 Pro, Deep Research, Gems, NotebookLM Plus, 2TB Google One, Workspace integration

### xAI (Grok/X)
- X Premium ($8/mo): limited Grok 4
- X Premium+ ($16/mo): full Grok 4, web search, X integration, image gen
- SuperGrok ($30/mo): extended thinking, priority access, DeepSearch, maximum limits

### Microsoft (GitHub Copilot)
- Free: 2K completions + 50 chats/mo, multi-model backend (GPT-5.2/Claude 4.x/Gemini)
- Individual ($10/mo): unlimited completions + chat, mobile, CLI
- Business ($19/mo): org management, audit logs, SAML SSO
- Enterprise ($39/mo): codebase indexing, knowledge bases, advanced security

---

## Compliance for Aerospace / Defense-Adjacent Work

### Key Principle
No consumer-tier AI subscription is appropriate for defense program technical data, regardless of
provider. Enterprise tier with a DPA and no-training guarantee is the minimum bar for anything
touching CUI or export-controlled technical data.

### Provider Compliance Posture (brief)
| Provider | ITAR | FedRAMP | SOC 2 | GDPR | DPA Available |
|----------|------|---------|-------|------|---------------|
| Anthropic | None | None | Yes | Yes | Enterprise only |
| OpenAI | Partial* | Partial* | Yes | Yes | Enterprise; Azure Gov path |
| Google | Partial* | Partial* | Yes | Yes | GCP Vertex AI / Workspace |
| xAI | None | None | No | No | None |
| Microsoft | Partial* | Partial* | Yes | Yes | Business+; Azure Gov path |
| Meta (self-hosted) | Self-managed | Self-managed | No | Yes | N/A |
| Mistral AI | None | None | Yes | Yes | Enterprise |
| Perplexity AI | None | None | No | No | None |

\* "Partial" means a government cloud path exists (Azure OpenAI Government, GCP FedRAMP, Azure Gov)
but the consumer product is not cleared. Defense contractors should use those government cloud paths,
not the consumer APIs.

### ITAR / EAR Divide for Commercial Rocketry

**USML Category IV(d) threshold:** Propulsion systems with total impulse ≥ 8.41 × 10⁵ N·s (~189,000
lbf·s) are ITAR-controlled. This covers essentially every serious orbital or suborbital launch
vehicle engine, regardless of mission or customer. Post-2024 reform moved some less-sensitive items
to EAR CCL (9A004, 9A515) but core propulsion hardware and technical data for large engines remain ITAR.

**Generally safe to discuss with AI tools:**
- General propulsion physics, thermodynamics, Isp equations from open literature
- Publicly available propellant chemistry (general combustion properties of RP-1, LOX, LH2, N2O4)
- Open-source simulation methods (CEA, OpenFOAM, FEA from public literature)
- Software development not specific to controlled hardware (data pipelines, tooling, test parsing)
- Structural analysis using public methods (generic FEA, material selection from public datasheets)
- System architecture discussions without specific performance parameters (concept-level trades)
- Technical writing that does not include controlled performance parameters
- GNC concepts from academic/open literature (PID theory, Kalman filter fundamentals)

**Scrutiny required — likely export controlled:**
- Specific performance parameters of engines at or above USML threshold (Isp, thrust, Pc, O/F, burn time)
- Novel or proprietary propellant formulations, burn rate modifiers (potentially ITAR Cat V)
- Combustion stability analysis tied to specific controlled hardware geometry
- Turbopump internals, combustion chamber dimensions, nozzle contours for controlled engines
- GNC algorithms tied to specific controlled vehicle performance
- Composite/material specs for controlled hardware (filament winding parameters for USML vessels)
- Defense payload integration details (dispenser mechanisms, separation timing, payload adapters)
- Any data document already marked CUI, ITAR, or export-controlled

**Deemed export reminder:** Sharing ITAR-controlled technical data with a foreign national employee
via an AI tool that transmits prompts to a third-party server is a deemed export requiring a DDTC
license. This applies to foreign nationals in the US on valid visas. A Technology Control Plan (TCP)
is required before using cloud AI on controlled work when the team includes foreign nationals.
EAR-controlled data shared with nationals of embargoed countries is similarly restricted.

Sending EAR-controlled technical data to EU-hosted servers (e.g., Mistral) may implicate US export
regulations — consult counsel before routing controlled technical data outside the US.

### Regulatory Developments (2025–2026)
- **CMMC 2.0**: Phase-in began late 2025; L2 contractors must include AI tools touching CUI in
  system security plans. Consumer AI subscriptions explicitly non-compliant for CUI.
- **NIST AI RMF**: De facto baseline for federal contractor AI governance. Enterprise DPAs and
  no-training guarantees required for regulated workflows.
- **DoD Responsible AI**: Updated 2025; AI-assisted engineering decisions on defense programs
  must be documented. Favors enterprise agreements over consumer subscriptions.
- **EU AI Act**: Enforcement began 2025; full enforcement mid-2026. Aerospace AI in safety-critical
  workflows may qualify as high-risk under Annex III.
- **BIS AI Export Controls**: Expanded 2025 to cover advanced model weights and inference hardware.
  Sharing detailed engineering prompts with non-US-hosted services for EAR-controlled design may implicate.
- **FAR/DFARS Cybersecurity**: Updated clauses require NIST 800-171 for all systems processing CUI,
  including endpoints running AI assistants that log/transmit prompts externally.

---

## Notes for Claude When Using This Skill

- The **current model powering this Claude instance is Claude Sonnet 4.6** (the recommended baseline).
- When asked "which AI to use" in an engineering context, default to Sonnet 4.6 unless there is a
  specific requirement that forces a different choice (audio I/O, longer context, EU data residency, etc.).
- For cost estimates, use the per-token rates above. Average engineering prompt: ~1–5K tokens in,
  ~1–3K tokens out. Model a Sonnet 4.6 session at ~$0.003–0.06 per exchange.
- When recommending subscriptions, Claude Pro ($20/mo) is the baseline recommendation for
  engineering workflows. Max 5x ($100/mo) when volume limits become a recurring bottleneck.
- All compliance guidance in this skill is informational only. Direct users to consult an export
  compliance officer or legal counsel for binding determinations.

---

## How to Update This Skill

When major releases or pricing changes occur:
1. Update the model roster table and feature matrix
2. Revise the top picks section if rankings change
3. Update the subscription plan details
4. Note the new data date at the top of the file
5. Archive any superseded models to an "Archived" section below if useful for historical comparison

Primary sources to check: provider pricing pages, Artificial Analysis, SWE-bench leaderboard,
GPQA leaderboard, Anthropic/OpenAI/Google technical reports, LM Arena Elo rankings.
