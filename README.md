# bmad-method-arc42

> arc42 architecture documentation generator for [BMAD](https://github.com/bmad-code-org/BMAD-METHOD) —
> a Claude Code skill that turns your PRD, spec and decisions into a multi-file docs-as-code
> package with ADRs, C4 diagrams and an arc42 section map.

BMAD itself records architecture as a compact spine of decisions. This module writes a
**documentation structure** following the [arc42](https://arc42.org/) template, combined with
the [4+1 View Model](https://en.wikipedia.org/wiki/4%2B1_architectural_view_model) and
[C4 Model](https://c4model.com/) diagram conventions — one file per concern, so each document
has one reason to change.

## Quick start

You need Node 22+, [uv](https://docs.astral.sh/uv/) and Claude Code. In your project folder:

```bash
npx bmad-method@7 install -m method,rrralf/bmad-method-arc42/src/arc42-skills#v0.4.0 -t claude-code -y
```

Then open Claude Code in that folder and say:

```
bmad setup
```

It asks where to store the architecture documentation. After that, run the workflow:

```
/bmad-arc42-create-architecture
```

It needs a PRD, a spec or a ticket with requirements to start from.

**Which version do I have?** If `_bmad/_config/manifest.yaml` exists, the project is on
BMAD 6.x: use [BMAD 6.12](#bmad-612). Otherwise the command above is the right one. The same
release, `v0.4.0`, serves both.

**No BMAD in your project?** The module also installs as a plain Claude Code plugin — see
[As a Claude Code plugin](#as-a-claude-code-plugin).

## What it generates

```
docs/architecture/
├── README.md                    ← arc42 mapping, decision index, navigation
├── 1-architecture/
│   ├── 01-executive-brief.md    ← §1,3,4: context, goals, solution strategy
│   ├── 02-constraints-nfr.md    ← §2: NFRs, constraints
│   ├── 03-api-contract.yml      ← §6: OpenAPI contract (mandatory if the system has an API)
│   ├── 04-building-blocks.md    ← §5: building blocks, contracts, domain model
│   ├── 04-pipeline.md           ← §6: pipeline (if applicable)
│   ├── 05-services/             ← §6: per-service docs (if applicable)
│   ├── 06-deployment.md         ← §7: deployment view (if applicable)
│   └── 07-security.md           ← §8: cross-cutting concerns
├── 2-development/
│   ├── packages.md              ← workspace structure
│   └── patterns.md              ← conventions
├── 3-quality/
│   └── qa-strategy.md           ← §10: testing approach
├── adr/                         ← §9: architecture decision records
│   └── 001-*.md
└── diagrams/
    └── *.puml or *.mmd          ← PlantUML or Mermaid
```

Sections that do not apply are skipped — and the README says so, with the reason.

## Example output

An excerpt from a package generated for a browser-only CSV viewer (no server, no API).
Absent sections are listed explicitly, so "this system has no API" can't be mistaken for
"nobody got round to describing the API":

> ### Deliberately Not Documented
>
> | Section | Why it does not apply | Would change if |
> |---------|----------------------|-----------------|
> | §6 API contract (`03-api-contract.yml`) | `has_api: false` — exposes no API to external consumers; everything is in-process in one tab | A programmatic interface is introduced |
> | §7 Deployment view (step 6 skipped) | `has_deployment: false` — static page, no server part; no infrastructure we operate | A backend appears |
> | Availability / uptime / SLO | No service to be up; replaced by *Durability of Local State* | A shared backend is introduced |
> | Retry, backoff, circuit breakers | No network in the path after load (AD-1); failures are properties of the input | A network dependency is added |

## How it adapts to your project

- **Execution topology** — `server`, `hybrid`, `local-process` or `browser`. Six sections
  have a variant per topology: for a system without a server, questions about uptime and
  retries are not just unnecessary, they are wrong.
- **API-first** — if the system exposes an API, a machine-readable OpenAPI contract is a
  mandatory artifact, written before the implementation. The final step refuses to report
  the package as complete while it is missing.
- **Existing decision sources** — if decisions already live in a spec, an architecture spine
  or a decision log, the workflow indexes them by link instead of rewriting them as ADRs.
  Two descriptions of one system drift apart within weeks.
- **Discovery or review** — with thin inputs it works through the questions with you; with a
  complete PRD or spec it extracts a draft, marks where each statement came from, and asks
  only about what is genuinely missing.
- **Explicit absences** — every skipped section is listed under *Deliberately Not
  Documented*, marked either "by decision" or "consequence of …".
- **Reads BMAD 7.x artifacts** — PRDs, `arch-spine` documents, decision records and the ticket
  tree. From a tree it loads the initiative you are documenting, not every story in it.
- **Reads BMAD 6.12 artifacts** — `SPEC.md`, `ARCHITECTURE-SPINE.md`, `DESIGN.md`,
  `EXPERIENCE.md`, `AGENTS.md` and their `.memlog.md` rationale logs, as well as a classic PRD.

## Features

- **11-step guided workflow** — each step produces 1–2 files and waits for your approval
- **ADR generation** — collects decisions from all steps and writes formal ADRs for those
  that have no home elsewhere
- **Resume support** — progress is kept in the README frontmatter (`stepsCompleted`,
  `stepsSkipped`); run the skill again to continue where you left off
- **Configurable output** — default `docs/architecture/`, override per project
- **Customizable** — standard BMAD `customize.toml`: persistent facts, extra activation
  steps, an `on_complete` action

## Install

| You have | Section | Release |
|----------|---------|---------|
| BMAD 7.x, or no BMAD yet | [BMAD 7.x](#bmad-7x) | `v0.4.0` |
| BMAD 6.10 – 6.12 | [BMAD 6.12](#bmad-612) | `v0.4.0` |
| No BMAD and no wish for it | [Claude Code plugin](#as-a-claude-code-plugin) | `v0.4.0` |

> Tested on BMAD 7.3.0 and 6.12.4. arc42 is a community module, so its address is always
> given with a release tag: without one you get whatever is on `main` at that moment.
> Releases up to `v0.3.1` work on 6.x only.

### BMAD 7.x

**Install.** The command from [Quick start](#quick-start) sets up BMAD Method together with
arc42. To add arc42 to a project that already has BMAD 7.x:

```bash
npx bmad-method@7 install -m rrralf/bmad-method-arc42/src/arc42-skills#v0.4.0 -t claude-code -y
```

`-t` names your coding agent; `npx bmad-method@7 --list-tools` prints the ids. Then say
`bmad setup` in the agent.

**Update.** Run the same command with the new tag, then `bmad setup`. Your settings are kept.
`npx bmad-method@7 update` alone does not move arc42 to a new release: it stays on the tag it
was installed from.

**Check.** `npx bmad-method@7 status` shows what is missing; the installed tag is the `ref` of
`bmad-arc42-create-architecture` in `skills-lock.json`.

**Remove.** Say `bmad remove arc42` in the agent, or run:

```bash
npx skills remove bmad-arc42-create-architecture -y
```

The generated documentation stays, and so do the `[modules.arc42]` lines in
`_bmad/config.toml`; delete them by hand if you want.

### BMAD 6.12

Name the version, `bmad-method@6.12.4`: plain `npx bmad-method` installs 7.x.

**Install:**

```bash
npx bmad-method@6.12.4 install \
  --directory . \
  --custom-source https://github.com/rrralf/bmad-method-arc42.git@v0.4.0 \
  --tools claude-code \
  --yes
```

This installs BMAD core and arc42. Add `--modules bmm` to install BMAD Method as well. Or run
`npx bmad-method@6.12.4 install` without flags, answer yes to **"Do you want to install custom
or community modules?"** and give it `https://github.com/rrralf/bmad-method-arc42.git@v0.4.0`.
In the list that follows, tick arc42 with the space bar: it starts unticked, and Enter alone
skips it.

**Update.** List in `--modules` every other module the project has (they are in
`_bmad/_config/manifest.yaml`). With core and arc42 only:

```bash
npx bmad-method@6.12.4 install \
  --directory . \
  --modules core \
  --custom-source https://github.com/rrralf/bmad-method-arc42.git@v0.4.0 \
  --action update \
  --yes
```

With BMAD Method, use `--modules core,bmm`. The list matters both ways: without `--modules`
the installer adds `bmm` to a project that doesn't have it, and a module you leave out of the
list is removed.

**Check.** The manifest reports `version: main` even for a tagged install; the clone record
has the real tag:

```bash
cat ~/.bmad/cache/custom-modules/github.com/rrralf/bmad-method-arc42/.bmad-source.json
```

If the installer prints `not refreshed (remote unreachable). Using cached copy`, delete
`~/.bmad/cache/custom-modules/` and run it again.

**Remove.** Run the update without arc42: list the modules to keep and drop `--custom-source`.

```bash
npx bmad-method@6.12.4 install --directory . --modules core --action update --yes
```

Deleting the folders by hand is not enough: the next quick update restores them.

### Moving from 6.12 to 7.x

Commit or back up `_bmad/` and `_bmad-output/`, run the command from
[Quick start](#quick-start) in the project, then say `bmad setup` and accept its v6 clean-up.
Your `[modules.arc42]` settings and `_bmad/custom/` files are kept. BMAD 7.x has no language
settings; see [Configuration](#configuration) for how to set the document language there.

### As a Claude Code plugin

Without the BMAD installer — for a project that doesn't use BMAD, or to try the workflow
first. In Claude Code:

```
/plugin marketplace add rrralf/bmad-method-arc42@v0.4.0
/plugin install arc42@bmad-method-arc42
```

Then run `/arc42:bmad-arc42-create-architecture` (plugin skills carry the plugin's name).

What differs from a BMAD install:

- **No configuration step.** Output goes to `docs/architecture/`; the product name and the
  document language are taken from your input documents. To change them, install through
  BMAD instead.
- **Inputs** are found under `docs/`, `_bmad-output/` and the project root — put the PRD or
  spec there.
- **Updates**: the plugin stays on its tag. To move to a new release, remove the marketplace
  (below), then add it with the new tag and install again.
  A marketplace added earlier without a tag keeps following `main` through
  `/plugin marketplace update bmad-method-arc42`.
- No `customize.toml` overrides — those are read through BMAD's scripts.

To remove the plugin:

```
/plugin uninstall arc42@bmad-method-arc42
/plugin marketplace remove bmad-method-arc42
```

## Configuration

The settings are in `_bmad/config.toml` under `[modules.arc42]`:

```toml
[modules.arc42]
architecture_output = "{project-root}/docs/architecture"
planning_artifacts = "{project-root}/_bmad-output/planning-artifacts"
```

| Setting | BMAD 7.x | BMAD 6.12 |
|---------|----------|-----------|
| `architecture_output` | asked by `bmad setup` | asked by the installer |
| `planning_artifacts` | empty: the active initiative's folder, else the BMAD output folder. Set it only if planning documents live elsewhere | asked by the installer; `bmm`'s value takes precedence |
| Document language | that of your input documents | asked by the installer |

To change a value durably, put it in `_bmad/custom/config.toml`, which wins over
`_bmad/config.toml` on both. To fix the document language on 7.x, add a line such as
`"Write the documentation in German."` to `persistent_facts`, below.

### Customization

Like the standard BMAD skills, the workflow reads `customize.toml` through
`resolve_customization.py`. Override it in `_bmad/custom/bmad-arc42-create-architecture.toml`:

```toml
[workflow]
persistent_facts = [
  "We deploy only to AWS eu-central-1.",
  "file:{project-root}/docs/standards/*.md",
]
on_complete = "Open a PR with the generated docs."
```

`persistent_facts` are treated as settled decisions: the workflow cites them instead of
asking. `activation_steps_prepend` / `activation_steps_append` run before and after
configuration loading.

## Development

To test changes to the module itself, install from a local clone instead of a release:

```bash
git clone https://github.com/rrralf/bmad-method-arc42.git

# in a test project, BMAD 7.x
npx bmad-method@7 install -m /path/to/bmad-method-arc42/src/arc42-skills -t claude-code -y

# in another test project, BMAD 6.12
npx bmad-method@6.12.4 install --directory . --custom-source /path/to/bmad-method-arc42 --tools claude-code --yes
```

7.x takes the folder that holds the skill, 6.12 the **repo root**. A local path installs the
working tree as it is, uncommitted changes included.

The module is described twice: `bmod.toml` in the skill's folder for 7.x, `module.yaml` and
`module-help.csv` for 6.x. The module code, the skill name and the `architecture_output`
question must agree in both; `planning_artifacts` differs on purpose. A release changes the version in
`bmod.toml`, `package.json`, `.claude-plugin/marketplace.json`, the changelog and the commands
in this README.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT
