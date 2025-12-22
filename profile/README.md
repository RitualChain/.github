## RitualChain | Builder’s Grimoire for Intelligent On-Chain Systems

`RitualChain` is the official home for AI-native smart contract patterns, data-connected workflows, and time-orchestrated on-chain automation on the Ritual Network. Inside this org you’ll find the following and so much more:
- Practical, modular, starter kits with troubleshooting guides and workflows
- Example contracts (“spells”)
- DevRel demos + office hours code examples and workshops
- Patterns for LLM inference, HTTP calls, async flows, JSON parsing, signature verification, and scheduled rituals.

> _If you’re here, you’re already a builder-mage and these repositories are your spellbooks._

---

### HTTP Calls: Our Data Conduit Spell

Bring any external data on-chain with zero middleware, no servers, no oracles.
Your smart contract becomes a universal integrator.

```mermaid
flowchart LR
    SC[Smart Contract]
    TEE[TEE Executor]
    API[External API]

    SC -- call --> TEE
    TEE -- request --> API
    API -- response --> TEE
    TEE -- attested result --> SC
```

On-chain logic now has access to real-world data — _instantly_.

> One line of Solidity. Infinite data. No extra lift.

---

### Scheduled Transactions: Ritual's Native Automation

Set your contract to execute every N blocks, hours, or days — without running a keeper or server.
Build systems that move on their own.

```mermaid
graph LR
    A[User registers schedule]
    A --> B[Scheduler]
    B -->|every N blocks| C[Contract]
    C --> D[Performs Ritual Logic]
    D --> E[Emits Events]
    E --> F[Triggers Next Step]
```

Your code becomes self-animating.

> _Not just smart contracts — living automata._

---

### Composing the Arcana: Data + AI + Time

Combine `HTTP Calls` + `AI Inference` + `Schedules` to build autonomous, self-updating, self-triggering applications.

```mermaid
graph TD
    A[Scheduled Trigger]
    A --> B[Smart Contract Core]

    B -->|HTTP Call | C[TEE Executor]
    C -->|JQ Parsing | D[Structured Data]

    D -->|LLM / ONNX | E[Inference Engine]

    E -->|State Update + Schedule | F[Ritual Logic]
    F --> G[Next Scheduled Ritual]
```

> _This is how you build systems that feel impossible on traditional chains._

---

### What Lives in This Organization?
- **Starter Kits** for AI agents, oracles, scheduled workflows
- **Reference Implementations** for every Ritual precompile
- **Full DevRel Demos** used in workshops & office hours
- **Design Patterns** for async execution + cross-primitive composition
- Solidity + TypeScript examples for the Ritual SDK

> _Everything is engineered to get you from idea → deployed intelligent application in minutes._

---

**Additional Resources**: [links.ritual.tools](https://links.ritual.tools)
