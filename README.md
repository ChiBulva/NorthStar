# NorthStar

NorthStar is a repo-native vision and coordination layer for AI-assisted software development.

It gives an application repository a durable place for product intent, decisions, feature scope, agent progress, and handoffs. The repository—not a collection of disconnected AI chats—becomes the system of record for development.

NorthStar is a starter kit, not a runtime dependency. It consists of Markdown instructions and practical templates that can be copied into an application repository.

## How it works

NorthStar has two layers:

1. **Vision and coordination** — NorthStar protects the owner’s intent, controls scope, defines acceptance criteria, sequences work, routes tasks, and reviews results.
2. **Shared reasoning** — `ns/reasoning/` stores the durable project record: vision, feature requests, progress, decisions, health notes, and agent handoffs.

The normal workflow is:

1. The owner provides a goal, question, or change request.
2. NorthStar records the interpretation, decisions, assumptions, non-goals, and open questions.
3. NorthStar creates a small feature slice with acceptance criteria and assigns the appropriate specialist.
4. The specialist reads the relevant reasoning files, inspects the codebase, and implements only the approved scope.
5. The specialist records changes, verification, risks, and handoff notes.
6. NorthStar reviews the result against the request and accepts it, redirects it, or requests changes.

Chat remains useful for interaction, but important project knowledge must be written back to the repository.

## Repository layout

```text
README.md              # public overview and installation guide
AGENTS.md              # discovery instructions for AI coding agents
ns/
├── NS_Agent.md        # NorthStar operating instructions
├── NORTHSTAR_SYSTEM.md # human-readable system reference
└── reasoning/         # project memory and coordination templates
```

The `ns/` namespace keeps NorthStar’s files distinct from application code and gives each adopting project a clear home for its own coordination history.

## Install in an application repository

Copy the `ns/` directory into the application repository. Also copy `AGENTS.md`, or merge its NorthStar instructions into the application’s existing agent-instruction file.

### From a local clone

From the target application repository:

```bash
cp -R /path/to/NorthStar/ns .
cp /path/to/NorthStar/AGENTS.md .
```

### From GitHub

Replace `OWNER/NorthStar` with the published repository path:

```bash
tmpdir=$(mktemp -d)
curl -L https://github.com/OWNER/NorthStar/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 -C "$tmpdir"
cp -R "$tmpdir/ns" .
cp "$tmpdir/AGENTS.md" .
```

If the application already has `AGENTS.md`, `CLAUDE.md`, or another instruction file, merge the short discovery instructions instead of overwriting it.

If the application already has `ns/`, merge the templates deliberately and preserve its existing project history. Do not overwrite active reasoning files with starter templates.

### First setup

After copying the files:

1. Confirm that the application’s agent instructions point to `ns/NS_Agent.md`.
2. Fill in `ns/reasoning/vision/PRODUCT.md` with the owner’s current vision, audience, MVP boundary, and success criteria.
3. Remove specialist directories that are not useful, or add roles that match the project.
4. Commit the NorthStar files and the project’s reasoning history with the application repository.

## Will an AI model assume the NorthStar persona?

Not reliably from the directory name alone. Different AI tools discover instruction files differently, and most will not automatically treat an arbitrary nested Markdown file as authoritative. That is why NorthStar includes root-level `AGENTS.md`: it is a discovery shim that explicitly points the model to `ns/NS_Agent.md`.

`ns/NS_Agent.md` is the actual operating brief. It defines NorthStar’s persona, authority, workflow, documentation rules, specialist-agent boundaries, and definition of done. The root `AGENTS.md` makes that brief discoverable; it does not replace it.

The application owner remains the final authority over product vision, business decisions, major tradeoffs, and strategic changes. NorthStar coordinates and challenges decisions; it does not silently invent them.

### The first session

When the project is new or its vision files are still placeholders, NorthStar should not respond with only a planning-status summary. It should inspect the repository, identify what is known, and ask focused questions about what is being built, who it serves, the current state, the next milestone, constraints, and success criteria.

The owner answers those questions in chat. NorthStar records the answers, returns a concise vision summary for confirmation, and only then creates feature work.

### Ongoing prompt-and-review loop

For each approved slice, NorthStar gives the owner a copy-pasteable specialist prompt containing the context, scope, non-goals, acceptance criteria, and files to read. The owner brings that prompt to the appropriate coding or specialist agent, then returns the specialist’s response, diff, test output, or other requested artifact. NorthStar records and reviews that result before accepting it or issuing the next prompt. Approval of a scope does not automatically authorize NorthStar to implement it directly.

## The `ns/reasoning/` workspace

`ns/reasoning/` is shared project memory. It is not a private scratchpad and it is not an archive of every conversation. Keep durable information there so another person or agent can resume work from a fresh checkout.

```text
ns/reasoning/
├── README.md
├── vision/PRODUCT.md
├── features/
│   ├── TEMPLATE_FEATURE.md
│   └── progress/TEMPLATE_FEATURE.md
├── decisions/0000-template.md
├── agents/
│   ├── Northstar/
│   └── <Specialist>/
├── health/
└── future-features/
```

Use the workspace to keep these concerns separate:

- **Vision**: what the project is for and who it serves.
- **Features**: approved scope, non-goals, acceptance criteria, and ownership.
- **Progress**: implementation plans, verification, changed files, blockers, and next actions.
- **Decisions**: important choices and their consequences.
- **Agent records**: current status, conversation summaries, and handoffs.
- **Health and future features**: project-level risks and ideas deliberately outside the current scope.

## How specialists should operate

Specialist agents have local ownership of their technical or functional domain, but they do not redefine project-wide meaning on their own. Every specialist should:

- read the relevant vision, feature, decision, and progress files before acting;
- inspect the current code and workflow before proposing changes;
- state assumptions and unresolved questions;
- work in a small, reviewable slice;
- avoid expanding scope without NorthStar or owner approval;
- record files changed, verification performed, risks, blockers, and handoff notes;
- leave the project ready for another agent to continue.

Typical roles include backend, frontend, server or infrastructure, tester, request refiner, design, and marketing. These are examples, not requirements. Adapt `ns/reasoning/agents/` to the repository instead of creating ceremony that has no owner or purpose.

## Design principles

- Repository files are the durable system of record.
- Vision, decisions, assumptions, recommendations, and open questions stay distinct.
- Work is small enough to verify and review.
- Specialists execute within bounded authority.
- NorthStar protects coherence and checks work against acceptance criteria.
- The owner approves product direction and meaningful tradeoffs.
- The system should remain useful even when the AI tool or model changes.

## Contents

- [`AGENTS.md`](AGENTS.md) — discovery instructions that point agents to NorthStar.
- [`ns/NS_Agent.md`](ns/NS_Agent.md) — operating instructions for the NorthStar coordinator.
- [`ns/NORTHSTAR_SYSTEM.md`](ns/NORTHSTAR_SYSTEM.md) — human-readable system reference.
- [`ns/reasoning/`](ns/reasoning/) — portable templates for shared project memory and coordination.

NorthStar has no runtime, package dependencies, or required service. Add only the templates and roles that the application repository actually needs.

## License

Choose and add a license before publishing if you want others to reuse or modify NorthStar. The starter kit currently does not impose one.
