# ai-code-copilot

[中文说明](README-CN.md)

> **Context First, Harness Enables, Code Follows.** An AI coding collaboration framework for multi-stack software projects.
>
> AI makes code easier to generate. ai-code-copilot makes context, harnesses, and feedback loops explicit, reviewable, and reusable.

## What’s New in 0.2.5

- **Small edits stay lightweight.** For an internal field or a local label, check its direct usages, make the change, and run the relevant check. Public API and database contracts still use Full SDD.
- **Follow the project’s conventions.** Trace the affected callers and boundaries before changing behavior. Write comments in the language used by the project or module and explain the constraint or reason that matters.
- **Log what helps diagnose a failure.** Reuse the existing logger and fields. At the handling boundary, include the operation, failure stage, and useful correlation or error details. Java guidance now assigns responsibility for logging an exception to one boundary.

## What’s New in 0.2.4

**Find the right test command in the right directory.** On first initialization, `/init` lists each detected module with its working directory and suggested commands. Use the module’s own scripts, CI, or contributor instructions when present. On the Go monorepo fixture, `go test ./...` fails from the repository root and succeeds from the listed `services/api` directory.

- **Predictable workflows.** `propose`, `apply`, and `fix` load the current Compact or Full SDD workflow. Promotion preserves the original contract and evidence. Historical Quick Full records remain readable, and coverage targets come from project rules or the test spec.
- **Less repetition in records and handoffs.** Quick Cards reference their existing goal and acceptance criteria. `finish` can reuse CI or review evidence for the same commit, target base, and acceptance item, with fresh verification for gaps or changed revisions.
- **Tested on Codex and Claude Code.** Both local installations passed the framework check and 23 offline cases. In one synthetic Python monorepo, all three Claude CLI variants passed two tests, and the candidate used one fewer tool call than 0.2.3. In Claude Desktop, the native run recovered from a wrong-directory failure, while both framework variants passed on the first attempt. Codex’s baseline and candidate had the same command count. [Evaluation details](changes/harness-workflow-alignment/log.md)

## What It Is

ai-code-copilot is an AI coding collaboration framework for **Codex** and **Claude Code**. It is not a runtime application. It installs prompts, rules, agents, hooks, templates, and scripts into `~/.codex/ai_code_copilot/` or `~/.claude/ai_code_copilot/`.

The framework helps you build a human-agent engineering loop: clarify the goal first, write a spec, define the tests/logs/rules/feedback that the agent can see, then let the agent execute, observe, tune, review, finish, and archive the change with evidence.

## Problems It Solves

| Typical AI assistance | ai-code-copilot |
|----------------------|-----------------|
| Ask AI to change code; requirements, boundaries, and acceptance stay scattered in chat | Quick Cards and Specs capture goals, scope, acceptance, and risks before code changes |
| Each session has to rediscover project commands, architecture, and domain rules | `/init` records stack detection, build/test commands, architecture, and domain rules as project context |
| A fix ends with "should work"; reviewers lack evidence to trust it | Each change leaves test commands, log entry points, PR evidence, and verification output |
| Lessons stay in the session; similar work starts from zero again | `/archive` turns decisions and pitfalls into knowledge; repeated lessons can become rules, templates, or packs |

## Core Features

- **Model-first activation**: ordinary low-risk coding stays native; explicit lifecycle intent or material risk triggers automatic activation.
- **Spec-driven work**: Compact SDD uses a Quick Card, and Full SDD requires a confirmed Spec.
- **Project-local context**: `/init` captures stack, commands, architecture, and domain rules in `.ai_code_copilot/`.
- **Harness Engineering**: tests, logs, rules, reviews, and knowledge form an agent-visible feedback loop.
- **Loop Engineering**: each change declares a compact Goal Contract: Goal, Done Signal, Guardrails, Fallback, and Memory.
- **DDD-lite Domain Check**: complex business changes record Language, Boundary, Invariants, State Transitions, and Owner without forcing a full DDD structure.
- **Progressive complexity**: Native for routine work, Compact or Full SDD after activation, and a roadmap for Complex work.
- **Layered rules**: core collaboration rules stay in `rules/`; stack-specific practices live in Java/Go/Python/Frontend packs.
- **Context-budget policy**: SessionStart injects only L0 safety and summaries; commands load rules, packs, and knowledge on demand.
- **Two-stage review**: first check implementation against the spec, then review code quality.
- **Knowledge flywheel**: project experience is archived into knowledge files and reused later.
- **Audit trail**: Compact SDD records evidence in `quick-card.md`; other modes use `log.md` and summaries.
- **Safety rails**: money, permission, and state-transition changes require human confirmation.

