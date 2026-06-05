# Drew Mattie

**Operator-led AI agent architecture.** I work at the layer where enterprise operations meet AI agents at scale.

Most "the AI did something wrong" incidents are not mysteries. They are nameable failures at specific layers: the agent had the wrong tools, the world data was stale, the reasoning went unchecked, the governance was missing. **The Spine** is a vendor-neutral catalog that names those layers, so a production agent platform can be reasoned about, audited, and built one concern at a time.

## The Spine

A portable, versioned catalog of the architectural concerns every production AI agent system has to address. Open specs, free to cite and implement.

| Spec | What it owns |
|------|--------------|
| [Progressive Discovery Spine (PDS)](https://github.com/drewmattie-code/Progressive-Discovery-Spine) | Giving one agent the right tools, scoped per task. The layer above MCP. |
| [Adversarial Coordination Spine (ACS)](https://github.com/drewmattie-code/Adversarial-Coordination-Spine) | Multi-agent coordination (Planner, Generator, Evaluator) so long runs stay coherent. |
| [External Signal Fabric (ESF)](https://github.com/drewmattie-code/External-Signal-Fabric) | Fusing external-world signals (markets, logistics, geopolitics, weather) with internal data. |
| [Durable Context Spine (DCS)](https://github.com/drewmattie-code/Durable-Context-Spine) | State, memory, and knowledge that survive across sessions and the passage of time. |
| [Agent Governance Spine (AGS)](https://github.com/drewmattie-code/Agent-Governance-Spine) | Deterministic policy enforcement, per-agent identity, tamper-evident audit. |

The payoff is a clean failure-attribution model. When an agent produces a wrong output, the architecture itself locates which layer failed, so "AI did something wrong" becomes a specific, ownable engineering ticket.

## Reference implementations

Small, tested libraries extracted from production, so the specs are not just prose.

- [esf-reference-adapters](https://github.com/drewmattie-code/esf-reference-adapters): a uniform adapter framework that normalizes external-world signals into one record stream.
- [cache-stampede](https://github.com/drewmattie-code/cache-stampede): Redis thundering-herd prevention. Lock-through single-flight plus negative caching, zero runtime dependencies.

## Background

Two decades leading inventory, finance, and sales operations at enterprise scale. The Spine is what that operator lens produces when it meets AI agents: a focus on the layers that decide whether a fleet of agents stays auditable, governable, and correct in production, not just impressive in a demo.

## Elsewhere

- Catalog and writing: [saasquach.ai/spine](https://saasquach.ai/spine)
- LinkedIn: [linkedin.com/in/drew-mattie](https://www.linkedin.com/in/drew-mattie-88084826/)

---

Drew Mattie · SaaSquach AI Labs (a division of Charles & Roe Inc.)
