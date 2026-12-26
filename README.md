<div align="center">

# SWE AI Fleet

**Memory and governed execution for operational AI systems.**

The kernel restores the exact memory. The runtime governs the action.<br/>
Specialized agents react to real events, not prompts.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

[underpassai.com](https://underpassai.com)

</div>

> [!NOTE]
> **This repository marks where Underpass AI started.** It is a record, not a
> product. The products that came out of it are these four; everything below them
> describes the original system as it was.

| Plane | Today | What it does |
|:--|:--|:--|
| **Memory** | [KMP](https://github.com/underpass-ai/kmp) | Local-first agent memory that preserves what happened, when and why |
| **Coordination** | [MADE](https://github.com/underpass-ai/made) | Durable procedures for agents and people |
| **Execution** | [AXLR](https://github.com/underpass-ai/AXLR) | Runs the agent's model loop and tools under a policy and a budget |
| **Bots** | [AXLR Bots](https://github.com/underpass-ai/axlr-bots) | Persistent, governed bots on your own hosts |

---

# The original system

### A real incident recovery, as it ran in our cluster

<img src="docs/ceremony-flow.svg" width="100%" alt="Multi-agent ceremony — animated sequence diagram"/>

> *This is not a concept diagram. It was E2E test 13 — a real ceremony that
> ran on every `helm test`. 5 agents, 14 tool invocations, 10 NATS events,
> 6 artifacts. The tools and the events were real.*

---

## What it was

SWE AI Fleet was **not** an incident bot, nor an AIOps assistant. It was a
platform with two planes:

| Plane | Repository | What it does |
|-------|-----------|--------------|
| **Memory** | Rehydration Kernel, later [KMP](https://github.com/underpass-ai/kmp) | Restored exactly the context an agent needs — runbooks, past incidents, decisions, code history — from a knowledge graph with explanatory relationships |
| **Execution** | Underpass Runtime, succeeded by [AXLR](https://github.com/underpass-ai/AXLR) | Governed tool execution in isolated workspaces — 99 tools, policy enforcement, telemetry, adaptive recommendations |

Together they supported any operational workflow that needs **exact memory plus governed action**:

- Incident recovery
- Deploy verification
- Config remediation
- Runbook execution
- Queue or database recovery
- Infrastructure stabilization

The incident demo was the first proof point.

## How it worked

```
Observability alert fires
    |
    v
Diagnostic agent classifies the incident
    |
    v
Rehydration agent restores surgical context from the knowledge graph
    |
    v
Repair agent executes governed tools in an isolated workspace
    |
    v
Verification agent runs tests and validation
    |
    v
Evidence recorded, policies improve, next incident handled better
```

Each agent is a specialist. Each agent only activates when its event fires.
No polling. No central orchestrator. No sprawling prompts.

<details>
<summary><b>Adaptive tool selection</b></summary>

<br/>

The runtime scores tools using a 4-tier algorithm stack that learns from
execution outcomes:

| Data maturity | Algorithm | Behavior |
|--------------|-----------|----------|
| Cold start | Heuristic | Risk, cost, task-hint scoring |
| 50+ samples | Thompson Sampling | Beta-distribution explore/exploit |
| 100+ samples | **Neural Thompson Sampling** | MLP with weight perturbation |

Every recommendation is auditable: `algorithm_id`, `decision_source`, and
`recommendation_id` in every response.

```mermaid
graph LR
    A[Invocation] -->|outcome| B[Telemetry]
    B -->|aggregate| C[Tool Learning Pipeline]
    C -->|policies| D[Valkey]
    D -->|read| E[Recommendation Engine]
    E -->|ranked tools| F[Next Invocation]
    F -->|outcome| B

    style A fill:#238636,stroke:#3fb950,color:#fff
    style C fill:#1f6feb,stroke:#388bfd,color:#fff
    style E fill:#8b5cf6,stroke:#a78bfa,color:#fff
```

</details>

<details>
<summary><b>Surgical context, not token dumps</b></summary>

<br/>

The Rehydration Kernel (now [KMP](https://github.com/underpass-ai/kmp))
traverses a knowledge graph and delivers **only what the agent needs** for
its specific role. Typed explanatory relationships preserve *why* each piece
of context exists.

```
432 LLM-as-judge evaluations:

  Explanatory context (kernel):  72% task recovery
  Structural context (edges):     3% task recovery
  Mixed (both):                  92% task recovery
```

A 7B model with 394 tokens of surgical context outperforms a frontier model
drowning in 6,000 tokens of noise.

</details>

## Status then

The core infrastructure was deployed and validated:

- **15 runtime E2E tests** + **4 kernel E2E tests** via `helm test`
- Full mTLS across all transports
- Closed learning loop: telemetry → Thompson Sampling → NeuralTS
- K8s workspace backend with runner pods (6 profiles: base → toolchains → fat)
- Incident demo running end-to-end: alert → rehydrate → patch → test → validate

<details>
<summary>What had shipped and what was planned</summary>

<br/>

**Shipped** (public, tested, deployed):
- Governed tool execution with 99 tools across 23 families
- 4-tier adaptive recommendation engine (Heuristic → Thompson → NeuralTS)
- Auditable evidence plane (every recommendation traceable)
- Context rehydration with explanatory graph relationships
- Full mTLS, Helm charts, CI/CD automation

**Planned then:**
- Incident packs: event-driven scenarios with preflight + oracle verification
- Agent coordination protocols (diagnostic → repair → verify → comms)
- Multi-workflow support beyond incidents
- Context-dependent model routing (local vs frontier)

</details>

---

## Legal

Copyright © 2026 Tirso García Ibáñez.

This repository is part of the Underpass AI project.
Licensed under the Apache License, Version 2.0, unless stated otherwise.

Original author: [Tirso García Ibáñez](https://github.com/tgarciai) · [LinkedIn](https://www.linkedin.com/in/tirsogarcia/) · [Underpass AI](https://github.com/underpass-ai)