The framework definitions are in [`docs/harness-engineering.md`](docs/harness-engineering.md) and [`docs/loop-engineering.md`](docs/loop-engineering.md).

## Rule Layers

ai-code-copilot does not merge every language rule into one generic prompt. Common collaboration and safety rules live in `rules/`; stack-specific guidance lives in `packs/`.

| Layer | Responsibility | Examples |
|-------|----------------|----------|
| Core rules | Collaboration workflow, verification, common safety, GitHub metrics, domain boundaries | `rules/coding-style.md`, `rules/security.md`, `rules/commit-convention.md`, `rules/github-metrics.md` |
| Tech pack | How to code, test, and structure a specific stack | `packs/java-spring/`, `packs/go/`, `packs/python/`, `packs/frontend-react/` |
| Project rules | A business project's own architecture, commands, and domain rules | `<project>/.ai_code_copilot/rules/` |

`/init` detects the project stack and copies core rules plus matching pack rules into `.ai_code_copilot/rules/`.

## Context Management

The context-budget policy is split across four layers:

| Layer | Files | Responsibility | Not responsible for |
|-------|-------|----------------|---------------------|
| Hook | `hooks/hooks.json`, `hooks/session-start` | Wake the framework, inject L0 safety, warn about stale context, show active-change summaries | Command-level routing or loading packs/knowledge |
| Workflow | `agents/router.md`, `agents/workflows/` | Route commands and load the relevant workflow | Machine-maintained state |
| Templates | `changes/templates/*.md` | Long-lived document structure and review gates | Runtime facts |
| State | `.ai_code_copilot/.copilot-state.json` | `frameworkVersion`, `frameworkCommit`, matched packs, sync timestamps, context freshness | User workflow preferences |

For Compact SDD, SessionStart reads validated metadata from `quick-card.md`; other modes use `summary.md`. If the applicable source is malformed, SessionStart falls back to a warning and the command flow reads the full change documents later. Log compression thresholds are configurable in `.ai_code_copilot/config.json` under `logCompression`. Python 3 is required for automatic hook registration and the pre-tool guardrail. Without it, installation reports degraded capability and requires Python installation followed by reinstall. An already configured SessionStart can still emit L0 safety rules without freshness and active-change summaries.

**Codex input note:** type command names without a leading slash, such as `finish <change>` or `archive <change>`. 不要输入 /archive in Codex: the client treats it as "archive this session" before ai-code-copilot can handle it. If `/finish` is intercepted or ignored, use `finish <change>` instead.

## Workflow Map

```mermaid
flowchart LR
    subgraph Init ["  Init"]
        direction TB
        I1["Detect stack<br/>Java / Go / Python / Frontend"]
        I2["Scan project structure<br/>modules and layers"]
        I3["Create config dir<br/>.ai_code_copilot/"]
        I1 --> I2 --> I3
    end

    subgraph Gears ["  Core workflow"]
        direction TB
        Brain["/brainstorm<br/>design exploration"]
        Spec["/propose<br/>change proposal"]
        Code["/apply<br/>implementation"]
        Check["/review<br/>two-stage review"]
        Finish["/finish<br/>GitHub handoff"]
        Brain --> Spec --> Code --> Check
        Check --> Finish
    end

    subgraph Side ["  Supporting commands"]
        direction TB
        Fix["/fix<br/>incremental fixes"]
        FixCI["/fix-ci<br/>CI repair loop"]
        Test["/test<br/>TDD testing"]
        Debug["debugging<br/>four-phase workflow"]
    end

    subgraph Final ["  Archive"]
        direction TB
        Archive["/archive<br/>knowledge capture"]
        Knowledge["knowledge/"]
        Archives["changes/archives/"]
        Archive --> Knowledge
        Archive --> Archives
    end

    Init --> Gears
    Check -->|"FAIL"| Fix
    Fix --> Check
    Gears --> Side
    Gears --> Final

    classDef gear fill:#5BA55B,stroke:#3D8B3D,color:#fff,font-size:14px
    classDef side fill:#5DADE2,stroke:#2E86C1,color:#fff,font-size:14px
    classDef final fill:#9B59B6,stroke:#7D3C98,color:#fff,font-size:14px
    classDef init fill:#F5A623,stroke:#D4891A,color:#fff,font-size:14px

    class Brain,Spec,Code,Check gear
    class Finish gear
    class Fix,FixCI,Test,Debug side
    class Archive,Knowledge,Archives final
    class I1,I2,I3 init
```

