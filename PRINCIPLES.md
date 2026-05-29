# The AI SDLC Principles

Seven principles for disciplined AI-native engineering.

---

**1. The developer is responsible.**
AI does not own the outcome. The developer does. When the code ships with a security flaw, the model is not accountable. When the feature is wrong, the model is not accountable. When the system becomes unmaintainable, the model is not accountable. Responsibility cannot be delegated to a tool — and that is not a limitation. It is what makes engineering a profession.

**2. The spec is the contract.**
The spec is not a prompt. It is the shared agreement about what will be built, why it matters, what is included, what is excluded, and what must be clarified before implementation begins. The AI plans against the spec. The developer owns the spec.

**3. Questions are answered in the spec, not in an agent chat.**
Ambiguity does not disappear when ignored. It becomes implementation detail. Every unanswered question becomes an assumption embedded in the codebase. The spec is where those questions get forced into the open — before implementation begins, and whenever new ones surface during it.

**4. Phases beat marathons.**
One-shot generation is easy to produce and hard to trust. Phased implementation keeps the work legible. Each phase creates a boundary for review, understanding, and commitment. The point is not to slow down. The point is to stay in control.

**5. Verification is part of the work.**
Plausible code is not correct code. AI-generated code must be verified against the spec, tested against expected behavior, and examined for edge cases, regressions, security risks, and unintended scope changes. The work is complete when the developer can explain why the result is correct.

**6. Shared context stays in the repo.**
A model with more context is not the same thing as a team with better memory. Specs, decisions, implementation plans, and architectural choices belong with the code — curated, explicit, and readable by both humans and AI. The goal is not to remember everything. The goal is to preserve what matters.

**7. Workflow is centrally managed.**
The prompts, rules, and patterns that guide AI-native development should not be scattered across individual repos or private chat histories. When the workflow is managed centrally, it can be versioned, audited, and improved. Teams can customize it. The process becomes infrastructure, not tribal knowledge.

---

*From [The AI SDLC Manifesto](MANIFESTO.md) — published by [Deepmodel AI](https://deepmodel.ai) under CC BY 4.0.*
