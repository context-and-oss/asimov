# D100 — Asimov Architecture

Architecture of the `asimov` repo — the marketplace that ships the L3 workflow's AI-assisted stages as one installable plugin, to Claude Code, Codex and OpenCode from one plugin folder.

---

## 1. Document information

| Field | Value |
|---|---|
| Version | 0.3 |
| Last updated | 2026-10-01 |
| Status | Draft |
| Owner | Context&; lead maintainer [@Aborup](https://github.com/Aborup), maintainer team `@context-and-oss/team-asimov` |

## 2. Purpose & audience

**Purpose.** Describe the toolkit as a system: which components exist, how they're packaged, how they reach developers, and the architectural patterns they share. A developer (human or AI) reading this doc should be able to orient before touching any specific command, subagent, definition, or template.

**Primary audience.** Context& developers maintaining the toolkit, and developers using it in product repos.

**Secondary audience.** Architects deciding how the toolkit evolves; AI Transition reviewers tracking toolkit readiness.

## 3. System context

The toolkit sits inside the L3 workflow defined in the *AI Transition — Levels & Zones* framework (the part Asimov uses is summarised in [`ai-transition-levels-and-zones.md`](ai-transition-levels-and-zones.md)) — specifically, teams making the workflow change to **L3 on Zone 2**. The L3 pipeline has nine stages — *Intent → Design → Spec → Code → Review → Test → Approve → Deploy → Observe*.

The toolkit covers the **AI-assisted** portion of the pipeline — Design, Spec, Code, Review, and Test. Each stage maps to a tool: **Design** → the `/d101-*` commands; **Spec** → the `asimov-spec` asimov-skill, which writes, validates and re-checks the S101 implementation plan and its S102 task specs; **Code** → the build subagents (Giskard and Daneel write production code, Calvin authors the tests); **Review** → the reviewer subagent (Baley, conventions + correctness on the diff, and *against the spec* when given task specs); **Test** → the verifier subagent (Powell), which runs a built phase's done-whens and checkpoint as written (*"Agent vs Spec"*; *verification*, as distinct from the Spec stage's *validation* of the specs themselves). The three are run in that order, phase by phase, by the `asimov-build` asimov-skill, each phase committed on the feature branch; since 2026-11-17 there is no gate inside a build, the PR is the next decision (`features/D101-build-stage.html`, to be rewritten on that form). See §4.3, §4.4. Intent is captured upstream (e.g. Jira). Approve is the human gate. Deploy and Observe live in existing CI/CD and monitoring.

At L3 the unit of work shifts from a line (L2) to a whole spec, and the human role from **maker** to **director and reviewer**.

