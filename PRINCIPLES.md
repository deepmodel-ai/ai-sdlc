# The AI SDLC Principles

Eight principles for disciplined AI-assisted engineering.

---

**1. The spec is the contract.**
The spec is not a prompt. It is the shared agreement about what will be built, why it matters, what is included, what is excluded, and what must be clarified before implementation begins. The AI plans against the spec. The developer owns the spec.

**2. Questions come before code.**
Ambiguity does not disappear when ignored. It becomes implementation detail. Every unanswered question becomes an assumption embedded in the codebase. Clarify first. Build second.

**3. The developer drives.**
The AI should not decide the work, silently expand scope, make architectural commitments without approval, or proceed as if speed were the only goal. The developer defines the destination, approves the route, advances the work, and owns the outcome.

**4. Phases beat marathons.**
A single large AI-generated patch is easy to produce and hard to trust. Phased implementation keeps the work legible. Each phase creates a boundary for review, understanding, and commitment. The point is not to slow down. The point is to stay in control.

**5. Verification is part of the work.**
Plausible code is not correct code. AI-generated code must be verified against the spec, tested against expected behavior, and examined for edge cases, regressions, security risks, and unintended scope changes. The work is complete when the developer can explain why the result is correct.

**6. Process belongs in the repository.**
The record of how decisions were made — the specs, the questions and answers, the implementation plans, the architectural choices — belongs with the code. When decisions are visible, they can be trusted. When context is shared, it can become culture. When intent is preserved, the work can scale.

**7. Memory must be structured.**
A model with more context is not the same thing as a team with better memory. Memory must be curated, explicit, and readable by both humans and AI. It must distinguish durable decisions from temporary conversation. The goal is not to remember everything. The goal is to preserve what matters.

**8. Specialists need specialist framing.**
Implementation, code review, security analysis, testing, and documentation are different kinds of work. They require different lenses. Better results come from better framing: the right role, the right standard, the right constraints, and the right definition of success.

---

*From [The AI SDLC Manifesto](./README.md) — published by [Deepmodel AI](https://deepmodel.ai) under CC BY 4.0.*
