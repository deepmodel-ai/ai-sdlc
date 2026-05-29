# AI SDLC in Practice

The prompt-response loop skips structure. The AI SDLC builds it back in.

New requirements enter a structured process. The developer drives every phase forward through explicit control points. The AI executes within each phase and stops.

![AI SDLC Phase Arc](assets/phase-arc.drawio.svg)

## The five phases

**Specify.** The developer describes the work. The AI drafts a structured spec, surfaces ambiguity, and asks the questions that must be answered before any code is written. The developer answers them.

**Plan.** The AI reads the answered spec and generates a phased implementation plan. The developer reviews and edits it before building begins.

**Build.** The AI implements the next phase, stops, and reports. The developer reviews the output and commits approved changes. This repeats until all phases are complete. Each developer commit is a gate.

**Validate.** An automated quality gate checks the implementation against the spec, examines security, and verifies coverage. If it fails, the work returns to Build. If it passes, the AI drafts the pull request body. The developer reviews and requests changes.

**Ship.** The developer merges the pull request. The AI tags the release and publishes. The developer confirms.


## The verification surfaces

| Surface | Type | Who acts |
|---|---|---|
| Spec approved | Human gate | Developer |
| Plan approved | Human gate | Developer |
| Phase commit | Per-phase human gate | Developer (once per Build phase) |
| Quality gate | Automated | AI — spec · security · coverage |
| PR approved | Human gate | Developer |

Four of the five verification surfaces require the developer to act. The quality gate is the only one that runs automatically — and it can only return the work to Build, never advance it.


## The responsibility split

| Phase | Developer | AI |
|---|---|---|
| Specify | Describes work, answers Q&A | Drafts spec from description |
| Plan | Reviews and edits the plan | Generates phased task list |
| Build | Reviews and commits each phase ↻ | Implements, stops and reports |
| Validate | Reviews PR, requests changes | Drafts PR body from commits |
| Ship | Merges PR, confirms publish | Tags release, publishes |

The model does not merge. It does not advance the workflow. It does not decide when the work is done.


## The repository as memory

Each phase leaves a record in the repository: the spec, the plan, the commits, the pull request, the release. By the time the work is done, the repository holds not just the code but the reasoning behind it. A new team member — or a new AI session — can reconstruct the context from the repository alone.


*[The Manifesto](MANIFESTO.md) — the principles behind this workflow.*  
*[The draw.io source](assets/phase-arc.drawio) — the editable diagram.*
