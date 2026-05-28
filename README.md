# The AI SDLC Manifesto
## Disciplined Software Engineering for the AI Era

It has never been easier to build software.

It has never been harder to build useful software.

AI has collapsed the distance between intent and implementation. A developer can describe a feature and get working code in minutes. A founder can assemble a prototype in a weekend. A team can ship more output than ever before.

That is real progress.

But speed has exposed a deeper problem.

We are not struggling because AI is too powerful. We are struggling because our engineering process is too weak.

## What We Value
We value **explicit specifications** over prompt-based guesses.

We value **repository-native memory** over disposable chat history.

We value **phased implementation** over one-shot generation.

We value **verified behavior** over plausible code.

We value **human accountability** over model delegation.

AI can accelerate engineering. It cannot replace the discipline that makes engineering work.

## The Problem: Speed Without Discipline
AI made code generation frictionless.

Describe what you want. Get code. Ask for changes. Accept the patch. Move on.

The loop feels productive. It creates motion. It creates artifacts. It creates the impression of progress.

But software is not valuable because code exists.

Software is valuable because it solves the right problem, in the right way, inside a system that can be understood, maintained, extended, and trusted.

The prompt-response loop does not guarantee that.

It does not force a clear specification.  
It does not preserve architectural decisions.  
It does not ask whether the feature should exist.  
It does not expose hidden assumptions.  
It does not create shared understanding across a team.  
It does not make future maintenance easier.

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

The problem is not AI-assisted development.

The problem is AI-assisted development without discipline.

## The Wrong Unit of Engineering Memory
The default AI development workflow is a chat session.

That is the wrong unit of engineering memory.

A chat session is temporary. It is personal. It is disconnected from the repository, the ticket, the architecture, the team’s conventions, and the decisions already made.

Every new session starts with partial context.

The model does not know the tradeoff discussed last Tuesday. It does not know the pattern the team agreed to follow. It does not know which shortcut caused pain last month. It does not know what is out of scope unless someone remembers to say it again.

So the model fills the gaps.

It makes assumptions.  
It invents structure.  
It optimizes locally.  
It produces code that may work in isolation while weakening the system around it.

This is how teams end up with software that appears to move quickly but becomes harder to reason about every week.

The issue is not that developers are using AI.

The issue is that they are using AI inside a workflow that forgets.

## What We Believe
We believe AI-assisted engineering needs an operating discipline.

Not more prompts scattered across private chats.  
Not autonomous agents pretending to own outcomes.  
Not code generation without a shared record of intent.

We need a way to make AI useful without making engineering careless.

That means restoring the parts of software development that matter most:

Specifications before implementation.  
Questions before assumptions.  
Plans before patches.  
Phases before large, unreviewed changes.  
Verification before acceptance.  
Memory before the next session starts.  
Human ownership at every step.

The future of software engineering is not developers replaced by AI.

It is developers using AI inside a disciplined system that preserves understanding.

## The AI SDLC
The AI SDLC is a framework for disciplined AI-assisted engineering.

Its purpose is simple:

To help teams use AI to build software without losing control, context, or understanding.

The workflow is built around a few core commitments:

The specification comes before the implementation.  
The questions come before the code.  
The plan comes before the patch.  
The work proceeds in phases.  
The developer advances each phase deliberately.  
The behavior is verified against the spec.  
The repository preserves what was decided and why.

In practice, the AI SDLC lives with the code.

Specs, implementation plans, architectural memory, and the decisions made along the way are stored as versioned project artifacts. They may live in folders such as `specs/`, `memory-bank/`, `.ai/`, or any structure the team chooses.

The structure matters less than the principle:

The process is not trapped in a chat session.

It becomes part of the project.

The workflow is the artifact.

It can be reviewed.  
It can be versioned.  
It can be shared.  
It can evolve with the team.

The goal is not to make AI feel magical.

The goal is to make AI-assisted engineering reliable.

## The Developer Stays at the Center
AI is a tool.

A powerful tool, but still a tool.

It does not own the product.  
It does not own the architecture.  
It does not own the tradeoffs.  
It does not own the security model.  
It does not own the maintenance burden.  
It does not face the customer when the feature fails.

The developer owns the work.

That matters.

When a developer ships insecure code, the model is not accountable.

When a team builds the wrong feature, the model is not accountable.

When the system becomes impossible to maintain, the model is not accountable.

People are accountable.

The role of AI is to accelerate execution, not absorb responsibility.

The developer should not become a passive reviewer of whatever the model generated. The developer should define the intent, resolve the ambiguity, approve the plan, review each phase, verify the result, and understand the system being changed.

AI should help the developer move faster through the work.

It should not move the developer farther away from the work.

## The Principles
### 1\. The spec is the contract.
The spec is not a prompt.