## Progressive SDD Runtime

The runtime is **Model-first**. The model handles ordinary, bounded, low-risk implementation, debugging, refactoring, testing, documentation, discussion, and read-only analysis through its native capabilities. It does not load ai-code-copilot merely because code is involved.

For a small local edit such as changing a private field or fixing a label, check its direct usages, make the edit, and run the relevant check. Native work needs no Quick Card, Spec, or work Issue. Changing a public API field or database contract follows Full SDD even if the edit touches one file.

Automatic activation occurs when the user explicitly asks for a lifecycle action such as init, brainstorm, propose, apply, review, finish, or archive, or when the model detects material security, permission, money, production, deployment, database, public-contract, cross-module, persistence, handoff, or audit risk. After activation, the skill loads the small [`agents/router.md`](agents/router.md), which selects only the required module under `agents/workflows/`.

Native execution is outside the skill. Once activated, Compact SDD and Full SDD are persistence tiers for the same engineering standard—not two quality levels:

| Tier | Record cost | Use when |
|------|-------------|----------|
| **Native** | No framework record | Bounded, low-risk work that does not need lifecycle orchestration or durable evidence |
| **Compact SDD** | One `quick-card.md` | The change needs persistence, a commit/PR, handoff, or auditable review |
| **Full SDD** | design/spec/tasks/test/log/summary as needed | Public contracts, databases, security, deployment, cross-module rules, multiple goals, or residual risk |

Promotion is monotonic: `Native -> automatic activation -> Compact -> Full`, or directly `Native -> automatic activation -> Full`; an active change never auto-downgrades. Native contract, diff, and evidence are copied into the activated record before framework-guided work resumes.

New projects default `githubWorkflow.issuePolicy` to `on-publish`: local edits and commits may proceed, but the work Issue must be resolved before push/PR. Existing project configuration is preserved, but invalid configuration or a missing required `issuePolicy` blocks explicit sync instead of being migrated. Supported policies are `always`, `on-commit`, `on-publish`, and `manual`.

ai-code-copilot is the default delivery orchestrator. Superpowers is an explicit specialist library for focused debugging, verification, review, high-risk TDD, worktree isolation, or intentional parallelism; it is not loaded as a second default workflow stack.

## Progressive Complexity

| Path | When to use | Records |
|------|-------------|---------|
| **Native** | Ordinary low-risk work that can be verified directly | Existing project evidence |
| **Compact SDD** | Activated work within the Compact boundary | `quick-card.md` |
| **Full SDD** | Material risk, work outside the Compact boundary, or multiple delivery or review units | Full records with a confirmed Spec. Add a roadmap for Complex work. |

The authoritative Compact file limit is `tiers.compact.maxFiles` in `config/workflow-policy.json` (currently 5 implementation files). Framework records are excluded from that count. Full risk always overrides size.

On first initialization, the command table gives a working directory per detected module. Use project scripts, CI, or contributor instructions when available. The table provides pack suggestions for other cases.

### Record modes and Issue contract

