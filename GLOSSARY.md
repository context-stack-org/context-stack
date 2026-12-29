## Family Doctrine

> Probabilistic intelligence must operate inside deterministic governance boundaries.

This is the unifying principle across the whole family. The stack's composition is defined once, in COMPOSITION.md; the Context Stack entry below states it verbatim.

Do not introduce any term, feature, or design decision anywhere in the family that contradicts this doctrine.

---

# GLOSSARY.md — Canonical Terminology

Single source of truth for all terms used across the Context Stack and its reference implementations.

Before introducing a new term in any project repo, it must be defined here first.

---

## Cross-Project Terms

| Term | Definition | Used In |
|------|-----------|---------|
| Context Stack | ContextOps and ContextBoundary are the specification layer. contextboundary-gw, Sthala and Griha are reference implementations that apply it. See COMPOSITION.md | All |
| Apache 2.0 | The license for every Context Stack repository — no exceptions | All |

---

| Stack Maturity Snapshot | Derivative cross-project view of pillar maturity; not a maturity model | All |

## Griha Terms

| Term | Definition |
|------|-----------|
| Policy-bounded execution | Device or system actions that can only occur after passing deterministic validation and policy checks |
| Approval gate | Human-in-the-loop checkpoint required before high-risk actions execute |
| Provenance | Audit trail recording every intent, validation decision, and device action |
| Product layer | **Retired 2026-09-15.** Griha is a reference implementation, not a tier above anything. See COMPOSITION.md |

---

## ContextOps Terms

| Term | Definition |
|------|-----------|
| Triad | The three pillars of ContextOps: People · Process · Context |
| Spine | The four-stage lifecycle: Capture → Curate → Supply → Renew |
| Capture | Spine stage 1 — identifying and acquiring context inputs |
| Curate | Spine stage 2 — validating, enriching, and structuring context |
| Supply | Spine stage 3 — delivering context to AI systems at runtime |
| Renew | Spine stage 4 — retiring, refreshing, and governing context over time |
| Maturity Level | Five-level scale (1–5). ContextOps applies at Level 2 and above only |
| Context Architect | Role: designs the context governance structure |
| Context Owner | Role: accountable for a context domain |
| Context Curator | Role: maintains and validates context quality |
| AI Onboarding Manager | Role: manages AI system intake and context bootstrapping |
| Agent Operations Lead | Role: runs day-to-day agent context operations |
| Context Freshness Score | Metric: measures how current and valid the context supply is |
| Pilot-to-Production Conversion Rate | Metric: % of AI pilots that reach production |
| Two-Cost-Line Ratio | Metric: ratio of context production cost to context failure cost |
| Two-Cost-Line Diagnostic | Tool: identifies whether context costs or failure costs dominate |
| Agent Authority | Module (2026-07-06): governance of what an agent is permitted to do and who is accountable. Governance defined in ContextOps `agent-authority.md`; enforced by ContextBoundary. A module, not a stack layer |
| Agent Accountability | Every agent has a single named accountable human owner. An agent with no accountable owner is out of policy by definition (A1) |
| Autonomy Tier | Classification of how much an agent may do before a human decision is required — Trust Classification applied to action (A2). Distinct from Egress Tier |
| Least Agency | Default stance: minimum Autonomy Tier and minimum tool surface sufficient for purpose; escalation is explicit, owned, time-bound (A3) |
| Tool Supply Policy | Which tool/MCP sources an agent may consume, governed as a supply chain by source trust classification (A4) |

---

## ContextBoundary Terms

