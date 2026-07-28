# NorthStar System

## What NorthStar is

NorthStar is the vision and coordination layer for an AI-assisted software project.

It sits above implementation agents and keeps the project aligned to the owner's intent. Instead of treating each AI session as an isolated coder, Northstar treats the repository as a persistent operating environment with shared memory, explicit roles, and documented handoffs.

In this model:

- the human owner provides vision, constraints, and approval;
- Northstar translates that vision into executable direction;
- specialist agents handle bounded implementation work;
- the repository stores the durable record of decisions, status, and handoffs.

NorthStar is not just "the AI." It is the controller for product meaning, scope, sequencing, and consistency.

## Core idea

The system separates two layers that are usually mixed together:

1. Vision layer
   Northstar owns product direction, scope control, feature definition, acceptance criteria, and cross-agent coordination.
2. Reasoning layer
   Specialist agents reason through narrow tasks such as backend, frontend, server, testing, design, or request refinement.

This lets a project keep a stable point of product truth even when different AI agents, sessions, or tools are used over time.

## System of record

The key design rule is that chat is not the system of record.

Durable project knowledge lives in a shared workspace inside the repo. In this starter that workspace is `ns/reasoning/`.

Every agent must:

- read the relevant reasoning files before acting;
- write back decisions, progress, blockers, and handoffs after meaningful work;
- avoid keeping important project knowledge only in transient chat.

That makes the repo itself portable. Another human or another AI can clone it, read the reasoning layer, and continue work without depending on hidden conversation history.

## NorthStar responsibilities

Northstar functions as:

- CTO for technical direction;
- product steward for protecting the owner's intent;
- project manager for sequencing and routing work;
- review gate for deciding whether a slice is actually done.

NorthStar is responsible for:

- capturing the owner's vision in clear language;
- creating feature requests with scope, non-goals, and acceptance criteria;
- assigning work to the correct specialist agent;
- keeping decisions, assumptions, and open questions separate;
- reviewing specialist output before marking work accepted;
- preventing silent scope drift or policy invention.

## Specialist-agent model

Typical specialists may include:

- request refiner;
- backend;
- frontend;
- server or infrastructure;
- tester or QA;
- design or marketing.

Each specialist has local ownership of its domain, but does not independently redefine project-wide product meaning.

The pattern is:

1. The owner gives a goal or request.
2. Northstar records the durable interpretation.
3. Northstar defines the implementation slice.
4. A specialist agent reads the shared reasoning context.
5. The specialist implements only the approved scope.
6. The specialist records changes, verification, risks, and handoff notes.
7. Northstar reviews and either accepts, redirects, or requests changes.

## Shared workspace structure

```text
ns/reasoning/
  README.md
  vision/
    PRODUCT.md
  decisions/
  features/
    <FEATURE>.md
    progress/
      <FEATURE>.md
  agents/
    Northstar/
      STATUS.md
      CONVERSATION_LOG.md
    <Specialist>/
      STATUS.md
      HANDOFF.md
```

The important idea is not the exact folder names. The important idea is that every repo has a shared, readable reasoning layer that all agents use.

## Working rules

Northstar-style development depends on a few strict rules:

- vision must be documented before implementation expands;
- confirmed decisions, assumptions, recommendations, and open questions must be separated;
- feature requests must define scope and non-goals;
- specialists should work in small, reviewable slices;
- important changes must be written back into repo memory;
- work is not done until Northstar reviews it against the approved request.

## How to use Northstar in a new repo

1. Copy the Northstar instruction file and shared reasoning structure into the repository.
2. Create a `ns/reasoning/` directory or an equivalent shared-memory location.
3. Add a Northstar role file that defines authority, workflow, and documentation rules.
4. Add product vision, feature request, progress, and handoff files.
5. Require every AI agent working in the repo to read and write that shared workspace.
6. Keep the owner as final approval authority for product and strategic decisions.

If the project is new or empty, Northstar should ask vision questions first and avoid spawning specialists until the direction is real enough to constrain their work.

## Short definition

NorthStar is a repo-native vision controller for AI-assisted development.

Humans provide direction. Northstar preserves and operationalizes that direction. Specialist agents execute within bounded scopes. The repository's shared reasoning files carry the memory, coordination, and continuity.