- **Compact SDD** uses `quick-card.md` as its single record source. The router and workflow policy define eligibility, including executable verification and direct rollback.
- **Full SDD** uses confirmed `spec.md`, `tasks.md`, `test-spec.md`, `log.md` and `summary.md`. When Compact no longer qualifies, preserve its contract and evidence and follow the Full SDD promotion flow.
- **Historical Quick Full** records use `quick-card.md` + `log.md` + `summary.md`. Read the original records when resuming or auditing a historical change.
- At the start, the workflow parses or asks once for `parentIssue`, reads its overall requirement when present, and links the work as a native sub-issue when GitHub supports the relationship.
- At the lifecycle gate selected by `issuePolicy`, the workflow must automatically create one `workIssue`, or validate and reuse the recorded open `workIssue`. New projects use `on-publish`; `manual` never auto-creates.
- Branches must use `type/scope`; commits must use `type(scope): description`.
- When a work Issue exists, `/finish` puts `Closes #<workIssue>` in the PR body. Under `manual` with no supplied Issue, it records an explicit no-Issue delivery and omits closing keywords. A `parentIssue` is referenced only with `Refs #<parentIssue>` and is never closed by the child change.
- `finishMode` controls only PR handoff (`ask`, `auto-pr`, or `manual`).

## Standard Workflow

The Standard flow is the common path for feature work. Example: "Add an order cancellation API."

### 1. `/brainstorm` - Design Exploration

Goal: clarify before implementation.

```text
You: I want to add an order cancellation API.
AI: Which actor cancels the order: customer or admin?
You: Customer.
AI: Should cancellation depend on order status, such as shipped or unpaid?
You: Only unpaid and paid-but-not-shipped orders can be cancelled.
AI: Good. I will compare two implementation options...
```

- Ask one question at a time.
- Prefer multiple-choice questions with a recommendation and reason.
- Read the relevant code and identify current behavior.
- Produce `design-brief.md`.

Hard gate: no confirmed `design-brief.md`, no `/propose`.

### 2. `/propose` - Change Proposal

Goal: write the contract for what will change and how.

- Load `design-brief.md` as input.
- Research the relevant code path with file/class/method references.
- Read `knowledge/index.md` first, score relevant entries, and load at most five matching knowledge files.
- Generate the proposal in three confirmation sections:
  - current code and feature list
  - change scope and risks
  - technical decisions and open questions
- Produce five files:
  - `spec.md`: requirement contract
  - `tasks.md`: implementation plan with file paths and function signatures
  - `test-spec.md`: P0/P1/P2 test strategy and verification commands
  - `log.md`: decision and evidence log
  - `summary.md`: lightweight active-change summary for SessionStart and later command loading

Hard gate: no confirmed spec and tasks, no implementation.

### 3. `/apply` - Implementation

Goal: implement task by task, with evidence after each step.

- Follow `issuePolicy`: record an Issue ID/URL by its lifecycle gate, or an explicit no-Issue contract under `manual`.
- Execute tasks one by one, or in a controlled batch when requested.
- After each task, show verifiable evidence such as build output, test output, or curl results.
- Avoid evidence-free claims such as "should be fine".
- Write decisions, issues, and knowledge discoveries to the current record source: Compact SDD uses `quick-card.md`; Full SDD use `log.md` and `summary.md`.
- Create commits such as `feat(scope): concise description` or `fix(scope): concise description`.

Branches use the strict `type/scope` form. Commit messages use the strict Conventional Commits form `type(scope): description`. Put Issue references in the body or PR.

When a work Issue exists, PRs must use `Closes #<workIssue>` and, when present, `Refs #<parentIssue>` for the parent. Manual/no-Issue PRs omit closing keywords. All PRs must trigger CodeQL and CI and follow `.github/PULL_REQUEST_TEMPLATE.md` so GitHub can collect issue, test, CI, and risk data.

### 4. `/review` - Two-Stage Review and GitHub Readiness

Stage 1: **Spec Compliance** checks the implementation against `spec.md`.

Stage 2: **Code Quality** reviews safety, maintainability, readability, and test quality.

Stage 3: **GitHub Readiness** checks Issue linkage, PR body, test evidence, CI/CodeQL, and metric-friendly metadata.

If Spec Compliance or Code Quality fails, return to `/fix`, then review again. If GitHub Readiness is `NEEDS_INFO`, fill in PR/CI/test evidence before finishing.