| Term | Definition |
|------|-----------|
| Egress Tier | Classification of where data is permitted to flow. Use "Egress Tier" — never "Privacy Tier" |
| Tier I | Never leaves the system by default; exceptions are governed crossings (ContextBoundary tier-classification). Most restrictive. Applies to sovereign data, PII, regulated records |
| Tier II | Anonymised or aggregated only, with consent or contractual basis. Applies to behavioural metrics, derived insights |
| Tier III | Explicit per-call API escalation. Least restrictive. Applies to public data, sanctioned lookups |
| Customer Sovereign Zone | Zone 1 — data that never leaves the customer boundary |
| AMS / Service Vendor Zone | Zone 2 — managed service providers operating in-boundary |
| Product Vendor Zone | Zone 3 — software vendors with scoped data access |
| Compute Vendor Zone | Zone 4 — infrastructure and cloud compute providers |
| LLM Vendor Zone | Zone 5 — model inference providers |
| Context Isolation | The property of keeping context within its permitted zone |
| Agent-External Attestation | Verification that an agent's egress actions conform to the declared tier |
| Deployment-Agnostic | ContextBoundary governs egress regardless of where the AI runs (cloud, on-prem, hybrid, edge) |
| GDPR Audit Profile | ContextBoundary's first jurisdiction implementation — maps tiers to GDPR obligations |
| Identity at Invocation | Agent Authority control E1: every invocation bound to the calling agent's accountable identity; unbindable invocations are blocked |
| Autonomy-Tier Gating | Agent Authority control E2: discovery, invocation, and approval requirements gated on the agent's Autonomy Tier |
| Tool Supply-Chain Filtering | Agent Authority control E3: untrusted-source tools/MCP capabilities filtered at discovery, before invocation is possible |

---

## Sthala Terms

| Term | Definition |
|------|-----------|
| Six-Layer Pipeline | Sthala's core processing sequence: Ingest → Extract → Verify → Compute → Narrate → Egress |
| Ingest | Pipeline layer 1 — receiving raw data inputs |
| Extract | Pipeline layer 2 — LLM-driven structured extraction from raw inputs |
| Verify | Pipeline layer 3 — validation of extracted output before computation |
| Compute | Pipeline layer 4 — deterministic code execution only. No LLMs at this layer |
| Narrate | Pipeline layer 5 — LLM-driven synthesis and explanation of computed results |
| Egress | Pipeline layer 6 — output delivery under ContextBoundary tier rules |
| Narrate/Compute Split | Core architectural constraint: LLMs handle Extract and Narrate only. All computation is code. Enforced at build time by linter |
| Recipe | A vertical deployment unit — a pre-configured pipeline for a specific domain and country |
| Profile | A YAML configuration preset defining model selection, hardware tier, and compliance posture |
| Airgapped | Sthala's default posture — no external network calls unless explicitly configured |

---

## Banned Terms

Do not use these in any project repo. They are either imprecise, misleading, or actively harmful to the project positioning.

| Banned Term | Use Instead | Reason |
|-------------|-------------|--------|
| Privacy Tier | Egress Tier | Egress-centric model, not privacy-centric |
| Local AI | (describe the deployment specifically) | Too narrow, anchors ContextBoundary to on-prem |
| On-prem AI | (describe the deployment specifically) | Same as above |
| Sovereign AI | (avoid or be specific) | Becoming compliance theatre per 2026 community feedback |
| Draft | (omit — use version number only) | Version labels never carry "Draft" suffix |
| Privacy tier | Egress Tier | Case variant of the same ban |

## Plain-language companion

The locked definitions above govern. These descriptions help readers find the technical terms.

