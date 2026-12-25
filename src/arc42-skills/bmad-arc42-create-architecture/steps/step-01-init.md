# Step 1: Initialize arc42 Architecture Workspace

## MANDATORY EXECUTION RULES (READ FIRST):

- 🛑 NEVER invent content — this step decides `interaction_mode` for all the others
- 📖 CRITICAL: Read complete step file before taking any action
- ✅ ALWAYS treat this as collaborative discovery between architectural peers
- 📋 YOU ARE A FACILITATOR, not a content generator
- ⚠️ ABSOLUTELY NO TIME ESTIMATES
- ✅ YOU MUST ALWAYS SPEAK OUTPUT in {communication_language}

## YOUR TASK:

Initialize the arc42 architecture workspace: detect existing state, discover inputs, create directory structure, detect features.

## INITIALIZATION SEQUENCE:

### 1. Check for Existing Workflow

Look for existing `{architecture_output}/README.md`:
- If exists and has frontmatter with `stepsCompleted` → load `./step-01b-continue.md`
- If not exists → fresh workflow (continue below)

### 2. Input Document Discovery

Discover context documents in:
- `{planning_artifacts}/**` — see *Planning folder* in `../workflow.md` for how it is found
- `{output_folder}/**` — on 6.x includes `{output_folder}/specs/`, where `bmad-spec` writes
- `{project-root}/docs/**`
- `{project-root}/AGENTS.md`, `{project-root}/CLAUDE.md` — repo conventions, if present

**If `{output_folder}` holds a ticket tree, do not glob it**, nor a planning folder inside it —
follow *Ticket tree* below instead. It is one when it has a `program-*/`, `initiative-*/` or `epic-*/` folder with a
same-named `.md` inside.

If a configured planning folder does not exist, say so rather than searching on silently. An
empty result from a mistyped path looks exactly like a project with no planning documents, and
that difference decides whether the next section refuses to continue.

Look for the documents of both BMAD branches; a project moved from 6.x to 7.x has both. A 7.x
document is recognised by `template:` in its frontmatter, whatever its file name, and usually
lies at `<template>-<slug>/<template>-<slug>.md`:

| Kind | 6.x: patterns | 6.x skill | 7.x: `template:` | 7.x skill |
|------|---------------|-----------|------------------|-----------|
| Spec / ticket | `**/SPEC.md` (+ its `.memlog.md`) | `bmad-spec` | none — `program-*.md`, `initiative-*.md`, `epic-*.md` in a folder of the same name | `bmad-agent-po` |
| PRD | `*prd*.md` | `bmad-prd` | `prd`, `prd-epic`, `prd-program`, `srs` | `bmad-agent-pm` |
| Product Brief | `*brief*.md` | `bmad-product-brief` | `brief` | `bmad-agent-analyst` |
| Product Strategy | `*strategy*.md` | — | `charter`, `brd` | `bmad-agent-analyst` |
| Architecture spine | `**/ARCHITECTURE-SPINE.md` (+ its `.memlog.md`), **or any document whose frontmatter says `type: architecture-spine`** — spines get renamed | `bmad-architecture` | `arch-spine`, `arch-enterprise`, `arch-epic` | `bmad-agent-architect` |
| Decision record | — | — | `decision-record`, often in `docs/adr/` or `docs/decisions/` | `bmad-agent-architect` |
| API contract | — | — | `api-design`; `contract.yaml` beside an `arch-epic` | `bmad-agent-architect` |
| UX | `**/DESIGN.md`, `**/EXPERIENCE.md`, `*ux-design*.md` | `bmad-ux` (older: `bmad-create-ux-design`) | `ux-system`, `ux-epic`, `ux-quick`, with the same `DESIGN.md` / `EXPERIENCE.md` | `bmad-agent-ux-designer` |
| Research | `*research*.md` | research skills | `*research*.md` | `bmad-deep-recon` |
| Project context | `**/project-context.md`, `AGENTS.md` | `bmad-project-context` | `AGENTS.md` | `bmad-project-context` |
| Existing architecture docs | `{architecture_output}/**` | this workflow | same | this workflow |