When `log.md` grows past the compression threshold, `/review` or `/fix` can move process-only details to `log.archive.md` while keeping commit hashes, verification evidence, review failures, and accepted risks in the active log.

### 5. `/fix-ci` - CI Repair Loop

When GitHub Actions, CodeQL, lint, type checks, tests, or builds fail, paste the full log or provide a workflow run URL. The agent identifies the failed command, reproduces locally where possible, makes the smallest fix, reruns the failing command, and records root cause, verification output, and commit details in `log.md`.

### 6. `/finish` - GitHub Handoff

Goal: verify, push, create a PR, and—when a work Issue exists—close only it with `Closes #<workIssue>`.

- In Codex, trigger this flow with `finish <change>`, `open PR <change>`, or natural language instead of relying on `/finish`.
- Read `.ai_code_copilot/config.json` for `githubWorkflow`.
- Ask and write config on first use when missing.
- `finishMode=ask`: confirm each time.
- `finishMode=auto-pr`: push and create PR automatically.
- `finishMode=manual`: output commands and PR body only. These modes control PR handoff only, not Issue creation.
- PR body includes Summary, Test Evidence, Risk, and AI Collaboration. It includes `Closes #<workIssue>` only when a work Issue exists, and `Refs #<parentIssue>` when a parent exists.
- Record finish results in `quick-card.md` for Compact SDD. Full SDD writes finish evidence to `log.md` and updates `summary.md` to `status: finished`.
- Compact SDD does not require `log.md` or `summary.md`.
- If `Knowledge candidates` exist in `log.md`, ask whether to write them to `knowledge/` now, skip, or continue into archive.
- For Complex sub-projects, generate `log.summary.md` during `/finish` so downstream sessions can start without waiting for `/archive`.

### 7. `/archive` - Knowledge Capture

- In Codex, trigger this flow with `archive <change>` or natural language. 不要输入 /archive because Codex uses that slash command to archive the current session.
- Select the source by `recordMode`: extract from `quick-card.md` for Compact SDD, or from `log.md` for Full SDD.
- Confirm each entry before writing it to `knowledge/`.
- Move the change directory to `changes/archives/`.
- Load relevant knowledge automatically in future proposals.
- `/archive` is the recommended cleanup and knowledge-flywheel path, but runtime dependencies such as `summary.md` and Complex `log.summary.md` are prepared before archive.

## Command Reference

| Command | Natural-language triggers | Purpose | Output |
|---------|---------------------------|---------|--------|
| `/init` | initialize project, analyze structure, setup | Detect the project and configure collaboration context | `.ai_code_copilot/` |
| `/brainstorm` | discuss first, analyze options, design exploration | Clarify direction before writing specs | `design-brief.md` |
| `/propose` | implement this, add feature, add API, optimize, refactor | Define what changes and how | `spec.md` + `tasks.md` |
| `/apply` | start coding, continue implementation | Implement task by task with verification evidence | Compact SDD: code + `quick-card.md`; Full SDD: code + `log.md`/`summary.md` |
| `/review` | review this, check code | Check spec compliance and code quality | review report |
| `/fix` | fix bug, change this, investigate issue | Fix review findings or bugs, then review again | code fix |
| `/fix-ci` | CI failed, Actions failed, fix CI | Repair CI failures with local reproduction where possible | code fix + `log.md` |
| `/finish` | finish, open PR, create PR | Verify, push, open PR, close `workIssue`, and reference `parentIssue` | PR + mode-specific record source |
| `/test` | write tests, add unit tests, run coverage | Red/Green testing, with coverage targets from project rules or test-spec | tests |
| `/archive` | archive, capture knowledge | Save lessons and archive the change | `knowledge/` |

## Design Principles