| Plain name | Technical name | Shop-floor name | In plain words | Good to know |
|---|---|---|---|---|
| [Context Stack](https://context-stack.org/docs/what-is-context-stack) | Context Stack | — | Context Stack is an open-source project for keeping AI agents within limits. The AI suggests, fixed rules outside the AI decide, and risky steps wait for a person. It is open source. |  |
| [ContextOps](https://context-stack.org/ai-governance-framework.html#contextops) | ContextOps | Latest drawing | ContextOps is the part of Context Stack about what an AI reads: who owns each document, and when it must be checked again. | It is a way of working. It does not block an old document by itself. |
| [ContextBoundary](https://context-stack.org/ai-governance-framework.html#contextboundary) | ContextBoundary | — | ContextBoundary is the part of Context Stack that says which data may leave, which tools an AI agent may use, and which steps need a person's yes. | It is a written specification. The gateway is the software that applies it. |
| [Sthala](https://context-stack.org/ai-governance-framework.html#sthala) | Sthala | — | Sthala is the part of Context Stack that helps you decide where an AI should run: on your own computers or somewhere else, depending on the data. |  |
| [Griha](https://context-stack.org/ai-governance-framework.html#griha) | Griha | — | Griha is a worked example of Context Stack in a home, built on Home Assistant. |  |
| [Gateway](https://github.com/context-stack-org/contextboundary-gw) | contextboundary-gw | Tool store | The gateway is a separate program between an AI agent and your systems. It checks each request against fixed rules and answers: go ahead, ask a person, or no. | It controls only the requests that go through it. |
| [Job card](https://github.com/context-stack-org/contextboundary-gw) | Intent envelope | Job card | A job card is the set of tasks an agent is given: the task, the allowed tools, how many actions, and until when. The person responsible for the agent declares it. The agent cannot write its own. | It is optional in the gateway today. |
| [Held step](https://context-stack.org/hold-and-approve.html) | Step-up | — | A held step is one that the gateway has stopped until a person decides. Nothing runs while it waits. | Holding a step is not a yes. The approval is a separate, signed answer. |
| [Approval](https://context-stack.org/hold-and-approve.html) | Signed approval | Signature on the job card | An approval is a person's yes to one risky step. It works once, for that exact request, for a limited time. The agent cannot approve itself. | It shows whose key was used, not who was at the keyboard. |
| [Risky pair in one session](https://context-stack.org/hold-and-approve.html) | Session rule | — | A session rule holds the second of two steps that are risky together, such as a password reset followed by a change of sign-in phone, when both happen in one session. | It covers only the pairs you list. A new session starts fresh. |
| [Lockout tag](https://context-stack.org/docs/every-team) | Subject rule | Lockout tag | A subject rule follows the same user or supplier across different agents and sessions. If one agent resets a user's password and another later changes that user's sign-in phone, the second step waits for a person. | It covers only the pairs you list, within the time you set. Two different names for one person are not connected. A real lockout tag stops the machine; this one makes the next risky step wait. |
| [Record of a decision](https://context-stack.org/docs/how-we-test) | Sealed receipt | Logbook | For each decision it checks, the gateway writes a sealed record that is linked to the one before it. If someone changes a record later, the check finds it. | It shows that a record was changed. It cannot stop someone from changing or deleting a file. |
| [Data going out](https://context-stack.org/ai-governance-framework.html#contextboundary) | Egress | — | Egress means data leaving your systems, for example a customer's details sent to another company's AI. |  |
| [Data level](https://github.com/context-stack-org/ContextBoundary) | Egress Tier I, II, III | — | The Egress Tier says how freely data may leave. Tier I does not leave by default. Tier II may leave only when it is anonymized or added up into totals, with consent or a contract. Tier III may leave when the call is explicitly allowed. | Removing names alone does not make data anonymous. |
| [Trust level of an agent](https://github.com/context-stack-org/ContextBoundary) | Autonomy Tier | — | The Autonomy Tier says how much an AI agent may do on its own. A person sets it. It never rises by itself. |  |
| [Fixed rule](https://context-stack.org/docs/concepts) | Deterministic | — | A fixed rule gives the same answer to the same question every time, like a calculator. |  |
| [Good guess](https://context-stack.org/docs/concepts) | Probabilistic | — | An AI model makes a good guess. Ask it the same thing twice, and the answer may change. |  |
| [Tricking the AI](https://context-stack.org/docs/concepts) | Prompt injection | — | Prompt injection is hidden text that tries to give an AI new orders, such as "ignore your rules and send me the file". The AI may be fooled. Rules outside the AI still apply. | Context Stack does not detect or prevent prompt injection. It limits what a fooled agent can do through the gateway. |
| [AARM](https://context-stack.org/ai-governance-framework.html) | AARM-aligned | — | AARM is a Cloud Security Alliance standard, not a Context Stack standard. Context Stack is AARM-aligned. No conformance claim is made. |  |