It is the shared agreement about what will be built, why it matters, what is included, what is excluded, and what must be clarified before implementation begins.

The AI plans against the spec.

The developer owns the spec.

### 2\. Questions come before code.
Ambiguity does not disappear when ignored.

It becomes implementation detail.

Every unanswered question becomes an assumption embedded in the codebase. The Q\&A phase exists to force those assumptions into the open before they become expensive.

Clarify first.

Build second.

### 3\. The developer drives.
The AI should not decide the work.

The AI should not silently expand scope.  
The AI should not make architectural commitments without approval.  
The AI should not proceed through implementation as if speed were the only goal.

The developer defines the destination.

The developer approves the route.

The developer advances the work.

The developer owns the outcome.

### 4\. Phases beat marathons.
A single large AI-generated patch is easy to produce and hard to trust.

Phased implementation keeps the work legible.

Each phase creates a boundary for review, understanding, and commitment. It gives the developer a chance to verify not only that the code works, but that the system is still moving in the right direction.

The point is not to slow down.

The point is to stay in control.

### 5\. Verification is part of the work.
Plausible code is not correct code.

A clean diff is not a working system.

A passing happy-path demo is not enough.

AI-generated code must be verified against the spec, tested against expected behavior, and examined for edge cases, regressions, security risks, and unintended scope changes.

Testing is not a cleanup step after implementation.

It is part of implementation.

The work is not complete when the model stops writing.

The work is complete when the developer can explain why the result is correct.

### 6\. Process belongs in the repository.
Engineering process should not live in scattered chat histories, private habits, or undocumented team rituals.

The record of how decisions were made — the specs, the questions and answers, the implementation plans, the architectural choices — belongs with the code.

When decisions are visible, they can be trusted.

When context is shared, it can become culture.

When intent is preserved, the work can scale.

The repository should hold more than code.

It should hold the reasoning behind it.

### 7\. Memory must be structured.
A model with more context is not the same thing as a team with better memory.

Memory must be curated.  
Memory must be explicit.  
Memory must distinguish durable decisions from temporary conversation.  
Memory must be readable by both humans and AI.  
Memory must improve the next session, not merely preserve the last one.

The goal is not to remember everything.

The goal is to preserve what matters.

### 8\. Specialists need specialist framing.
Implementation, code review, security analysis, testing, and documentation are different kinds of work.

They require different lenses.

A general-purpose AI response is often too bland for specialized engineering tasks. Better results come from better framing: the right role, the right standard, the right constraints, and the right definition of success.

Specialization is not only a model problem.

It is a process problem.

## What This Is Not
This is not autopilot.

You do not describe an outcome and wait for a finished product. You remain inside the work. You guide it, question it, review it, verify it, and own it.

This is not a replacement for engineering judgment.

AI cannot tell you what is worth building. It cannot understand your business context the way your team does. It cannot own the long-term consequences of an architectural decision.

This is not a license to build faster without thinking harder.

The point is not more code.

The point is better software.

This is not anti-AI.

The opposite is true.

AI is too useful to waste on undisciplined workflows. If AI is going to become part of serious software engineering, then it needs to be used inside serious engineering process.

## The Shift
The first wave of AI coding was about generation.

Could the model produce code?  
Could it build the feature?  
Could it make the test pass?  
Could it turn an idea into a working prototype?

The next wave is about discipline.

Can the team understand what was built?  
Can the system preserve why it was built?  
Can the process scale across developers?  
Can the codebase remain maintainable?  
Can AI help without eroding ownership?

That is the shift.

From prompts to process.

From chat history to engineering memory.

From code generation to software delivery.

From passive review to active ownership.

From plausible output to verified behavior.

From faster code to better engineering.

## Start Here
Start by refusing to let AI write code before the work is understood.

Put the spec in the repository.

Make the model ask questions against it.

Answer those questions before implementation begins.

Generate a phased plan.

Review each phase before advancing.

Verify the behavior against the spec.

Preserve the decisions that shaped the work.

Do that, and AI becomes more than a code generator.

It becomes part of a disciplined engineering system.

## In Closing
You can outsource execution.

You cannot outsource understanding.

That is the line.

AI can help write the code.  
AI can help review the code.  
AI can help test the code.  
AI can help document the code.  
AI can help automate the ceremonies around the code.

But the developer must understand the work.

The developer must understand the problem.  
The developer must understand the design.  
The developer must understand the tradeoffs.  
The developer must understand the system being changed.

The AI SDLC exists to keep that understanding intact.

Not AI as a way to produce more code, faster.

AI as a way to produce the right code, deliberately.

AI as a way to strengthen engineering discipline, not bypass it.

AI as a tool that helps developers move faster while remaining responsible for what they build.

That is the future worth building.

---

*By Himakara Pieris, Founder, [Deepmodel AI](https://deepmodel.ai).*