1. **Brainstorm first**: complex work starts with `/brainstorm` so the direction is aligned before specs.
2. **Spec lock**: generate and confirm `spec.md` before implementation.
3. **Hard gates**: no confirmed spec, no coding; no `/apply` evidence, no `/review` pass.
4. **Progressive complexity**: match Quick / Standard / Complex to the change.
5. **Two-stage review**: spec reviewer checks requirement compliance; code-quality reviewer checks implementation quality.
6. **Evidence before claims**: `/fix` and `/apply` must show build/test output before claiming success.
7. **GitHub-measurable work**: `/finish`, PR templates, and GitHub metrics rules make issues, tests, CI, and risk data collectible.
8. **Current-mode record source**: Compact SDD keeps decisions, evidence, and review results in `quick-card.md`; Full SDD use `log.md`/`summary.md`.
9. **Knowledge flywheel**: `/finish` can capture knowledge candidates early; `/archive` remains the recommended cleanup and deeper knowledge path.

## Quick Start

```bash
# Auto install; detects Codex or Claude Code and registers skill + hook.
curl -fsSL https://raw.githubusercontent.com/ting2tao/ai-code-copilot/main/install.sh | bash

# Install for Codex.
curl -fsSL https://raw.githubusercontent.com/ting2tao/ai-code-copilot/main/install.sh | bash -s -- --codex

# Install for Claude Code.
curl -fsSL https://raw.githubusercontent.com/ting2tao/ai-code-copilot/main/install.sh | bash -s -- --claude
```

After installation, open Codex or Claude Code in any business project and say:

```text
/init
# or say "初始化项目"
```

The current framework version is read from root [`VERSION`](VERSION) (read at install time), and release tags use `v${VERSION}`. Update by running the same `curl ... | bash` command again.

Updates use full replacement: the installer validates the new source, then replaces the entire framework-managed installation tree. Installation-local edits are discarded. There is no compatibility migration, retained previous release, or automatic rollback.

Manual install:

```bash
git clone https://github.com/ting2tao/ai-code-copilot.git ~/.codex/ai_code_copilot
bash ~/.codex/ai_code_copilot/install.sh --codex
```

### Windows

