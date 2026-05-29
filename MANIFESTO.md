# The AI SDLC Manifesto

## Disciplined Software Engineering for the AI Era

It has never been easier to build software.

It has never been harder to build useful software.

AI has collapsed the distance between intent and implementation. A developer can describe a feature and get working code in minutes. A founder can assemble a prototype in a weekend. A team can ship more output than ever before.

That is real progress.

But speed has exposed a deeper problem.

## The Problem: Speed Without Discipline

AI made code generation frictionless.

Describe what you want. Get code. Ask for changes. Accept the patch. Move on.

The loop feels productive. It creates motion. It creates artifacts. It creates the impression of progress.

But software is not valuable because code exists.

Software is valuable because it solves the right problem, in the right way, inside a system that can be understood, maintained, extended, and trusted.

The prompt-response loop does not guarantee that.

It does not ask whether the feature should exist.  
It does not expose assumptions.  
It does not preserve architectural decisions.  
It does not improve your understanding of the problem.  
It does not consider future maintenance.

It produces code.

And code without understanding becomes debt.

AI-driven debt accumulates at machine speed.

We called it vibe coding. At first, we meant it as a compliment. It captured the feeling of moving fast, staying loose, and letting the model carry more of the implementation burden.

But vibe coding has a ceiling.

It works until the system matters.  
It works until a second developer joins.  
It works until the feature touches real users.  
It works until the architecture bends under accumulated shortcuts.  
It works until nobody remembers why the code looks the way it does.

Then the speed turns against you.

You have more features than clarity.  
More code than comprehension.  
More velocity than direction.

The problem is not AI-written code.

The problem is AI-written code without discipline.

## The AI SDLC

The AI SDLC is a framework for disciplined AI-native engineering.

Its purpose is to help teams use AI to build software without losing control, context, or understanding.

The framework introduces structure where the prompt-response loop skips it. The work begins with a specification — not a prompt, but a document that defines scope, excludes what is out of scope, and surfaces the questions that must be answered before any code is written. The AI asks those questions. The developer answers them. Only then does the AI generate a plan — broken into phases, each reviewed before the next begins. The result is not just code. It is code with a record of intent behind it.

The goal is not to make AI feel magical.

The goal is to make AI-native engineering reliable.

It is built on seven principles:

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

## The Developer Stays at the Center

AI is a tool. A powerful one, but still a tool.

It does not own the product, the architecture, the tradeoffs, or the maintenance burden. It does not face the customer when the feature fails.

The developer owns the work. That ownership is not a burden imposed by the absence of better AI. It is the source of the judgment that makes software worth building. The model does not understand the business. It does not carry the context of a thousand prior decisions. It does not feel the cost of the maintenance it creates.

The developer does.

The role of AI is to accelerate execution, not absorb understanding.

AI should help the developer move faster through the work.

It should not move the developer farther away from the work.

## The Shift

The first wave of AI coding was about generation. Could the model produce code? Could it build the feature? Could it turn an idea into a working prototype?

Now it is about discipline. Can the team understand what was built? Can the process scale? Can AI help without eroding ownership?

That is the shift.

From prompts to process.

From chat history to engineering memory.

From plausible output to verified behavior.

From code generation to software delivery.

From faster code to better engineering.

You can outsource execution.

You cannot outsource understanding.

That is the line.

AI can help write the code.  
AI can help review the code.  
AI can help test the code.  
AI can help document the code.  
AI can help automate the ceremonies around the code.

But the developer must understand the work.

The AI SDLC exists to keep that understanding intact.

Not AI as a way to produce more code, faster.

AI as a way to produce the right code, deliberately.

The tools changed. The job didn't.

---

*Originally authored by Himakara Pieris, [deepmodel.ai](https://deepmodel.ai). Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).*