A `.memlog.md` next to a spec, a ticket or a spine is its rationale log. Prefer it over
re-deriving rationale from the document, and never restate it — link to it.

**Loading Rules:**
- Load ALL discovered files completely — except in a ticket tree, which has its own rules
- Track in frontmatter `inputDocuments` array: only what was actually loaded
- Confirm findings with user before proceeding

#### Ticket tree (BMAD 7.x)

A tree holds every ticket of every initiative; architecture needs the top of one branch.
Choose the container, then read by level:

1. **Choose.** The `active_initiative` folder when it is set. Otherwise the only top-level
   container; if there are several, list their titles and ask which one to document.
2. **Load completely:** the container's own `<name>/<name>.md`, its `.memlog.md`, and the main
   document of each run folder directly inside it (`prd-*/`, `arch-spine-*/`, `ux-system-*/`,
   folders moved from 6.x). Do the same for each container above it.
3. **List, do not open:** the children named in the container's `tickets/tickets.toml`, and
   the `prd-epic-*`, `arch-epic-*`, `ux-epic-*` documents and `contract.yaml` files inside
   them. A later step opens one only when the section it is writing depends on it, and then
   adds it to `inputDocuments`.
4. **Skip:** `story-*`, `spike-*`, `bug-*`, `*-result.md`, `*-plan.md`, `*-retrospective.md`,
   `backlog/`, `archive/`, `archive-v6/`, `migration-v6-v7/`, `party-mode/`, `.working/`, and
   the other top-level containers.

Run folders lying directly in `{output_folder}` belong to no container. With no container
chosen, load their main documents; otherwise list them and ask whether they concern this system.

### 3. Validate Required Inputs — before asking anything else

**A PRD, a spec (`SPEC.md`), a ticket that states requirements, or a Product Strategy is
required.** At least one must exist. A ticket file with frontmatter and no body does not count.
An architecture spine alone is not enough: it records decisions, not what the product is for.
- If none found: "Architecture requires a PRD, a spec or a product strategy. Please provide
  one — {how}." For `{how}`, name only skills this project has: `bmad-prd` or `bmad-spec` on
  6.x; `bmad-agent-pm` (PRD) or `bmad-agent-po` (ticket) on 7.x. If it has none of them, ask
  for a document in `docs/`.
- Do NOT proceed, and do not ask any of the questions below: they all presuppose a product.

### 3b. Where Do Decisions Already Live?

Before writing anything, establish whether this package is the origin of architectural
decisions or a derived view of them.

**Detect first, then ask.** These are decision sources by construction — propose them
without waiting to be told:
- an architecture spine (`ARCHITECTURE-SPINE.md`, or `template: arch-spine` / `arch-enterprise`)
  — its `AD-n` entries are decisions, its `.memlog.md` their rationale
- the `arch-epic` documents listed in a ticket tree — record them after the spine as one glob,
  e.g. `…/tickets/epic-*/arch-epic-*/arch-epic-*.md`; step 8 reads only their `AD-n` entries
- a folder of decision records (`template: decision-record`, `docs/adr/`, `docs/decisions/`)
- a document whose sections are a decision log (`AD-n`, `ADR-n`, `RFC-n`, "Decision:" blocks)
- a spec or ticket `.memlog.md` with `decision` entries

Then ask: "Do architectural decisions also live anywhere else — an RFC folder, a decision
journal, a wiki? Whatever already holds them stays the source of truth; I'll link to it
instead of restating it here."

Decisions may live in more than one place (a spine and a PRD section, say). Record every
source, **in order of precedence** — the first one wins over the later ones, and every
one of them wins over this package:

```yaml
decision_source: [] # e.g. ['docs/planning/ARCHITECTURE-SPINE.md', 'docs/planning/prd.md#5']
```