Run in **PowerShell** with [Git for Windows](https://git-scm.com) installed:

```powershell
irm https://raw.githubusercontent.com/ting2tao/ai-code-copilot/main/install.ps1 | iex
```

The Windows script uses a directory Junction instead of a symlink, so it does not require Developer Mode or administrator privileges.

Update or uninstall:

```powershell
# Update
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\.codex\ai_code_copilot\install.ps1" -Codex

# Uninstall
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\.codex\ai_code_copilot\install.ps1" -Codex -Uninstall
```

## Directory Structure

Global layer, installed by default at `~/.codex/ai_code_copilot/` for Codex or `~/.claude/ai_code_copilot/` for Claude Code:

```text
ai_code_copilot/
├── install.sh              # macOS / Linux
├── install.ps1             # Windows PowerShell
├── agents/
│   ├── copilot-prompt.md       # main prompt read by the skill entry
│   ├── spec-reviewer.md        # spec compliance reviewer sub-agent
│   └── code-quality-reviewer.md
├── hooks/
│   ├── hooks.json              # SessionStart hook config
│   └── session-start           # injects safety rules each session
├── scripts/
│   ├── init_project.sh         # scripted /init, --sync, --upgrade, --dry-run
│   └── check_framework.sh      # framework self-check
├── skill/
│   └── SKILL.md                # Codex/Claude Code skill registration
├── packs/
│   ├── java-spring/            # Java/Spring rules
│   ├── go/                     # Go rules
│   ├── python/                 # Python rules
│   └── frontend-react/         # React/frontend rules
├── rules/                      # cross-language common rules
├── knowledge/                  # global knowledge base written by /archive
└── changes/templates/          # change document templates
```

Project layer, created at `<project>/.ai_code_copilot/`:

```text
.ai_code_copilot/
├── .copilot-state.json         # framework version, matched packs, sync time, project-context freshness
├── config.json                 # project workflow config, such as /finish policy
├── rules/
│   ├── project-context.md      # project context generated by /init
│   ├── coding-style.md         # project coding style, overrides global
│   ├── commit-convention.md    # Issue / commit / PR rules
│   ├── github-metrics.md       # GitHub metric definitions
│   └── domain-rules.md         # domain constraints, filled manually
├── knowledge/
│   └── index.md                # knowledge index maintained by /archive
└── changes/
    └── <change-name>/
        ├── quick-card.md       # Compact SDD record source
        ├── log.md              # Full SDD only
        ├── summary.md          # Full SDD active summary
        ├── design-brief.md     # Standard/Complex, produced by /brainstorm
        ├── spec.md             # Standard/Complex requirement contract
        ├── tasks.md            # Standard/Complex implementation plan
        └── log.archive.md      # optional compressed process notes
```

## Hooks

The installer registers a SessionStart hook in the matching platform `settings.json`. Each Codex or Claude Code session receives only L0 context automatically without manually invoking the skill:

- Standard/Complex: no coding before confirmed spec.
- Money, state-transition, or permission changes require explicit human confirmation.
- No hardcoded secrets; no sensitive data in logs.
- Optional project-context freshness warning when `.copilot-state.json` is older than the configured threshold.
- Optional active-change metadata when exactly one change is in progress: validated `quick-card.md` metadata for Compact SDD, otherwise `summary.md`.

## Initialization and Sync

For a new or existing business project, run from the project root:

```bash
bash ~/.codex/ai_code_copilot/scripts/init_project.sh --project .
```

When you say `/init` or "初始化项目" in Codex or Claude Code, the framework also prefers this script. It detects Java/Go/Python/Frontend packs, copies core rules, matched pack rules, and `changes/templates/`, then generates project-level `project-context.md` and `.ai_code_copilot/config.json`.

Framework upgrades do **not** automatically modify business projects. To sync new templates or rules into an already initialized project, run:

```bash
bash ~/.codex/ai_code_copilot/scripts/init_project.sh --project . --sync
```

Preview upgrade impact without writing files:

```bash
bash ~/.codex/ai_code_copilot/scripts/init_project.sh --project . --upgrade --dry-run
```

Sync policy:

- Missing files are created.
- Existing identical files are skipped.
- Framework-managed core rules, detected pack rules, `changes/templates/*.md`, and `.copilot-state.json` are directly overwritten by the current framework version.
- Project-owned `config.json`, `rules/project-context.md`, `rules/domain-rules.md`, `knowledge/`, active `changes/<name>/`, and `changes/archives/` are preserved.
- Existing project configuration must be valid JSON with a supported `githubWorkflow.issuePolicy`; explicit sync fails instead of migrating invalid or old configuration.
- No `.new` candidates, compatibility migration, or automatic rollback are produced.
- `.ai_code_copilot/.copilot-state.json` records both `frameworkVersion` and `frameworkCommit`.
- `.copilot-state.json` records `projectContextSyncedAt`; SessionStart warns when it is stale. Override the default 30-day threshold with `projectContextStaleAfterDays` in `.ai_code_copilot/config.json`.
- `logCompression.reviewThresholdLines` and `logCompression.fixThresholdLines` control when `/review` or `/fix` should compress process notes into `log.archive.md`.

Framework developers can run:

```bash
bash scripts/check_framework.sh
```

It checks pack manifests, rule references, templates, installer syntax, and pack detection against `tests/fixtures/` for Java/Go/Python/Frontend/Monorepo projects.

## Uninstall

```bash
bash ~/.codex/ai_code_copilot/install.sh --codex --uninstall
```

### Codex hooks and trust

Installers register Codex SessionStart and an `apply_patch` PreToolUse guardrail in `~/.codex/hooks.json` (or `$CODEX_HOME/hooks.json`). Claude Code continues to use `settings.json` for SessionStart. Registration preserves unrelated handlers and does not migrate old configuration. Review and trust current Codex hook definitions with `/hooks`; untrusted hooks are skipped. Installation reports configuration, not verified execution.

The Codex adapter scans patch add/update/delete/move paths using the existing guardrail engine. A protected/test path requiring human review blocks with an explicit local/CI review path; it never emits unsupported `ask` or an `allow` that skips host permissions. Missing Python/Git, unsupported input, malformed patches and unresolved paths block. Bash/MCP writes remain outside this adapter; final diff scanning, sandbox/permissions and human review remain necessary. Platform support, adapter tests and local activation are separate facts. See [security rules](rules/security.md).