**Around the stages sits the Project frame.** It is not an L3 stage and never a link in the chain from design to code: it is the engagement the feature work runs inside, the delivery model's four phases (Proposal, Scoping, Development, Operations; `plugins/asimov-plugin/processes/`), kept while the stages run. The toolkit gives it its own column, with the same four bands as the stages: one entry point, `asimov-project` (§4.3); you in your own session, no agent; the project artifacts' method files (§4.5) and `pm-advisor` (§4.6); and the product repo's `project/`, a folder beside `documentation/` and `specs/`, one page per artifact, a risk log first. Decided 2026-10-23; the column's first artifact, the risk log, is designed in `features/D101-project-management-risk.html` and built (2026-10-30): its page at `project/risk-log.html`, kept through `asimov-project` by `risk-log-authoring.md` and its script and shown by `risk-log-view.md`. The second, the **project info** (`project/info.html`: the project's record, its areas and the repository holding each; canonical in the repository with the landscape architecture, copied to the others), was built from a hand spike on 2026-11-10 without a D101 of its own; it is the first thing the documentation site reads, and `asimov-init` asks for it when a repo has none.

The toolkit does **not** enforce the L3 process — that lives in product repos. It gives the developer the right command at each AI-assisted stage; the surrounding process rests on four rules, enforced in product repos via PR settings and Copilot instructions, not by the toolkit:

- **Reviewer ≠ author** — nobody approves their own design or code. The plan is the exception, decided 2026-10-06: its author approves it at the cut, where they are its first and only human reader, and each task spec is approved by the fresh agent that validated it blind (`D101-spec-stage.html` Q13).
- **No phase starts until the previous one is approved** — above all, coding does not start until the spec is approved (the spec-before-code gate).
- **Copilot reviews before any human reviewer** — automated review runs first; its findings are in front of the human when they open the artifact.
- **A gap found in a later phase is a bug in an earlier one** — fix the earlier artifact and re-run the phase; don't paper over it.

## 4. Components

The toolkit ships as a single marketplace containing one plugin — one plugin folder, installed by Claude Code, by Codex and, as a module, by OpenCode. Seven kinds of **component** live in it; the stage contracts (§4.5) are the newest.

> **Terminology.** A *component* is a part of the toolkit itself — the marketplace, the plugin, a slash command, a subagent, a skill, a definition or template. An *artifact* is something the toolkit writes into a product repo — a D101, a persona review skill, the `asimov.md` marker — and is what the `artifacts/` folder (§4.5) is organised around. The two words are not interchanged in this document.

### 4.1 Marketplace

Declared twice at the repo root: `.claude-plugin/marketplace.json` for Claude Code and `.agents/plugins/marketplace.json` for Codex. Both carry the marketplace name `asimov-marketplace` and one plugin entry, pointing at the same plugin folder.

Alternatives considered:

| Option | Rejected because |
|---|---|
| Multiple plugins, one per pipeline stage (`asimov-design`, `asimov-spec`, …) | Fragments the unit-of-update; developers would install 4–5 separate plugins and update each. The L3 workflow is a single contract — splitting it across plugins breaks that. |
| Per-feature plugins (one plugin per slash command) | Overkill for the handful of components the toolkit ships. Adds manifest overhead with no separation benefit. |
| Multiple marketplaces (per team or per pipeline stage) | Same fragmentation cost as multiple plugins, plus extra install steps. |

### 4.2 Asimov Plugin

The sole plugin in the marketplace. Lives under `plugins/asimov-plugin/` with two plugin manifests side by side — `.claude-plugin/plugin.json` for Claude Code and `.codex-plugin/plugin.json` for Codex, both named `asimov-plugin`. The plugin's job is to expose every asimov-skill, subagent, and skill the toolkit publishes. Developers install once; in Claude Code, the asimov-skills, subagents, and the shipped skills (§4.6) become available across all product repos. Codex loads the skills, the asimov-skills among them (§4.3, §4.6). OpenCode has no plugin folder of skills and agents: it loads the plugin as a JavaScript module, `.opencode/plugins/asimov.js`, reached through the repo root's `index.js` (a local path in `opencode.json`'s `plugins`) or `package.json` (a git spec); on load the module registers every skill with the host's `skill` tool, every `agents/*.md` shell as a subagent (the shell's body plus its role skill as the system prompt, the session's model, `edit` denied for the read-only shells) and runs the context hook itself (§4.7). Since 2026-11-16; no run log there, and the design is still open in `features/D101-opencode-support.html`.

### 4.3 Slash commands and asimov-skills

Developer-driven entry points. An asimov-skill is a `SKILL.md` under `plugins/asimov-plugin/skills/asimov-<name>/` that both harnesses read (below); a slash command, a markdown file under `plugins/asimov-plugin/commands/` (Claude Code only), is the shape only for something Codex should not run, and none ships since 2026-11-12. A command declares its model in YAML frontmatter; an asimov-skill declares none and runs on the session's model, the column below being what `model-choice.md` §1.3 recommends. Per-entry-point design lives in `features/D101-<feature>.html`.

| Command | Stage | Model | D101 |
|---|---|---|---|
| `asimov-design` asimov-skill (writes by `d101-feature-design-authoring.md`; a named legacy `.md` is rendered the same way; its review path, Step 10, runs the gap review by `d101-feature-design-review.md` and the persona reads via `persona-*`; its architecture path, Step 11, writes a D100 and its environments path, Step 12, an E100, each by its artifact's authoring file; model-invocable since 2026-11-13, with a repo gate on `asimov.md`) | Design | Opus 5.5 xhigh *(recommended)* | [`D101-design-stage.html`](features/D101-design-stage.html) |
| `asimov-init` (asimov-skill; the one setup for both harnesses: the `asimov.md` marker the plugin's hooks read (§4.7), the Codex shells to `.codex/agents/`, the convention read-lists, the project info by `project-info-authoring.md`, the site via `artifact-site-authoring`; it takes back the `@asimov.md` line and the `AGENTS.md` region earlier versions wrote) | Setup (ad-hoc) | Opus 5.5 *(recommended)* | [`D101-asimov-init.html`](features/D101-asimov-init.html) |
| `asimov-spec` (asimov-skill; cuts the whole plan by `asimov-plan-authoring.md` in one writer subagent, continued by message on the author's words or a failed check, checks it through `artifacts/dot-asimov/asimov-plan/scripts/validate-plan.ps1` before the cut is shown, shows it by `asimov-plan-view.md`, and at the go renders the S101 and S102s and records the approval through `scripts/render-plan.ps1` beside it; the one writer runs on Opus 5.5 at high effort, passed on the spawn) | Spec | Sonnet 5.5 (recommended; the one Opus call is the cut, `model-choice.md` §1.2) | [`D101-spec-stage.html`](features/D101-spec-stage.html) |
| `asimov-build` (asimov-skill; establishes the branch, the leftovers commit, the toolchain and the baseline, dispatches each task to its Asimov agent, Baley then Powell per phase, commits each phase on the feature branch, the ledger by `s101-ledger-operations.md` and its script; a stop proposes its ruling, a re-plan goes through `asimov-spec` and `ledger.ps1 carry`) | Code + Review + Test | Sonnet 5.5 (recommended) | [`D101-build-stage.html`](features/D101-build-stage.html) |
| `asimov-project` (asimov-skill; one entry point for the Project frame: names the artifact, then composes that artifact's `artifact-<artifact>-authoring` and `artifact-<artifact>-view` skills; the risk log and the project info, its two rows today) | Project (the frame, §3) | Sonnet 5.5 (recommended) | [`D101-project-management-risk.html`](features/D101-project-management-risk.html) |
| `/conventions-check` *(planned)* | Review + Test | Sonnet 5.5 or Haiku 4.5 | — |

Command file paths follow the pattern `plugins/asimov-plugin/commands/<command-name>.md`. Slash commands are Claude Code only — Codex does not load `commands/` — so every entry point is an asimov-skill; `/asimov-init` became one on 2026-11-12, absorbing its Codex counterpart `codex-asimov-init`, and the folder is gone until a command is needed.

An **asimov-skill** is an entry-point skill rather than a command file: `plugins/asimov-plugin/skills/asimov-<name>/SKILL.md` plus `agents/openai.yaml` beside it, one file read by both Claude Code (`/asimov-<name>`) and Codex (`$asimov-plugin:asimov-<name>`). Every asimov-skill is model-invocable since 2026-11-13: a person starts it by name, or the model invokes it on the words of a message; the four stage skills gate on `asimov.md` in their Step 00 and ask before working in an unmarked repo, and `asimov-init`'s write plan is its gate. `disable-model-invocation` / `policy.allow_implicit_invocation: false` remain the shape for a skill the model must never start; none carries them. It reads the artifacts' method files by path (§4.5) and carries the conversation, never a method; its frontmatter declares no model (§7.3). The Spec stage was the first to use the shape, the Design stage followed on 2026-10-02 (`features/D101-design-stage.html`) and the Build stage on 2026-10-07 (`features/D101-build-stage.html`).

**`asimov-spec` writes one plan, checks it, shows it, and renders it at the go.** Its design is anything that meets `contracts/design.md`: a D101 at `Full design`, or a Jira ticket normalised into `.asimov/plans/<slug>.design.md`, named in the message that invokes the skill (a slug or path, a link or key, or pasted ticket text; no arguments). It reads the design and the repo, reads the product's architecture (`documentation/D100-<area>.html`, `contracts/architecture.md`) and stops on a part no architecture carries, asks at most five questions in one message with defaults (the slice shape for a ticket; never the design's approval, never a layout or a start, which are the D100's), and has one writer subagent, alive for the run, write the whole specification as one plan file, `.asimov/plans/<slug>.md` (since 2026-11-17; the plan artifact, `artifacts/dot-asimov/asimov-plan/`): the tree, the six plan sections and one section per task. The script `validate-plan.ps1` checks the plan on the form it renders to, every S101 row and every S102 row in one report, before the person sees anything; a Fail is re-cut unseen, up to three times, a `design:` finding stops the run. The cut is shown as the plan view with what the checks left, one line per finding, then the skill waits: *go* is the approval, and `render-plan.ps1` records it (name, date, the S101 fingerprint) and writes the S101 and one validated S102 per task under `.asimov/specs/<slug>/`, the data model the Build stage runs on, which nobody edits by hand; free text re-cuts, *stop* leaves the plan alone. One go, one render, no loop after it. A ready plan named again is re-checked and rendered; when its approved parts changed, it is shown and approved again with the version bumped. The report goes to a gitignored `.asimov/plans/<slug>.review.md` sidecar, never to the chat. See `features/D101-spec-stage.html` (to be rewritten on this form after its first run).

**`asimov-build` builds a ready plan phase by phase, in the L3 order, with no gate inside the build** (rewritten 2026-11-17). It refuses only what no run can establish: a plan that is not `ready`, an approval whose fingerprint no longer matches, a session that cannot spawn the agents. It establishes the rest, one line each: a feature branch when the default is checked out, a `chore` commit of leftover changes, the toolchain checked in the session (`dotnet`, `npm`, … resolve), the first phase's check run on HEAD or skipped when the phase scaffolds what it runs in. A phase's tasks are built in batches (every task whose `after` are done and whose owned files are disjoint from the batch runs at once), each by a subagent of the shell its role names, fresh at the first attempt and continued by message on a retry, with the S102 as its only brief and the tier's model; then Baley reviews the phase's owned files against its task specs, then Powell runs every done-when and the checkpoint, the working tree hashed before and after; a failed task is rebuilt with the findings, three attempts across review and verification, the third a stop. A phase that passes is committed on the feature branch at once, its message carrying the checkpoint and the two one-line results, and the next phase starts. Run state lives in `.asimov/specs/<slug>/S101-<slug>.ledger.md`, working state beside the rendered S101, never committed (`s101-ledger-operations.md` and its script the only writer); the run writes nothing else into the specs but the S101 status `ready` → `in progress` → `done`. A stop is a run that cannot continue (a third failure, a builder's conflict, an unmet checkpoint, a changed tree, a `human` task, an environment failure that counts no attempt): it records and proposes its ruling, and the next invocation takes it unless the words carry another (`retry <note>`, `discard`, `re-plan <words>`, `done T<nnn>`, `stop`); a re-plan discards the open phase, sends the words to `asimov-spec` (its go is the plan's one gate) and carries the ledger to the new fingerprint, the committed phases kept. Never a PR, never a push. Design: `features/D101-build-stage.html` (describes the 2026-10 form; rewritten after the next run).

**`asimov-design` runs in three phases with a stop in the middle.** Phase A settles requirements (§2, §3) and writes nothing. Phase B settles the business design (§4, §5 UI Design, §8, §9), writes the file with the document phase marked `Business design`, §6 *declared open* and §7 Implementation *pending*, and **stops the run**. Phase C — the technical design plus the build recipe (§6, §7 Implementation, §10) — is reachable only in a *later* invocation against a file already at `Business design`, and flips it to `Full design`. §7 Implementation is the code-grounded recipe realising the §6 contracts; it sits **outside the two bars** (`d101-feature-design-definition.md` §4.8) and is the interim home for build-readiness notes until the Spec stage (S101/S102) is in use for the feature (§9).

The stop is deliberate and is the skill's main design decision. Settling the mechanism before the business shape holds anchors the design to whatever was convenient to build, and a business design the developer has only seen as chat is a business design they have not read. Both axes are visible in the rendered document: **phase** (`Business design` → `Full design`, the author's call) and **status** (`Draft` → `Approved`, the business approver's). See `d101-feature-design-definition.md` §2.

**`asimov-design`'s review path is the review hub, not only the gap check** (Step 10; `asimov-design-review` until it folded into `asimov-design` on 2026-11-13). It resolves the phase from the file, then offers the reviews that phase calls for and runs the ones the developer picks: the **gap review** against the matching bar (§8a or §8b, so a deliberately open §6 reads as *open*, not a failure — the method of `d101-feature-design-review.md`); the **business-persona review** of §2/§4; and the **technical-persona review** of §4 (and §6 once written). The two persona reviews are **delegated to the persona skills** (§7.2 / `D101-personas.html`), which the skill discovers and sorts into a business or a technical bucket by whether each reader declares it knows the mechanism (`persona-review-definition.md` §7). The hub reads the status axis for context but moves neither axis. See `D101-design-stage.html`.

**Review findings survive the session that produced them.** A review run of `asimov-design` writes a sibling `D101-<slug>.review.md` — every finding it just emitted to chat, plus a fingerprint of the D101 (its meta-strip date, phase and status) at review time. A later `asimov-design` run reads it, offers it as input if the fingerprint still matches (naming the discrepancy if it doesn't), folds each finding in the way a chat comment would be, and deletes the file once that same run writes the D101. The file is a disposable cache, never a record: it carries no state a re-run of the stateless gap review couldn't reproduce, and it is gitignored at the standard `documentation/features/` location — never committed, never a review log. This is the one place a review run writes anything; `Write` is in the skill's grant for the design path, and the review path uses it for exactly this file, a scope enforced by prompt discipline (Claude Code's tool grant is not path-scoped) rather than a sandbox, stated as such in its hard rules. Design: `features/D101-design-stage.html`.

**`asimov-project` is the frame's one entry point, whatever the artifact.** The Project frame holds several artifacts over time (the risk log first; a closure report and the project setup are the next two the risk-log D101 names), and a person reaches every one of them through the same word: `asimov-project` takes the artifact and the action from the words of the message that names it, the way `asimov-spec` takes its target, and composes that artifact's skills; it carries no method. It runs in the person's own session, no agent: a project page is a conversation with the person who runs the engagement, and `pm-advisor` answers from the delivery model alongside. One entry point per column is the rule the stages already follow (`asimov-spec-validate` folded into `asimov-spec`, 2026-10-07); a frame with one word per artifact would grow a command per page. Its pages land in the product repo's `project/`, beside `documentation/` and `specs/`, because they are the engagement's record, not the product's documentation and not a specification. Design: the column's first artifact, `features/D101-project-management-risk.html`.

`/conventions-check` is **ad-hoc** — invokable at any point in a session, not strictly tied to its Review + Test placement. Listed under Review + Test as its primary integration point, but developers can run it during Code or even Design phases when they want a convention check.

### 4.4 Subagents

Long-running, autonomous workers. Each is two layers: a **role skill** under `plugins/asimov-plugin/skills/role-<stack>-<role>/` that carries the whole method (§7.2.1) and is the harness-portable part, and a thin **shell** under `plugins/asimov-plugin/agents/` per harness — `<name>.md` for Claude Code (frontmatter `skills:` preloads the role skill) and `<name>.toml` for Codex (prototype — Codex loads no plugin-level `agents/`, so `asimov-init` copies them into the product repo's `.codex/agents/`, §4.3) — carrying only identity, model, tool restrictions and the pointer to the skill. Five exist: the three build subagents, the reviewer and the verifier.

Subagent *kinds* follow the **Accelerate multi-agent roles** — *planner / builder / tester / reviewer* (the L3 multi-agent vocabulary; see [`ai-transition-levels-and-zones.md`](ai-transition-levels-and-zones.md)). Three kinds ship today: **build subagents** (builders + tester — they produce code and tests), the **reviewer** (it checks the changeset) and the **verifier** (Powell, the tester role at the Test stage — it runs what the spec promised). *Planner* is reserved (architect/spec roles, not built).

| Subagent (shell) | Role skill | Accelerate role | Stage | Model | D101 |
|---|---|---|---|---|---|
| `giskard-the-dotnet-developer` (.NET developer) | `role-dotnet-builder` | Builder | Code | Sonnet 5.5 | [`D101-subagents.html`](features/D101-subagents.html) |
| `daneel-the-angular-developer` (Angular developer) | `role-angular-builder` | Builder | Code | Sonnet 5.5 | [`D101-subagents.html`](features/D101-subagents.html) |
| `calvin-the-test-author` (test author) | `role-dotnet-tester` | Tester | Code | Sonnet 5.5 | [`D101-subagents.html`](features/D101-subagents.html) |
| `baley-the-code-reviewer` (code reviewer) | `role-code-reviewer` | Reviewer | Review | Sonnet 5.5 | [`D101-subagents.html`](features/D101-subagents.html) |
| `powell-the-verifier` (verifier) | `role-s102-verifier` | Tester | Test | Sonnet 5.5 | [`D101-subagents.html`](features/D101-subagents.html) (roster) · [`D101-build-stage.html`](features/D101-build-stage.html) (the run) |

All five share one D101 (`features/D101-subagents.html`): the roles differ in competence, boundary and target, not in mechanism, and the shared mechanism lives in §7.2.1. How Powell and Baley are run inside a build is `features/D101-build-stage.html`.

**Role vs. stage — note the split.** The *tester* role spans two pipeline stages: Calvin **authors** tests during **Code** (build time — writing a test is a build activity), while Powell **runs** the S102s' done-whens and the phase's checkpoint at the **Test** stage (the built code checked against the spec — *"Agent vs Spec"*), writing nothing. **Review** — conventions, correctness and, given task specs, the diff against the spec — is Baley's, and is distinct from the verification at Test; in a build Baley runs before Powell, the L3 order. So *who builds the tests* (Calvin, Code) is not *who verifies* (Powell, Test). Neither is the Spec stage's *validation*, which checks the specs before any code exists (§4.3). The blind S102 validation runs in a fresh generic read-only subagent, not in an Asimov-named one: it is a context boundary, not a role.

Subagent shells follow the pattern `plugins/asimov-plugin/agents/<subagent-name>.md` (Claude Code) and `.toml` (Codex); role skills follow `plugins/asimov-plugin/skills/role-<stack>-<accelerate-role>/SKILL.md` — subject first, like the shell names and the `conventions/<stack>/` folders. A role that spans stacks drops the stack (`role-code-reviewer`): its method is one, only its read-list is stack-specific, so it is not split per stack. The skill body names roles, never Asimov personas; persona names live in the shells.

### 4.5 Definitions and templates

Documents humans read; also read by slash commands and subagents at runtime. They are the cross-cutting **standards** the rest of the toolkit aligns to (the stage handoffs, what one stage's output must contain for the next stage to consume it, are a separate kind and live in `plugins/asimov-plugin/contracts/`; `contracts/design.md` is the first, read by the Spec-stage skills by path) — not features. Treated like a product repo's `documentation/conventions/` directory rather than like features.

They are laid out **per artifact, not per file kind**: an *artifact* is something the toolkit writes into a product repo, and its folder `artifacts/<landing-place>/<artifact-slug>/` holds the definition, the template and the **method files** side by side — `<artifact>-authoring.md`, `-view.md`, `-validation.md` (and `s101-ledger-operations.md`), read by path, whole, at the step that applies them, their scripts under `scripts/`; skills until 2026-11-13 — grouped by where the artifact lands (a D101 lands in the product repo's `documentation/`, so its folder is `artifacts/documentation/d101-feature-design/`); an artifact that is a schema rather than a text, the run log, holds its definition alone. The landing place is the last segment of the folder the artifact lands in, a leading dot spelled `dot-` (`.claude/skills/` → `skills/`, `.asimov/` → `dot-asimov/`, the Project frame's `project/` → `project/`, so the risk log's pair sits in `artifacts/project/risk-log/`). Building blocks that several artifacts draw on but that are not artifacts themselves — the diagram notations — live in `resources/`. A persona review skill lands in the product repo's `.claude/skills/`, so its pair sits in `artifacts/skills/persona-review/`; the `asimov-init` outputs sit under `artifacts/documentation/site/`, `artifacts/documentation/conventions/` and `artifacts/root/asimov-md/` by the same rule. `model-choice.md` is the one exception: no command reads it at run-time, it is a standard for the people maintaining the toolkit, so it lives outside install scope in `documentation/` next to this file.

| Standard | Location | Purpose | Maturity |
|---|---|---|---|
| Definition of D100 | `plugins/asimov-plugin/artifacts/documentation/d100-architecture/d100-architecture-definition.md` | Written standard for a product's **architecture**, one per area: the bar *current* (every member of `contracts/architecture.md` provided, and the §5.1 start true), the mapping of members to sections (§3.1), the checks D1–D9 (D9 since 2026-11-30: a part's name is the short one, and the one the area's E100 keys its rows by), placement at `documentation/D100-<area>.html`. Template beside it (`d100-architecture-template.html`, the D101 chrome verbatim) and the method file `d100-architecture-authoring.md` (what the repo answers, what the owner is asked in one message, the rendering and the invariants), read by `asimov-design`'s architecture path. Introduced 2026-11-17 after the Home Bar run built two projects nobody could start together | assess |
| Definition of E100 | `plugins/asimov-plugin/artifacts/documentation/e100-environments/e100-environments-definition.md` | Written standard for an area's **environments** document, one per area beside its D100: the bar *in step* (every name a part name of the D100, every deployed part a row, every deployed name read from the infrastructure code and never derived from a naming rule), the checks E1–E6, placement at `documentation/E100-<area>.html`. Template beside it (`e100-environments-template.html`, on the site chrome; §3.1 Components and §3.2 Resources as Name plus one column per environment, the form the site shows) and the method file `e100-environments-authoring.md`, read by `asimov-design`'s environments path (Step 12). Introduced 2026-11-30 after a second product repo's environments and architecture documents were found out of step, the form that keeps them together having been worked out by hand in the first and never carried into the toolkit | assess |
| Definition of D101 | `plugins/asimov-plugin/artifacts/documentation/d101-feature-design/d101-feature-design-definition.md` | Written standard for the Design stage — the **two bars** a D101 matures through: *business-complete* (a business reviewer can agree to what will be built and why, before any technical design exists) and *gap-free* (an implementer who never saw the conversation can act on it). §8 carries one canonical numbered check-list marking which bar each check belongs to. Method files beside it: `d101-feature-design-authoring.md` (the rendering procedure + authoring invariants + the legacy `.md` render), `d101-feature-design-review.md` (the gap review: section walk, §8a/§8b, report) | trial |
| Definition of persona review | `plugins/asimov-plugin/artifacts/skills/persona-review/persona-review-definition.md` | Written standard for a **persona review** — reading a design document *as one of its intended readers* and reporting where it talks to its author instead of its reader. Defines the five persona fields, the generic fail/reward catalogue, and the output shape; the concrete form of check 7 in `asimov-design`'s review path | assess |
| Definition of documentation site | `plugins/asimov-plugin/artifacts/documentation/site/site-definition.md` | Written standard for the documentation site `artifact-site-authoring` writes and `asimov-init` calls for: the fixed taxonomy (Home, Architecture, Environments, Features, Testing, Project, Reference), two navigation levels on every page, the areas from the project info as the axis, every section a page from the first run, no document copied or rendered and no conventions on the site (since 2026-11-30), the nav block the site owns in every document, wholesale and idempotent. Redefined 2026-11-10 from a hand spike; replaced the one-page catalogue | assess |
| Definition of asimov.md | `plugins/asimov-plugin/artifacts/root/asimov-md/asimov-md-definition.md` | Written standard for the Asimov marker at a product repo's root: its presence switches the plugin's hooks on, its four `asimov-<entry point>: enabled | disabled` keys cut the context; it carries no context and nothing imports it (since 2026-11-13; before, the context file imported from `CLAUDE.md`) | assess |
| Definition of convention read-list | `plugins/asimov-plugin/artifacts/documentation/conventions/conventions-definition.md` | Written standard for the per-stack read-list the build subagents load (§7.2.1) — a tool-owned managed region (heading, explanation) and the user-owned read-list below it, detected stacks only, never the rules themselves | assess |
| Model choice | `documentation/model-choice.md` | Canonical (stage → command/asimov-skill/subagent → model) mapping, plus the S101 task tiers (`low`/`mid`/`high` → model) | — |
| D101 template | `plugins/asimov-plugin/artifacts/documentation/d101-feature-design/d101-feature-design-template.html` | Visual + structural standard every D101 follows; authoring ground rules + component catalogue live in its leading HTML comment | trial |
| Persona template | `plugins/asimov-plugin/artifacts/skills/persona-review/persona-review-template.md` | SKILL.md skeleton a persona review skill is authored from — one skill per reader; leading comment holds the ground rules + an anonymised worked example | assess |
| Standard persona set | `plugins/asimov-plugin/skills/persona-*` | Curated generic reader archetypes shipped as plugin skills — the day-one personas. The v1 set is three, one per orthogonal stake: **Poseidon** (operational reality), **Athena** (technical feasibility), **Hermes** (cost/ROI). Each a self-contained `SKILL.md` following `persona-review-template.md`, named `persona-<god>` (Greek-god handles, distinct from the Asimov-canon subagents) | — |
| Diagram templates | `plugins/asimov-plugin/resources/diagrams/` (`README.md` is the routing table) | The four standard notations a D101 diagram may use — UML sequence, UML activity with swimlanes, UML state machine, ISO 5807 flowchart. Each template file's leading comment carries its own notation, node-budget and geometry contract | — |
| Figure templates | `plugins/asimov-plugin/resources/figures/` (`README.md` is the routing table) | The drawing language of an illustration, as `diagrams/` is of a notation: a figure shows a situation, a change or a landscape to be seen in three seconds; a diagram is a notation a reviewer can name. `glyphs.svg` holds the symbols in `currentColor` (a person, the approving person, an agent, a document, a stack, a decision, a result, a bubble, a diff, an avatar, a chip, a window), seven patterns carry the shapes every Asimov figure on the site and in the decks has taken (a scene in two panels, a track of steps with decisions, a map of parts in lanes, a grid of columns by bands, a page with its sections and callouts, a roster of actors in groups, a terminal with one exchange), and the README fixes the grammar: stroke not fill, colour is meaning, site tokens with dark fallbacks so one SVG works in a D101, on the site and in a deck in any theme. Used by `tool-deck-authoring` and `d101-feature-design-authoring.md` | — |
| Deck | `plugins/asimov-plugin/resources/deck/` (`README.md` says how a deck is built and where a theme is found) | The slide-deck skeleton: one self-contained HTML file, one `<section>` per slide, speaker notes under `N`, a PDF with one landscape page per slide under `Ctrl+P`, styled by one theme file pasted in at the top of the stylesheet. The template's leading comment is the contract (ground rules, component catalogue, the token contract a theme fills); two themes ship, `asimov` (the site's palette) and `light`; a brand theme lives in the product repo, never in the plugin. A resource, not an artifact: a pitch or a session is a deck; an artifact that is a deck (the planned A100) builds its template on this one | — |
| Documentation site templates | `plugins/asimov-plugin/artifacts/documentation/site/` — `nav-template.html`, `home-template.html`, `section-template.html`, `_chrome.css` | The pages the site script fills: the nav block every page carries, the front page (two sentences, two tables), a section or group page with its blocks (card, grid, figure, table, empty), and the chrome copied verbatim to `documentation/_chrome.css`; each leading comment is the block's contract | assess |
| Asimov marker template | `plugins/asimov-plugin/artifacts/root/asimov-md/asimov-md-template.md` | The `asimov.md` marker `asimov-init` writes to a product repo root: four `enabled`/`disabled` keys and three lines for people. The context itself is `skills/using-asimov/` (§4.6), injected by the hooks (§4.7) | assess |
| Convention read-list template | `plugins/asimov-plugin/artifacts/documentation/conventions/conventions-readme-template.md` | Skeleton `documentation/conventions/<stack>/README.md` `/asimov-init` scaffolds per detected stack (the subagent read-list, §7.2.1) | assess |
| Definition of the plan | `plugins/asimov-plugin/artifacts/dot-asimov/asimov-plan/asimov-plan-definition.md` | Written standard for the Spec stage's **plan** — one file per design, `.asimov/plans/<slug>.md`, the whole specification as the writer writes it and the person approves it; its bar is what it renders to (the S101's and the S102s') | assess (since 2026-11-17) |
| Plan template | `plugins/asimov-plugin/artifacts/dot-asimov/asimov-plan/asimov-plan-template.md` | Structure every plan follows: the S101 header and tree, the six plan sections, one section per task with a yaml block (owns, consumes, produces) and the five S102 sections | — |
| Definition of S101 | `plugins/asimov-plugin/artifacts/dot-asimov/s101-implementation-plan/s101-implementation-plan-definition.md` | Written standard for the Spec stage's **plan** — one per design (a Full-design D101, or any design that meets `contracts/design.md`): the task graph as a phase tree (one task per line: role, tier, `after`, traces; files and names live in the S102 headers; a tester task before the builders in every slice; Foundation as phase 0 with the contracts as code, a close phase when the run needs one), the contracts stated once, the constraints the design imposes, the review focus, the escalation routing, the coverage map back to the design, the assumptions. One bar, *dispatch-ready*, judged by a reviewer ≠ author; validated in two modes (graph-only at the cut, full at the end); size thresholds in §8.1; never the ledger. Method files beside it: `s101-implementation-plan-authoring.md` (the cut), `-view.md` (the plan view a person reads), `-validation.md` (the plan checks; its script `scripts/validate-s101.ps1`) | assess |
| Definition of S102 | `plugins/asimov-plugin/artifacts/dot-asimov/s102-task-spec/s102-task-spec-definition.md` | Written standard for the Spec stage's **task** — the brief one fresh builder receives: intent traced to the design, owned files and contract names in the header, behaviour as Gherkin or an explicit *none*, done-when as named tests and commands, musts / must nots / stops, out of scope; names and signatures, never a method body, a test or a step (`contracts/specification.md`). One bar, *buildable blind*, checked by the shape script right after it is written; no placeholders; the builder never edits what it does not own. Method files beside it: `s102-task-spec-authoring.md` (one S102 from one task line), `-validation.md` (the shape check; its script `scripts/validate-s102.ps1`) | assess |
| S101 template | `plugins/asimov-plugin/artifacts/dot-asimov/s101-implementation-plan/s101-implementation-plan-template.md` | Structure every S101 follows: the phase tree once in YAML frontmatter (tasks under phases, one line each), a body of six sections (Contracts, Constraints, Coverage, Escalation, Review focus, Assumptions); the leading comment holds the ids, values and what never goes in | assess |
| S102 template | `plugins/asimov-plugin/artifacts/dot-asimov/s102-task-spec/s102-task-spec-template.md` | Structure every S102 follows: header copied from the task line plus `owns` / `consumes` / `produces`, then five sections: intent, behaviour, done-when, constraints and stops, out of scope; the only code blocks are Gherkin | assess |
| Definition of S101 ledger | `plugins/asimov-plugin/artifacts/dot-asimov/s101-ledger/s101-ledger-definition.md` | Written standard for the Build stage's **run state** — one ledger per plan, beside the rendered S101 under `.asimov/`, never committed: the approval's fingerprint, a status per phase and task written before the next step, the reports, stops with their proposed ruling, and rulings verbatim in an append-only body. One bar, *resumable*; five checks a resume runs; the only writer is `s101-ledger-operations.md` beside it, through `scripts/ledger.ps1`. Plan ≠ ledger | assess |
| S101 ledger template | `plugins/asimov-plugin/artifacts/dot-asimov/s101-ledger/s101-ledger-template.md` | Structure every ledger follows: frontmatter as machine state (phases and tasks with their statuses, attempts, agent, model), body as the record (one heading per attempt, review, verify, ruling and commit) | assess |
| Definition of risk log | `plugins/asimov-plugin/artifacts/project/risk-log/risk-log-definition.md` | Written standard for the Project frame's first artifact, the engagement's **risk register** — one page per product repo at `project/risk-log.html`: four required fields and three optional, five states each with what it requires, the rules RL1–RL17, the page as the only record (its data in attributes and lists, nothing derived read back), and where the register departs from the *Risk management* discipline. One bar, *kept*; the method files beside it: `risk-log-authoring.md`, the only writer, through `scripts/risk-log.ps1`; `risk-log-view.md`, the fixed 80-column view | assess |
| Definition of project info | `plugins/asimov-plugin/artifacts/project/project-info/project-info-definition.md` | Written standard for the Project frame's second artifact, the project's **record** — one page per product repo at `project/info.html`, canonical in the repository that holds the landscape architecture and copied to the others: name, one line, number, customer, language, the fixed people, and the **areas** with the repository that holds each; the rules PI1–PI6 (one page and no source beside it, canonical in one repo, areas as the key every other artifact uses, held-here derived not typed, no status or dates, tables not cards). One bar, *current*; the only writer is `project-info-authoring.md` beside it, through `scripts/project-info.ps1` (no view file: the site shows the page); read by the site for its axis and by the risk log for the language and the areas | assess |
| Project info template | `plugins/asimov-plugin/artifacts/project/project-info/project-info-template.html` | The page the script renders and reads back: the identity table and the areas table, every cell read named in its leading comment, the links and marks rendered only; carries an empty pair of `asimov-nav` markers the site fills | assess |
| Risk log template | `plugins/asimov-plugin/artifacts/project/risk-log/risk-log-template.html` | The page the script renders and reads back: the kept register and the opt-out page, every element and attribute it reads named in its leading comment, what is rendered only (score, summary, counts) kept apart; links the site's shared chrome, carries no script | assess |
| Definition of Asimov run log | `plugins/asimov-plugin/artifacts/dot-asimov/asimov-log/asimov-log-definition.md` | Written standard for the **run log** — one text line per harness event (`time  stage  feature  who  sentence`), appended by the plugin's hooks to the gitignored `.asimov/log/<date>-<session>.log` in the product repo; written by no skill, no agent and no model; the *why* stays in the ledger. Design: `features/D101-asimov-log.html` | assess |

**Stage contracts are a separate kind.** A definition sets the bar for one artifact; a contract under `plugins/asimov-plugin/contracts/` says what one stage's output must contain for the next stage to consume it, whatever form that output takes, and names neither its producers nor its readers. `contracts/design.md` is the first (what a design must contain before Spec plans from it; the D101 definition §3.1 says how a D101 meets it, the S101 definition §3.1/§9 how any other design is read), grounded in `documentation/research/design-contract-research.md`. `contracts/specification.md` (2026-10-05) is the second: what a specification, one plan and one or more tasks, must contain before Build runs from it, and the line between what the spec fixes (scope, public names and signatures, behaviour, the check) and what the builder decides (every body, every private name, every test); the S101 definition §3.2 and the S102 definition §3.2 say how the two forms meet it. Grounded in `documentation/research/specification-contract-research.md`. `contracts/architecture.md` (2026-11-17) is the third: what an architecture must contain before a feature is planned into the product (context, parts at C4's container level, run as a command or an IDE action, layout, decisions as numbered records, ids); the D100 definition §3.1 says how a D100 meets it. Grounded in `documentation/research/architecture-contract-research.md`. Contracts carry no maturity block; the D101 that introduces them covers them.

**A rule can be declined on the record.** `d101-feature-design-definition.md` §4.9 defines an **accepted deviation**: a decision that one named rule of the definition is deliberately not met at one named place in a D101, written *into that D101* next to the element it excuses and carrying the rule, a one-sentence reason, the accepter's name and the date. It exists because a review that re-reports a settled finding spends the author's decision on every run, and the signal decays. Three limits keep it from becoming a waiver system: it covers one rule *instance* and never a §8 check, it never stops the finding being reported (`asimov-design`'s review path prints it as the severity **Accepted**, which never resolves to Pass), and it lapses when the text it annotates is rewritten. Deliberately **not** a side file — a waiver keyed to a requirement number rots when numbering moves, and it hides the deviation from the human reviewer who owns the gap-free verdict. The mechanism spans `d101-feature-design-definition.md` §4.9/§7/§8, the D101 template, and both D101 commands; its design is `features/D101-design-stage.html`.

**Every artifact carries a maturity level.** The *Maturity* column mirrors the YAML block (`artifact`, `maturity`, `since`) at the top of each artifact's definition. Levels are the Technology Radar rings — `assess` → `trial` → `adopt`, plus `hold` — and move on evidence of use by someone other than the author, never on time. The producing command prints the level as one chat line before its first question and never changes it. Rows marked — are not artifacts (a maintainer contract, shipped skills, a resource). Design: `documentation/features/D101-artifact-maturity.html`.

**Personas are a fourth reviewer, in two kinds.** `asimov-design`'s review path judges a D101 against its bar; Baley judges a code diff against conventions and correctness; a **persona review** judges a design document against *a reader* — a named audience — and reports where the document forfeits its own review (the reader skims and rubber-stamps). It is the concrete form of check 7 in `asimov-design`'s review path — and that path runs it: the hub offers the persona reviews alongside the gap check and delegates them to the persona skills (§4.3). Personas come in two kinds, both delivered as Claude Code skills named `persona-<slug>`: **standard** — generic archetypes shipped with the toolkit as plugin skills (`plugins/asimov-plugin/skills/persona-*`), available on install; and **custom** — product-specific readers authored by `artifact-persona-authoring` into the product repo's `.claude/skills/`. Generic archetypes carry no product entity, so they may travel with the toolkit; a concrete reader is a product entity (§8.4, hard rule 7), so it stays local. The authoring skill lists both before it interviews, and the review menu lists both. The `persona-` prefix is the namespace (skill discovery is flat — a folder can't group them). See `persona-review-definition.md` and the design `features/D101-personas.html`.

### 4.6 Skills

A `SKILL.md` under `plugins/asimov-plugin/skills/<name>/`, discovered automatically on install. Most are **model-invoked**: activated when a task matches the skill's `description`; they declare no model and take no arguments (the Codex setup entry point excepted). An artifact's method — how it is written, shown or checked — is a file beside its definition since 2026-11-13, not a skill (§4.5): a method file is never a trigger, so it has no place in the listing both harnesses inject at session start. The `asimov-*` family is model-invoked too since 2026-11-13, with a model bound in Claude Code (§4.3): a person names one, or the model invokes it on the words of a message; the stage skills gate on `asimov.md`. `skills/` is the one folder both harnesses load — Codex reads nothing else from the plugin (`.codex-plugin/plugin.json` names `./skills/` only).

| Skill | Kind | Purpose |
|---|---|---|
| `role-dotnet-builder`, `role-angular-builder`, `role-dotnet-tester`, `role-code-reviewer` | Role method | The whole method of one subagent (the six-field skeleton of §7.2.1), portable across harnesses. Preloaded into the matching shell in `agents/` (§4.4); also usable directly by a main agent where no subagent exists. Named `role-<stack>-<accelerate-role>`; the cross-stack reviewer drops the stack. |
| `artifact-persona-authoring` | Artifact method | Author a custom persona review skill into the product repo: show the roster (standard + custom), interview the five fields, check the quality bar, render the template on a confirmed plan. A plain skill (it calls no skill), read by both harnesses; it replaced the `artifact-persona-authoring` and `/persona-list` commands on 2026-10-02. Named outside `persona-*` so the roster glob never takes it for a reader. |
| `role-s102-verifier` | Role method | Powell's method: run a built phase's done-whens and checkpoint exactly as written, change nothing, report per check with the command and its last line. Preloaded into the `powell-the-verifier` shells. Drops the stack: one method, the test runner is the repo's. |
| `asimov-spec` | Asimov-skill | Entry point (§4.3; model-invocable, a repo gate on `asimov.md`): the conversation, the gate and the loop of one planning run, and the re-check of a ready plan named again (`asimov-spec-validate` was folded into it on 2026-10-07: one entry point per stage). Composes the five Spec-stage artifact skills; carries no method. Ships with `agents/openai.yaml` for Codex. |
| `asimov-build` | Asimov-skill | Entry point (§4.3; model-invocable, a repo gate on `asimov.md`): the conversation of one build run — the preconditions established, the batches, Baley then Powell per phase, the commit per phase, the stops with their proposed rulings, the re-plan. Runs `ledger.ps1` inline, reads `asimov-plan-view.md` by path, composes the five agent shells and `asimov-spec` for a re-plan; carries no method. Ships with `agents/openai.yaml` for Codex. |
| `persona-poseidon`, `persona-athena`, `persona-hermes` | Persona review | Read a design document as one of its intended readers; the concrete form of check 7 in `asimov-design`'s review path. Their definition + template pair lives in `artifacts/skills/persona-review/` (§4.5). |
| `pm-advisor` | Advisory | Advises on the delivery model held in `plugins/asimov-plugin/processes/`. Carries an intent → file routing table, reads the relevant page at run time, and advises from it. Read-only: it never writes, and never edits `processes/` (a generated export). A skill of the Project column (§3, §4.3): the advisor beside the project artifact skills; the column's design is that of its first artifact, `features/D101-project-management-risk.html`. |
| `tool-deck-authoring` | Tool | Writes a slide deck from `resources/deck/`: finds out the audience, the length, the line and the theme, shows the outline, waits for the go, writes one self-contained HTML file from the template with the theme pasted in, renders it before reporting. Model-invoked: triggers on a request for a presentation, a deck, slides, a pitch, a talk. The `tool-*` family is a skill over a resource rather than an artifact; the subject is the resource's folder name. Never writes an artifact's deck (the planned A100 has its own skill over the same resource). |
| `asimov-project` | Asimov-skill | Entry point (§4.3; model-invocable, a repo gate on `asimov.md`) of the Project frame: the conversation of one project-artifact run, the artifact and the action read from the message. Reads `<artifact>-authoring.md` and `<artifact>-view.md` by path, one pair per project artifact (`risk-log-authoring.md` and `risk-log-view.md` first; `project-info-authoring.md` alone), and composes `pm-advisor`; carries no method. Ships with `agents/openai.yaml` for Codex. |
| `artifact-site-authoring` | Artifact method | The documentation site's only writer: runs `scripts/site.ps1` (PowerShell 5.1 and 7; markdown rendered on 7), which scans `documentation/`, reads the project info for the areas, fills the site templates and writes `index.html`, `_chrome.css`, `_site/**` and the nav block of every indexed document, whole and idempotent, with `-Plan` and `-Check` beside the write; relays the report and never authors a document. Called by `asimov-init` for its site target and by hand to refresh the site. |
| `using-asimov` | Standing context | The context every session in a marked repo gets: the entry points and their precedence over generic skills, the agents and the delegation order, the layout, the working agreement — in part blocks the context hook (§4.7) cuts to the marker\'s `enabled` keys, with the harness\'s invocation syntax; `subagent.md` beside it is the subagent\'s note. The one skill named for its reader; invoked by name only to read it again. Since 2026-11-13. |

The `processes/` corpus `pm-advisor` reads is exported from the Learn/Engineer/Deliver vault, not maintained here: `processes/README.md` is its meta-entry and carries the draft-status caveat; `processes/delivery-model-framework.md` is its map. It ships in install scope so the skill can resolve it under `${CLAUDE_PLUGIN_ROOT}/processes/`. That variable is a Claude Code substitution, so `pm-advisor`, the one skill that uses it, finds its corpus only in Claude Code (§7.4); a method file names its siblings by file name and the rest as `<plugin-root>/…`, three folders above it, so nothing in it is substituted.

### 4.7 Hooks

The plugin ships two hooks. The **context hook**, `hooks/asimov-context` (bash, builtins only, started through the polyglot `hooks/run-hook.cmd`, and on Codex-for-Windows through `hooks/run-hook.ps1` because Codex's Windows hook shell is PowerShell), fires on SessionStart and SubagentStart: where `asimov.md` marks the working directory it injects the `using-asimov` skill into the session, or its subagent note into a subagent, cut to the entry points the marker's `asimov-<name>: enabled | disabled` keys allow, with the harness's own invocation syntax, the repo name from the folder and the stacks from `documentation/conventions/`; without a marker it prints nothing. The pattern: the context lives in the plugin, follows the plugin version, and touches no file of the repo (decided and verified in both harnesses 2026-11-12/13; design `features/D101-asimov-init.html`). It is registered twice: in `hooks/hooks.json` for Claude Code and in `hooks/hooks-codex.json` for Codex, which reads the file its manifest's `hooks` key names and needs a `commandWindows` per hook; the two files move together. OpenCode has no shell hooks: the plugin module (§4.2) runs the same script in its session hooks with `ASIMOV_HARNESS=opencode` (the `@asimov-<name>` spelling) and puts the result into the first user message, the subagent note where the session has a parent.

The **run log** is the older hook: `hooks/hooks.json` fires `hooks/scripts/asimov-log.ps1`, and together they are the run log (§4.5): on SessionStart, the invocation of an `asimov-*` skill (a typed `/asimov-*` is a `UserPromptExpansion` event, a Skill call a `PreToolUse` one), SubagentStart, SubagentStop and SessionEnd, the script reads the payload from stdin and appends one line to `.asimov/log/<date>-<session>.log` under the repo the payload names. It runs async, prints nothing and exits 0 whatever happens, so a hook can never block a run or reach the chat; it keeps a small state file beside the log for the stage, the feature and the running agents, deleted at session end. The hooks are the only mechanical observer of a run: a skill that wants something recorded writes the ledger, never the log. Since 2026-11-16 a stop line says what the round cost and what the agent answered — seconds, tool calls, tokens (total, cached, output) and the first line of its answer — read by the script from the transcript the payload names (a Codex rollout's cumulative `token_count`, a Claude Code transcript's `usage` per message), never from a model; an agent continued by message gets one round line per answer, and in Codex, where every subagent is `default`, the name comes from its spawn message and the feature from the first `specs/<slug>/` or `D101-<slug>.html` path a tool names. Codex runs Windows hooks through PowerShell, where the `pwsh … || powershell …` chain does not parse, so `hooks-codex.json` carries the log's five events with a `commandWindows` each (since 2026-11-13; the first logged Codex run 2026-11-16 closed D101 Q1 and Q2). In Claude Code the log needs Git Bash or PowerShell 7 as the hook shell. Design: `features/D101-asimov-log.html`.

### 4.8 NuGet packages

The toolkit's second delivery channel, beside the plugin: `.NET` packages under `packages/`, consumed by a product repo as ordinary package references and released with the plugin under the same version (`Asimov-Release.yml` packs and pushes them to GitHub Packages under `context-and-oss`). They are generic (hard rules 7 and 8): a product's own rules live in the product's convention package, which plugs into these.

| Package | Purpose | Design |
|---|---|---|
| `Asimov.Conventions` | Owns the analyzers a .NET product uses (SDK CA/IDE, Sonar, Meziantou, Patterns) and their whole configuration: one reference, one `AsimovAnalysisMode`. Injects purpose-named globalconfigs, forces warnings to errors, registers product *contributors*. | in the package README |
| `Asimov.TestConventions` | The test layer: adjusts the generic rules for test code. | in the package README |
| `Asimov.Conventions.Patterns` | Roslyn analyzers for the architectural patterns a product opts into (builder, mapper, …), disabled by default, product names as `asimov_patterns.*` options. | in the package README |

Decided 2026-11-05: product-convention packages keep only product-specific rules; the pattern rules move here one pattern at a time, with their tests and product-free docs.

## 5. Repo layout

```
asimov/
├── .claude-plugin/
│   └── marketplace.json                  ← Claude Code marketplace manifest (§4.1)
├── .agents/
│   └── plugins/
│       └── marketplace.json              ← Codex marketplace manifest (§4.1)
├── index.js, package.json                ← the OpenCode entry: both point at the plugin module (§4.2)
├── plugins/
│   └── asimov-plugin/
│       ├── .claude-plugin/
│       │   └── plugin.json               ← Claude Code plugin manifest (§4.2)
│       ├── .codex-plugin/
│       │   └── plugin.json               ← Codex plugin manifest (§4.2)
│       ├── .opencode/plugins/asimov.js   ← OpenCode plugin module: registers skills/ and agents/, runs the context hook (§4.2, §4.7)
│       ├── assets/                       ← the plugin's icon (asimov-icon.svg, its 512 px PNG), named by the Codex manifest's interface
│       ├── hooks/                        ← harness hooks (§4.7)
│       │   ├── hooks.json                ← Claude Code: the run log's six registrations + the two context hooks
│       │   ├── hooks-codex.json          ← Codex (named by its manifest): the two context hooks, each with a commandWindows
│       │   ├── asimov-context            ← the context hook: bash, builtins only; reads asimov.md, injects using-asimov cut to the enabled parts
│       │   ├── run-hook.cmd              ← polyglot shim (cmd finds Git Bash; Unix execs bash)
│       │   ├── run-hook.ps1              ← Codex on Windows: PowerShell side of the shim
│       │   └── scripts/asimov-log.ps1    ← the log writer; never a skill or a model
│       ├── (commands/)                   ← slash commands (§4.3), Claude Code only; none ship, the folder exists only when one does (conventions-check.md, not built yet, would go here)
│       ├── agents/                       ← subagent shells (§4.4): identity + harness fields, method in a role skill
│       │   ├── giskard-the-dotnet-developer.{md,toml}   ← .md = Claude Code, .toml = Codex (prototype)
│       │   ├── daneel-the-angular-developer.{md,toml}
│       │   ├── calvin-the-test-author.{md,toml}
│       │   ├── baley-the-code-reviewer.{md,toml}
│       │   └── powell-the-verifier.{md,toml}   ← the verifier (Test stage): runs a built phase against its task specs
│       ├── skills/                       ← skills (§4.6); the harness-portable layer
│       │   ├── asimov-spec/                      ← asimov-skill: the Spec-stage planning run (model-invocable, a repo gate)
│       │   │   ├── SKILL.md
│       │   │   └── agents/openai.yaml            ← Codex metadata: display name, short description, default prompt
│       │   ├── asimov-build/                     ← asimov-skill: the Build-stage run (model-invocable, a repo gate)
│       │   │   ├── SKILL.md
│       │   │   └── agents/openai.yaml
│       │   ├── role-dotnet-builder/SKILL.md      ← role method (Giskard)
│       │   ├── role-angular-builder/SKILL.md     ← role method (Daneel)
│       │   ├── role-dotnet-tester/SKILL.md       ← role method (Calvin)
│       │   ├── role-code-reviewer/SKILL.md       ← role method (Baley); a vs-spec target when given task specs
│       │   ├── role-s102-verifier/SKILL.md       ← role method (Powell)
│       │   ├── persona-poseidon/SKILL.md
│       │   ├── persona-athena/SKILL.md
│       │   ├── persona-hermes/SKILL.md
│       │   ├── pm-advisor/SKILL.md               ← the advisor of the Project frame
│       │   ├── artifact-site-authoring/SKILL.md  ← the documentation site's only writer; runs the script and relays its report
│       │   │   └── scripts/site.ps1          ← scans documentation/, reads the project info, fills the templates, writes the site whole; -Plan/-Check
│       │   ├── asimov-project/                   ← asimov-skill: the Project frame's one entry point; the risk log its first row
│       │   ├── asimov-init/                      ← asimov-skill: the setup, one run for both harnesses (the marker, the Codex shells, conventions, project info, site); SKILL.md + agents/openai.yaml
│       │   └── using-asimov/                     ← the standing context the hooks inject (§4.7): SKILL.md in part blocks, subagent.md beside it
│       ├── artifacts/                    ← one folder per artifact, grouped by where it lands in a product repo (§4.5); definition, template and method files side by side, scripts/ beside them
│       │   ├── documentation/            ← artifacts that land in documentation/
│       │   │   ├── d100-architecture/    ← the D100 artifact: definition, HTML template, authoring method file (2026-11-17)
│       │   │   ├── e100-environments/    ← the E100 artifact: definition, HTML template, authoring method file (2026-11-30)
│       │   │   ├── d101-feature-design/  ← definition, template and method files side by side
│       │   │   │   ├── d101-feature-design-definition.md
│       │   │   │   ├── d101-feature-design-template.html
│       │   │   │   ├── d101-feature-design-authoring.md   ← method file: how to write/change a D101
│       │   │   │   └── d101-feature-design-review.md      ← method file: the D101 gap review
│       │   │   ├── site/                 ← the documentation site (artifact-site-authoring; asimov-init calls it)
│       │   │   │   ├── site-definition.md
│       │   │   │   ├── nav-template.html     ← the nav block every page carries
│       │   │   │   ├── home-template.html    ← the front page
│       │   │   │   ├── section-template.html ← a section or group page and its blocks
│       │   │   │   └── _chrome.css
│       │   │   └── conventions/          ← documentation/conventions/<stack>/README.md (asimov-init)
│       │   │       ├── conventions-definition.md
│       │   │       └── conventions-readme-template.md
│       │   ├── skills/                   ← artifacts that land in .claude/skills/
│       │   │   └── persona-review/       ← the persona review skill artifact (artifact-persona-authoring)
│       │   │       ├── persona-review-definition.md
│       │   │       └── persona-review-template.md
│       │   ├── root/                     ← artifacts that land at the product repo's root
│       │   │   └── asimov-md/            ← the asimov.md marker (asimov-init); the context itself is skills/using-asimov
│       │   │       ├── asimov-md-definition.md
│       │   │       └── asimov-md-template.md
│       │   ├── dot-asimov/               ← artifacts that land in the product repo's .asimov/ (gitignored working state)
│       │   │   ├── asimov-log/           ← the run log (§4.7): one line per harness event
│       │   │   │   └── asimov-log-definition.md
│       │   │   ├── asimov-plan/          ← Spec stage (2026-11-17): one plan file, .asimov/plans/<slug>.md, the whole specification; rendered into the S101 + S102s
│       │   │   │   ├── asimov-plan-definition.md              ← the bar is what it renders to; the Foundation realises the architecture
│       │   │   │   ├── asimov-plan-template.md                ← the S101 header + tree, the six plan sections, one section per task
│       │   │   │   ├── asimov-plan-authoring.md               ← method file: cut a design into one plan, in one pass; the writer's brief
│       │   │   │   ├── asimov-plan-validation.md              ← method file: every S101 and S102 row on the rendered form; the script's specification
│       │   │   │   ├── asimov-plan-view.md                    ← method file: the plan view a person reads in chat
│       │   │   │   └── scripts/                               ← plan-lib.ps1 (parser + renderer), validate-plan.ps1 (the one check), render-plan.ps1 (the S101 + S102s and the approval)
│       │   │   ├── s101-implementation-plan/  ← the S101: the plan part as the build consumes it, rendered, never hand-written
│       │   │   │   ├── s101-implementation-plan-definition.md
│       │   │   │   └── s101-implementation-plan-template.md   ← graph in frontmatter, body by section; the validator's schema
│       │   │   ├── s102-task-spec/       ← the S102: one task for one builder, rendered from the plan's task section
│       │   │   │   ├── s102-task-spec-definition.md
│       │   │   │   └── s102-task-spec-template.md             ← header from the task line + the yaml block; five sections
│       │   │   └── s101-ledger/          ← Build stage: the run state of one plan, beside the rendered S101, never committed
│       │   │       ├── s101-ledger-definition.md
│       │   │       ├── s101-ledger-template.md
│       │   │       ├── s101-ledger-operations.md              ← method file: the build ledger: start, position, record, close
│       │   │       └── scripts/ledger.ps1                     ← the ledger operations as one script, run inline by asimov-build
│       │   └── project/                  ← artifacts that land in the product repo's project/ (the Project frame, §3)
│       │       ├── risk-log/             ← the risk log: definition, template and method files (the page at project/risk-log.html)
│       │       │   ├── risk-log-definition.md
│       │       │   ├── risk-log-template.html
│       │       │   ├── risk-log-authoring.md     ← method file: the risk log's only writer: what was said to one change
│       │       │   ├── risk-log-view.md          ← method file: the risk log's fixed 80-column view; writes nothing
│       │       │   └── scripts/risk-log.ps1      ← reads, renders, checks and writes project/risk-log.html (PowerShell 5.1 and 7); risk-log.Tests.ps1 beside it
│       │       └── project-info/         ← the project info: definition, template and method file (the page at project/info.html)
│       │           ├── project-info-definition.md
│       │           ├── project-info-template.html
│       │           ├── project-info-authoring.md ← method file: the project info's only writer: the answers to one change file
│       │           └── scripts/project-info.ps1  ← renders, reads back and writes project/info.html; -Read/-Apply/-Render (PowerShell 5.1 and 7)
│       ├── contracts/                    ← stage handoffs (§4.5): what one stage's output must contain for the next to consume it
│       │   └── design.md                 ← what a design must contain; nothing about its readers
│       ├── resources/                    ← building blocks shared across artifacts (§4.5)
│       │   ├── diagrams/                 ← standard diagram notations
│       │   │   ├── README.md             ← routing table: intent → diagram type
│       │   │   ├── sequence-template.svg
│       │   │   ├── activity-swimlane-template.svg
│       │   │   ├── state-machine-template.svg
│       │   │   └── flowchart-template.svg
│       │   ├── deck/                     ← the slide-deck skeleton (§4.5): template, token contract, two themes
│       │   │   ├── README.md
│       │   │   ├── deck-template.html
│       │   │   └── themes/               ← asimov.css, light.css
│       │   └── figures/                  ← the drawing language of an illustration (§4.5): glyphs + seven patterns
│       │       ├── README.md             ← figure or diagram; routing: what the reader must see → pattern
│       │       ├── glyphs.svg
│       │       └── <pattern>-template.svg ← scene, track, map, grid, page, roster, terminal
│       └── processes/                    ← delivery-model corpus pm-advisor reads (§4.6); generated export — not edited here
│           ├── README.md                 ← meta-entry: vocabulary + draft caveat
│           ├── delivery-model-framework.md  ← the map
│           ├── selection-guide.md · disciplines.md · cross-cutting-layers.md
│           ├── phases/                   ← proposal, scoping, development, operations
│           ├── approaches/               ← scrum, kanban, use-case-delivery, prototyping, launch-hyper-care
│           └── disciplines/              ← 28 discipline pages
└── documentation/
    ├── D100-Asimov-architecture.md       ← this file
    ├── model-choice.md                   ← which model runs which command/subagent (§7.3); maintainer standard, outside install scope
    ├── ai-transition-levels-and-zones.md ← the Levels & Zones vocabulary Asimov uses (L0–L5, Z1–Z3, the nine L3 stages)
    ├── index.html                        ← rendered landing page (this repo eats its own asimov-init output)
    ├── _chrome.css                       ← rendered site chrome (copy of artifacts/documentation/site/_chrome.css)
    ├── features/
    │   └── D101-*.html                   ← one D101 per artifact or role family: design-stage (asimov-skills, skills, mechanisms), subagents, personas, asimov-init, website, artifact-maturity
    └── research/                         ← research notes behind the decisions in this doc
```

The diagram shows the full intended shape. What exists today: the two Design-stage asimov-skills, the setup asimov-skill `asimov-init` (one file for both harnesses since 2026-11-12, when it absorbed the `/asimov-init` command and the Codex-only `codex-asimov-init` skill) with the two Codex manifests (§4.1, §4.2), the five subagents as role skills plus shells (Giskard, Daneel, Calvin, Baley, Powell), the two D101 method files, the persona review layer (the `artifact-persona-authoring` skill, the three standard persona skills, and the persona definition + template), the HTML D101 template, the four diagram templates, the site templates, and the `pm-advisor` skill over the Delivery Model corpus in `processes/`. Also there, as of 2026-10-02: the whole Spec workflow — the design contract `contracts/design.md` with the D101 definition's §3.1, the two Spec-stage definitions and templates under `artifacts/dot-asimov/s101-implementation-plan/` and `artifacts/dot-asimov/s102-task-spec/`, the five S101/S102 method files (skills until 2026-11-13), and the `asimov-spec` asimov-skill with its Codex metadata. Also there, as of 2026-10-07: the Build workflow — the ledger definition and template under `artifacts/dot-asimov/s101-ledger/`, `s101-ledger-operations.md` with its script and the `role-s102-verifier` skill, the Powell shells, the vs-spec target in `role-code-reviewer`, and the `asimov-build` asimov-skill with its Codex metadata. Also there, as of 2026-10-30: the Project frame's first artifact, the risk log — its definition and template under `artifacts/project/risk-log/`, `risk-log-authoring.md` with its script `scripts/risk-log.ps1`, `risk-log-view.md`, and its row and section in `asimov-project`. Also there, as of 2026-11-10: the Project frame's second artifact, the project info — its definition and template under `artifacts/project/project-info/`, `project-info-authoring.md` with its script, its row and section in `asimov-project` — and the documentation site as a skill, `artifact-site-authoring` with `scripts/site.ps1` and the four site templates under `artifacts/documentation/site/`, which `asimov-init` calls for its site target. Not built yet: the `/conventions-check` command file. A product repo gains `specs/<slug>/` the first time `asimov-spec` runs in it, and `S101-<slug>.ledger.md` beside the plan the first time `asimov-build` does. It gains `project/`, beside `documentation/` and `specs/`, the first time `asimov-project` writes a page in it.

## 6. Distribution & install

| Aspect | How it works |
|---|---|
| Repo | Public GitHub repo `asimov`, MIT-licensed, owned by Context&. |
| Install | `/plugin marketplace add <owner>/asimov` once per developer. Claude Code reads `.claude-plugin/marketplace.json` from the default branch; the plugin entry in it points at the `latest` tag. |
| Install (Codex) | `codex plugin marketplace add <owner>/asimov` once per developer, then `codex plugin add asimov-plugin@asimov-marketplace`. Codex reads `.agents/plugins/marketplace.json`; its plugin entry points at the same `plugins/asimov-plugin/` folder. |
| Update | `/plugin marketplace update asimov-marketplace` refreshes the local cache to the newest release. No auto-update; releases are announced on the GitHub releases page. |
| Update (Codex) | `codex plugin marketplace upgrade asimov-marketplace` refreshes the Git marketplace snapshot to the newest release, then start a new session. No auto-update. |
| Auth | None for the public repo. Local development installs from a clone with `/plugin marketplace add <path-to-clone>`. |
| Auth (Codex) | None for the public repo. Local development installs from a clone with `codex plugin marketplace add <path-to-clone>`. |
| Versioning | Releases are semver majors (`1.0.0`, `2.0.0`, …) cut by the release workflow, which stamps `plugin.json` on a tag-only commit and moves the `latest` tag. Any release may change a bar or a template. |

There is no production deployment to provision — the toolkit is a developer tool consumed by Claude Code and Codex, not a runtime service.

## 7. Architectural patterns

### 7.1 Slash command shape

A command is a markdown file with YAML frontmatter + prompt body:

- **Frontmatter** declares the model (e.g. `model: claude-opus-5-5` + `effort: xhigh`), tool restrictions, and any runtime hints CC honours.
- **Body** is the prompt that runs against the model.

The exact prompt text and interview heuristics are implementation detail; they live in the command file itself and are designed against the relevant `features/D101-<feature>.html`.

**Asimov-skill shape.** The same frontmatter + body, in `skills/asimov-<name>/SKILL.md` instead of `commands/`, with `agents/openai.yaml` beside it for Codex. Every asimov-skill is model-invocable since 2026-11-13; the stage skills gate on `asimov.md` in their Step 00, `asimov-init` on its write plan. `disable-model-invocation: true` and `policy.allow_implicit_invocation: false` remain the two switches for a skill the model must never start; none carries them. Claude Code binds `model`/`effort` and substitutes `${CLAUDE_PLUGIN_ROOT}`; Codex ignores the model and substitutes nothing, so in Codex the skill derives the plugin root from its own file path, verifies it by reading a known file, and searches the plugin cache if that fails (the method of `features/D101-codex-support.html` §6.2; never a `..` path, which Codex resolves from the working directory). The body is the conversation only: every method is the artifact's method file, read by path (§4.5), and the S102 shape check is a script, with the harness's generic read-only agent (`Explore` in Claude Code) only as the no-PowerShell fallback, never an Asimov-named one. Decided 2026-10-01 (`features/D101-spec-stage.html` §4.7); the Design stage moved to the same shape on 2026-10-02 (`features/D101-design-stage.html`), the persona commands became the `artifact-persona-authoring` skill the same day, and `/asimov-init`, the one remaining command, became the asimov-skill `asimov-init` on 2026-11-12, so no slash command ships.

### 7.2 Subagent shape

A subagent is a markdown file under `agents/` with frontmatter that declares model and, where the role needs it narrowed, a tool budget (today only the reviewer does; the builders and the tester inherit the full set). Subagents differ from slash commands in two ways:
- **No human in the loop during execution.** A slash command interviews; a subagent runs to completion and returns a report.
- **Output contract is explicit.** Subagents emit either code/tests (build subagents) or a structured finding report (the reviewer, and the planned validator).

#### 7.2.1 The convention-overlay mechanism (shared)

All the shipped subagents share one mechanism; this subsection is its canonical description, referenced by the per-feature D101s instead of being re-derived in each (hard rule 3).

- **Reusable core, local overlay.** Each subagent's repo-independent *base info* follows a shared six-field skeleton — **Role, Stack competence, Reads, Workflow, Boundaries, Output** — and lives in its **role skill** (`skills/role-<stack>-<role>/SKILL.md`, §4.6), which travels with the plugin and is what every harness reads; the agent file is a shell that preloads it. The active product repo's conventions are a local overlay loaded at run-time, applied on top of the base.
- **One canonical entry file per stack, by exact path.** A subagent reads `documentation/conventions/<stack>/README.md` (e.g. `dotnet/`, `angular/`, `test/`). That README `@`-references every convention file in its stack; the subagent reads each referenced file itself — the Read tool does **not** auto-expand `@`-imports, so the README is a load-bearing read-list, not a transclusion. A convention file the README doesn't reference is invisible.
- **Flag, don't guess.** Where a convention is missing (**gap**), the subagent proceeds on base competence and flags the uncovered choice. Where the task contradicts a convention (**conflict**), it stops and flags rather than silently picking a side. Each non-trivial decision **cites** the convention file that backed it.
- **Asimov-canon personas mapped to Accelerate roles.** Subagent *kinds* follow the Accelerate multi-agent roles — *planner / builder / tester / reviewer* (see §4.4). The persona names are Isaac Asimov canon; the file name combines persona + role (`giskard-the-dotnet-developer`) so identity and auto-delegation discoverability live in one identifier.

Two subagents add a **Target** field on top of this base — the changeset they work on, a branch-vs-base diff: the **tester** (Calvin) authors tests only for what the diff touched, and the **reviewer** (Baley) reviews only what it touched. The reviewer further differs in a way no build subagent does: it is **read-only and verdict-free** (it reports findings; it never edits code or approves it — reviewer ≠ author, §3). The shared overlay-reading and flag-don't-guess behaviour is otherwise identical.

### 7.3 Frontmatter-declared models

Every command and subagent declares its model in frontmatter. An asimov-skill declares none (since 2026-11-19): it is a conversation the model may start, so it runs on the session's model, which the person chose, and passes a model only on the agent calls it makes (`model-choice.md` §1.3). For a command or a subagent, two consequences:

- The model in the command/subagent file is the **runtime source of truth**.
- `documentation/model-choice.md` is the **human-readable index** of those declarations — the canonical reference for "which model runs which step".

Keeping them in sync is enforced by CI: the PR workflow (`.github/workflows/Asimov-PR.yml`) fails when a command's or subagent's `model:` has no matching row in `model-choice.md`, and when a skill declares a `model:` or an `effort:` (§10, Q1).

### 7.4 Definitions, templates and contracts as the run-time source of truth

The definitions and templates under `artifacts/` are read both by humans and by commands. Commands embed the relevant document by reference at run-time, not as a frozen copy in the prompt — so updating `d101-feature-design-definition.md`, `s101-implementation-plan-definition.md` or `s102-task-spec-definition.md` immediately changes the bar every command applies. Same for the D101/S101/S102 templates, and for the stage contracts under `contracts/`: `contracts/design.md` is read by path by `asimov-spec` and the Spec-stage method files, so a change to what a design must contain reaches every plan on the next run. In Codex, where the plugin-root variable is not substituted in skill text, `asimov-spec` derives the plugin root from its own path the way `asimov-init` does (`features/D101-codex-support.html` §6.2) and hands a method file's absolute path to its writer; a method file names its siblings by file name and anything else as `<plugin-root>/…`, three folders above it, and its scripts derive the root four folders above themselves, so nothing in them is substituted. The standing context goes one step further since 2026-11-13: it is not read from the repo at all but injected from the plugin by the context hook (§4.7), so a plugin update changes what every marked repo is told with no run. Commands and skills name those files by path under `${CLAUDE_PLUGIN_ROOT}`, which Claude Code substitutes at run-time. Codex substitutes nothing and resolves a relative path from the working directory, so a skill running in Codex cannot rely on the variable: `asimov-init` derives the plugin root from its own file path instead (see [`features/D101-codex-support.html`](features/D101-codex-support.html)).

This is the analogue of a product repo's `conventions/` — the standard everything in the codebase aligns to. The pattern: one canonical doc, many consumers, change in one place.

### 7.5 Repo-scoped output

Asimov-skills and commands write into the **active product repo's working tree**, not into the toolkit repo. `asimov-design` produces `documentation/features/D101-<slug>.html` in whichever product repo the developer is currently working in — once at the end of its business-design phase, again at the end of its technical-design phase (§4.3). The toolkit itself is read-only from a runtime perspective.

## 8. Cross-cutting mechanisms

### 8.1 Model selection

Per §7.3. Model name resolution and execution belong to CC. The toolkit declares; CC dispatches.

### 8.2 Configuration & secrets

None per developer. No API keys, no environment variables, no per-repo wiring. The marketplace install is the only configuration touchpoint, and it uses CC's existing GitHub credentials.

### 8.3 Lifecycle independence

Toolkit updates flow via `/plugin marketplace update` (Claude Code) or `codex plugin marketplace upgrade` (Codex, §6), not by merging into product repos — the load-bearing reason the toolkit is a **separate repo**. Templates, slash commands, and subagent prompts move on their own cadence; bundling them into a product repo would drag every product release through every tooling iteration.

Alternatives considered: (a) co-locate the toolkit in a product repo's `.claude-plugin/` — rejected because the toolkit serves multiple systems and tooling updates shouldn't churn any single product's release pipeline; (b) one toolkit repo per system — rejected because the L3 workflow is one contract across systems; per-system forks would diverge.

### 8.4 Reusability

Asimov-skills, slash commands, subagents, definitions, and templates avoid baking in product-specific names beyond what is load-bearing — reusability across products and organisations is a goal, not a hope (§8.3). Path conventions (e.g. `documentation/features/`) are acceptable shared conventions; product entity names are not.

### 8.5 Failure modes (system-wide)

Failure modes specific to a single command or subagent live in that feature's D101. System-wide:

| Failure | Surface | Recovery |
|---|---|---|
| `/plugin marketplace add` fails — no GitHub access | CC reports the network or auth error | Developer checks that Claude Code can reach GitHub; the repo itself is public |
| Manifest typo (`marketplace.json` / `plugin.json`) breaks install | Install fails silently or with a generic schema error | CI parses both manifests and checks the plugin name agrees (`.github/workflows/Asimov-PR.yml`, Q2) |
| Command declares a model CC doesn't recognise | CC errors at invocation | Update frontmatter + `model-choice.md` together |
| Template or definition file missing | Command fails partway, reports missing path | Update the command's reference path; bump toolkit version |
| Stale CC install — change committed, developer hasn't updated | Old command behaviour | `/plugin marketplace update`; no auto-update by design |
| CC itself unavailable | All commands fail | Developers fall back to writing D101/S101/S102 by hand against the templates. No degraded mode in the plugin. |

## 9. Not yet built

Planned components that slot into the structure above when added:

| Item | Adds to layout |
|---|---|
| `/conventions-check` slash command | `plugins/asimov-plugin/commands/conventions-check.md` |
| The A100 scoping and planning report, the first artifact that is a deck (decided 2026-10-27; its template builds on `resources/deck/`) | `plugins/asimov-plugin/artifacts/documentation/a100-scoping-report/` (definition + template), a skill over the deck resource; `documentation/A100-*.html` in a product repo |
| The remaining pattern rules of `Asimov.Conventions.Patterns` (repository, service, function, view model, composition root, layering, tests) and the drift guard `ASV0002` | `packages/src/Asimov.Conventions.Patterns/<Pattern>/`, `packages/src/Asimov.Conventions/build/Asimov.Conventions.targets` |

**The D101 §7 boundary is settled by the S102 definition.** §7 Implementation was the *interim* home for code-grounded build-readiness notes (project layout, reuse-vs-new, method-level wiring). That is S102 content (`s102-task-spec-definition.md` §3): a feature that has an S101 marks §7 N/A and points at its `specs/<feature-slug>/` folder. §7 stays in the template for repos and features not yet on the Spec stage (`d101-feature-design-definition.md` §4.8). Research and decisions: `documentation/research/S101-S102-spec-stage-research.md`.

**The `.asimov/` plan and specs folders are a lockstep literal.** `.asimov/plans/<slug>.md` (with its gitignored siblings `<slug>.design.md` and `<slug>.review.md`) is written by `asimov-spec` through the plan writer and the two scripts of `artifacts/dot-asimov/asimov-plan/`; `.asimov/specs/<slug>/`, with `S101-<slug>.md`, `S102-<slug>-NNN-<task>.md` and `S101-<slug>.ledger.md`, is written by `render-plan.ps1` and `ledger.ps1` and read by `asimov-build`, `s101-ledger-operations.md` and the three scripts, which derive the repo root from the `.asimov/plans/` or `.asimov/specs/` segment of the path; `.gitignore`, the init entry point (which writes `.asimov/` into a product repo's `.gitignore`) and `CLAUDE.md` hard rule 9 name them too. A fork that moves them changes all of these (hard rule 9). The specs moved from `specs/<slug>/` (committed) to `.asimov/specs/<slug>/` (working state) on 2026-11-17, with the plan artifact: a specification is rewritten many times in a day and the code it led to is the record, so neither the plan, the specs nor the ledger is committed any more, and each phase's commit message carries the one-line review and verification results instead. `specs/project-management-risk/` under this repo's root is the risk log's plan from before that date, kept as history.

**The Build workflow was built from `D101-build-stage.html`** (2026-10-07), the first D101 written after the Spec stage's first real run, as that run's OOS1–OOS3 asked. Untried on a real plan.

## 10. Open architecture questions

| # | Question | Decider | Resolution path |
|---|---|---|---|
| Q1 | Are command-frontmatter model declarations and `documentation/model-choice.md` kept in sync by review discipline, or by a small CI lint? | alb (Context& lead) | **Resolved 2026-09-15:** by CI. `.github/workflows/Asimov-PR.yml` fails the PR when a `model:` has no matching row (hard rule 2). |
| Q2 | Should the marketplace lint its manifests (`marketplace.json`, `plugin.json`) before merging changes to the default branch? Manifest typos break install silently. | alb (Context& lead) | **Resolved 2026-09-15:** yes. The same workflow parses both manifests and checks the plugin name agrees (hard rule 1). |
| Q3 | Where does the D101 template's structure live as the single source of truth — in product repos or in `asimov`? Keeping it in both risks drift. | alb (Context& lead) | Observe drift over the first stretch of real use, then decide |
| Q4 | Model versions are pinned per command (e.g. `claude-opus-5-5`). What's the upgrade ritual when CC ships a new model or retires a current one — single PR bumping all commands, or per-command rollout? *First bump (4.7 → 4.8) was done as a single PR (this file + model-choice.md + the D101 + frontmatter together); the second (Opus 4.8 → 5.5, Sonnet 4.6 → 5.5, every pin, 2026-10-02) the same way; since 2026-11-19 only the agent shells and the tier table carry a pin, the entry points none — provisional precedent; formalise vs. CI lint still open (see Q1).* | alb (Context& lead) | Decide whether to formalise the single-PR ritual / add a CI lint |
| Q5 | The S102 verification subagent produces a report that has to land somewhere reviewable on a PR. Is the toolkit's job to format the report, or just to produce structured output for an external poster? | alb (Context& lead) | **Resolved 2026-10-07:** the ledger. Powell's and Baley's reports go verbatim into `S101-<slug>.ledger.md`, which is committed with each phase, so the PR carries them; no poster, no format beyond the ledger's (`features/D101-build-stage.html` §4.5). |
| Q6 | How is the toolkit itself tested before a release? Manual run-through of each D101's acceptance criteria by a developer ≠ the author, or something more automated? No T100 / T101-equivalent exists yet. | alb (Context& lead) | Author T100 / T101 alongside the next commands; today, manual AC run-throughs by a reviewer ≠ author. |
| Q7 | A D101 goes to the business approver together with an **estimate** — that's why sign-off waits for the technical design (`d101-feature-design-definition.md` §2.3). The D101 has no place for one today. Does the estimate belong in §1 / a new section, in the S101 (which carries the task graph and the model tiers, so it is the natural neighbour), or outside the documents entirely? | alb (Context& lead) | Observe over the first few phase-C run-throughs where the estimate actually gets written down, then decide |

## 11. References

**Repo docs:**
- [`features/D101-design-stage.html`](features/D101-design-stage.html) — the Design stage: the D101 artifact, its two asimov-skills and two skills, phases and axes, accepted deviations, review handoff
- [`features/D101-subagents.html`](features/D101-subagents.html) — the five subagents: role skills, per-harness shells, the convention overlay
- [`features/D101-codex-support.html`](features/D101-codex-support.html) — Codex support: the second manifest pair and the derived plugin root (its Codex-only setup skill `codex-asimov-init` was folded into `asimov-init` on 2026-11-12)
- [`features/D101-spec-stage.html`](features/D101-spec-stage.html) — the Spec stage: the two asimov-skills, the five artifact methods (skills then, method files since 2026-11-13), the gate, the two artifacts (describes the 2026-10-02 shape; the 2026-10-05 re-basing on `contracts/specification.md` is recorded in CLAUDE.md *Current state* until the D101 is rewritten)

**Definitions and templates:**
- `plugins/asimov-plugin/artifacts/documentation/d101-feature-design/d101-feature-design-definition.md` — Design-stage bars (business-complete §8a, gap-free §8b)
- `plugins/asimov-plugin/artifacts/dot-asimov/asimov-plan/asimov-plan-definition.md` — Spec-stage plan file (the whole specification, rendered to the S101 + S102s)
- `plugins/asimov-plugin/artifacts/dot-asimov/s101-implementation-plan/s101-implementation-plan-definition.md` — Spec-stage plan bar (dispatch-ready)
- `plugins/asimov-plugin/artifacts/dot-asimov/s102-task-spec/s102-task-spec-definition.md` — Spec-stage task bar (buildable blind)
- `plugins/asimov-plugin/contracts/design.md` — what a design must contain before the Spec stage plans from it (stage contract; research in `documentation/research/design-contract-research.md`)
- `plugins/asimov-plugin/contracts/specification.md` — what a specification must contain before the Build stage runs from it, and the spec/builder line (stage contract; research in `documentation/research/specification-contract-research.md`)
- `plugins/asimov-plugin/contracts/architecture.md` — what an architecture must contain before a feature is planned into the product (stage contract, 2026-11-17; research in `documentation/research/architecture-contract-research.md`)
- `documentation/model-choice.md`
- `plugins/asimov-plugin/artifacts/documentation/d101-feature-design/d101-feature-design-template.html`
- `plugins/asimov-plugin/resources/diagrams/` — the four standard diagram notations a D101 diagram may use (`README.md` is the routing table)
- `plugins/asimov-plugin/resources/deck/` — the slide-deck skeleton and its two themes (`README.md` says how a deck is built and where a theme is found)
- `plugins/asimov-plugin/resources/figures/` — the glyphs and the seven figure patterns an illustration is drawn from (`README.md` is the routing table)
- `plugins/asimov-plugin/artifacts/documentation/site/` (the nav, home, section and document templates + `_chrome.css`) (documentation site)
- `plugins/asimov-plugin/artifacts/root/asimov-md/asimov-md-template.md` + `plugins/asimov-plugin/artifacts/documentation/conventions/conventions-readme-template.md` (`asimov-init` repo bootstrap)
- `plugins/asimov-plugin/artifacts/dot-asimov/s101-implementation-plan/s101-implementation-plan-template.md` + `plugins/asimov-plugin/artifacts/dot-asimov/s102-task-spec/s102-task-spec-template.md` (Spec-stage templates)

**External framework references:**
- *AI Transition — Levels & Zones* (Context&) — L0–L5 / Z1–Z3 framework, L3 pipeline stage names; the part Asimov uses is summarised in `documentation/ai-transition-levels-and-zones.md`
- Claude Code plugin / marketplace documentation (Anthropic) — runtime contract for `.claude-plugin/*.json` shapes
- Codex plugin documentation (OpenAI) — runtime contract for `.agents/plugins/marketplace.json` and `.codex-plugin/plugin.json` shapes