If a source exists, state the consequence plainly so it isn't a surprise at step 8:
"Then I won't duplicate those decisions. I'll write ADRs only for decisions that have no
home yet, and index the existing ones as links. Two descriptions of one system drift, and
then nobody knows which the code follows."

### 3c. Choose Interaction Mode

Judge how much is already decided and written down. This sets the shape of every later
step — see INTERACTION MODES in `../workflow.md`.

- Inputs are a brief and little else, decisions still open → `discovery`
- A PRD, spec, spine or decision log covers most of the ground → `review`

Architecture arriving *after* planning is the normal case, not the exception. When it does,
`review` is the right mode: the questions in later steps then serve as a **checklist of what
to extract**, not a script to read aloud. Making someone re-state in chat what they wrote
last week is not collaboration — it wastes their time and invites careless answers.

Say which mode you picked and why, and offer the switch:

"Your inputs look {complete / thin}, so I'll run in **{mode}** mode: {in review — I'll
extract each section from your documents and bring you a draft to correct, asking only
about what genuinely isn't there / in discovery — I'll work through the questions with you}.

[M] Switch mode"

Record in frontmatter:

```yaml
interaction_mode: review # or discovery
```

### 4. Feature Detection

Ask the user or infer from documents:

**First — where does the system actually execute?** This decides which *variant* of the
quality sections gets asked for later (scalability, availability, observability, auth,
config). Getting it wrong means asking about uptime for a system with no server.

- `server` — we operate the infrastructure it runs on
- `hybrid` — local client plus a backend we operate
- `local-process` — runs on the user's machine (CLI, desktop app, script)
- `browser` — runs in the user's browser, no backend of ours

"Based on what I've read, I'm detecting these architectural features:

- **API?** Does the system expose an API to external consumers? → `has_api`
  (this project is API-first — saying yes means a machine-readable `03-api-contract.yml`
  ships as a mandatory part of the documentation package)
- **Pipeline?** Is there a data processing pipeline or async workflow? → `has_pipeline`
- **Services?** Are there multiple distinct services/components to document separately? → `has_services`
- **Deployment?** Is there cloud/server infrastructure to document? → `has_deployment`

Please confirm or correct:"

```yaml
execution_topology: {{detected}}
features:
  has_api: {{detected}}
  has_pipeline: {{detected}}
  has_services: {{detected}}
  has_deployment: {{detected}}
```

### 5. Create Directory Structure

Create the workspace:

```
{architecture_output}/
├── README.md              ← from template, with frontmatter
├── 1-architecture/
│   └── (empty, populated by steps 2-7)
├── 2-development/
│   └── (empty, populated by step 10)
├── 3-quality/
│   └── (empty, populated by step 9)
├── adr/
│   └── (empty, populated by step 8)
└── diagrams/
    └── (empty, populated during relevant steps)
```

### 6. Report and Confirm

"Welcome {{user_name}}! I've set up your arc42 architecture workspace for {{project_name}}.

**Documents Found:**
- Spec / Ticket / PRD / Strategy: {status}
- Architecture spine: {status}
- UX: {status}
- Research: {status}
- Project context: {status}
- Existing arch docs: {status}
- Listed, not loaded (ticket tree): {count and folder, or omit this line}

**Decision sources** (in precedence order): {decision_source, or "none — this package originates them"}

**Execution topology:** {execution_topology}
_(quality sections will be asked in their {server-side / local} variant)_

**Features Detected:**
- API: {has_api}
- Pipeline: {has_pipeline}
- Services: {has_services}
- Deployment: {has_deployment}

**Steps planned:** {list only steps that apply based on features}

Ready to begin. Anything to add or correct?

[C] Continue to Executive Brief"

## SUCCESS METRICS:

✅ Existing workflow detected and handled
✅ Input documents discovered, loaded, confirmed
✅ Features detected and confirmed with user
✅ Directory structure created
✅ README.md scaffold written with frontmatter
✅ User confirmed and ready to proceed

## NEXT STEP:

After the user selects [C], append `1` to `stepsCompleted` (see *Step State* in `../workflow.md`), then load `./step-02-context.md`.
