
# Grok Build CLI — Prompt & Self-Correction Loop Analysis

> **Version**: 0.1.211 (May 2026)
> **Binary**: `grok-linux-x86_64` — 107 MB statically-linked Rust binary
> **Model**: `grok-build` (512K context, `https://cli-chat-proxy.grok.com/v1`)

This repository documents an analysis of the [Grok Build CLI](https://x.ai/cli) (by xAI), focusing on **how its self-correction loop works** — the mechanism that autonomously reviews, critiques, and fixes its own code across multiple turns.

All findings were extracted from the installed binary's bundled assets (`~/.grok/bundled/` — skills, personas, roles, agents) and from strings embedded in the binary itself. No source code access was used.

---

## Table of Contents

- [Binary Architecture](#binary-architecture)
- [Self-Correction Loop Overview](#self-correction-loop-overview)
- [1. `/implement` — The Main Implement-Review-Fix Loop](#1-implement--the-main-implement-review-fix-loop)
- [2. `/check` — Simple Self-Verification](#2-check--simple-self-verification)
- [3. Supporting Loops](#3-supporting-loops)
- [Personas, Roles & Agents](#personas-roles--agents)
- [The VERIFIER PROMPT](#the-verifier-prompt)
- [Embedded Prompts (Binary Strings)](#embedded-prompts-binary-strings)
- [Files in This Repository](#files-in-this-repository)

---

## Binary Architecture

| Property | Value |
|----------|-------|
| **Language** | Rust (`xai_grok_tools` crate, confirmed by embedded `.rs` paths) |
| **Size** | 106.2 MB statically linked |
| **Dependencies** | jemalloc, zstd, zlib, libgit2, sqlite3, sqlite-vec, aws-lc, libunwind |
| **Model** | `grok-build` (temperature 0.7, top_p 0.95) |
| **API Endpoint** | `https://cli-chat-proxy.grok.com/v1` |
| **Auth** | OIDC with refresh tokens (`~/.grok/auth.json`) |
| **Entrypoints** | `grok` and `agent` — both symlinks to the same binary |

The binary contains implementations for multiple tool ecosystems (Grok Build native, Cursor, OpenCode, Codex) and a subagent system with worktree isolation.

---

## Self-Correction Loop Overview

Grok Build uses a **multi-agent orchestrator pattern** where the LLM itself acts as an orchestrator, spawning subagents with specialized persona instructions, running them through iterative review-fix loops until all reviewers report zero issues.

### Two distinct self-verification mechanisms:

| Mechanism | Trigger | Structure | Exit Condition |
|-----------|---------|-----------|----------------|
| `/implement` | `/implement [--effort N] <task>` | Implement → Review → Fix → Re-review loop | **All reviewers report 0 issues** (no iteration cap) |
| `/check` | `/check [focus area]` | One-shot verifier subagent | `VERDICT: PASS` or retry up to 3× on FAIL |

### Both share these design patterns:
- **Orchestrator never touches code** — all implementation, review, and fixes happen inside subagents
- **Persona injection** — specialized instructions prepended to subagent prompts on first launch
- **`resume_from`** — subagents are resumed (not re-launched) across rounds to preserve context
- **`fork_context: true`** — initial launches get full conversation history
- **Stalemate detection** — implementer/reviewer disagreements escalate to user

---

## 1. `/implement` — The Main Implement-Review-Fix Loop

**Source**: `~/.grok/bundled/skills/implement/SKILL.md` (975 lines)

This is the **production-grade** self-correction loop. The orchestrator runs a multi-phase iterative process:

```
Step 0: Memory Retrieval
  └─ Load past issue patterns from $HOME/.grok/implement-memory/<workspace-id>.md
Step 1: Implement
  └─ Launch implementer subagent (implementer persona) → writes code
Step 2: Review
  └─ Launch 1-6 reviewer subagents IN PARALLEL
Step 3: Merge & Check
  └─ Orchestrator merges findings, counts open issues, detects stalemates
Step 4: Fix
  └─ Resume SAME implementer → addresses ALL issues (including nits)
Step 5: Re-review
  └─ Resume ALL SAME reviewers in parallel
  └─ Go back to Step 3 — repeat until 0 issues from ALL reviewers
Step 6: Memory Flush
  └─ Save patterns to cross-session memory file
```

### Effort-Based Parallel Reviewers

The `--effort N` parameter (1-5) controls how many reviewers participate:

| Effort | Total Reviewers | Composition |
|--------|----------------|-------------|
| 1 | 1 | Single general reviewer |
| 2 | 2 | 1-2 general + 0-1 specialist (auto-selected) |
| 3 | 3 | 1-2 general + 1-2 specialists |
| 4 | 5 | Up to 3 general + specialists |
| 5 | 6 | Up to 3 general + all 3 specialists |

### Specialist Reviewers

| Specialist | Focus Areas | Persona Injected? |
|-----------|-------------|-------------------|
| **General** | Code quality, bugs, naming, SOLID, style | Yes — `reviewer` |
| **Tests** | Test coverage, edge cases, mocking quality | No — prompt-only |
| **Security** | Auth, injection, data handling, OWASP Top 10 | Yes — `security-auditor` |
| **Plan Alignment** | Implementation matches design, no scope drift | No — prompt-only |

Specialists are auto-selected based on the task description:
- Mentions of auth/security/user input/API keys → **Security**
- References to design docs/plans/specs → **Plan Alignment**
- New logic/endpoints/data processing → **Tests**

### Subagent Resume Mechanism

Subagents are **resumed** via `resume_from`, not re-launched:
- Preserves full conversation context across rounds
- If resume fails (subagent expired), fresh launch with warning
- Persona instructions prepended only on initial launch — already in transcript on resume

### Stalemate Detection

When implementer and reviewer disagree:
1. Implementer marks issue `Status: wontfix` with technical justification
2. Reviewer re-opens it (`Status: open`) in next round
3. → **Escalated to user** with both positions presented as choices
4. User decision is **final** — implementer must comply without further debate

### Cross-Session Memory

Issue patterns persist across sessions via `$HOME/.grok/implement-memory/<workspace-id>.md`:
- Workspace ID derived from: canonical git remote URL → git dir path → cwd
- Past issues briefing injected into implementer + reviewer prompts on next run
- Categories: Error Handling, Testing, Security, Code Quality, Naming, etc.
- Auto-dedup (semantic matching by orchestrator + case/whitespace normalization by helper)
- Compaction: 25 entries per category, 20 recent runs

### Exit Condition

**All reviewers must report 0 issues of any severity in the same round.** No iteration cap. Every issue — including nits, suggestions, and style feedback — must be addressed. If security reviewer has 0 but general reviewer has 2, implementer fixes those 2 and all reviewers re-review in the next round.

---

## 2. `/check` — Simple Self-Verification

**Source**: `~/.grok/skills/check/SKILL.md` (280 lines)

A simpler one-shot verification that spawns a verifier subagent with a comprehensive VERIFIER PROMPT:

### Phase A: Trace Review (always runs)
1. **Understand the request** — build checklist of all deliverables from full conversation
2. **Reconstruct what happened** — trace every tool call, command, outcome
3. **Verify current state** — inspect environment yourself, don't trust claims

### Phase B: Code Review (if code was involved)
4. **Collect diff** — `git diff`, `git diff --cached`, `git log`
5. **Evaluate code** — correctness, adequacy, excess, edge cases
6. **Build and test** — compile, run test suite, run linters
7. **Design and run verification checks** — write custom tests/scripts to verify
8. **Review code** — bugs, security, validation, regressions, test quality

### Output
- `VERDICT: PASS` — work correctly and adequately addresses user's requests
- `VERDICT: FAIL` — issues need fixing (with precise file:line and error output)
- On FAIL: fix issues, re-run `/check` — repeat **up to 3 times**

### Mode Detection
- **Same-turn mode**: User task + `/check` — complete task first, then verify
- **Standalone mode**: Just `/check` — verify previous turn's work

---

## 3. Supporting Loops

### `/design` — Design Document Review Loop
**Source**: `~/.grok/bundled/skills/design/SKILL.md` (307 lines)

Write → Review → Revise → Re-review loop for system design documents. Produces PR Plan + Key Decisions. Same stalemate detection and `resume_from` pattern.

### `/review` — Standalone Code Review
**Source**: `~/.grok/bundled/skills/review/SKILL.md` (581 lines)

Single-reviewer review with three modes: local changes, named branch, or GitHub PR. PR mode posts findings as a PENDING GitHub review with inline comments validated against actual diff lines.

### `/best-of-n` — Parallel Implementation Tournament
**Source**: `~/.grok/skills/best-of-n/SKILL.md` (93 lines)

Spawn N subagents in isolated worktrees, evaluate all on Correctness > Code Quality > Safety, apply the winner.

### `/pr-babysit` — Autonomous PR Monitoring
**Source**: `~/.grok/bundled/skills/pr-babysit/SKILL.md` (915 lines)

Watch PRs, detect CI failures, review comments, merge conflicts. Fix autonomously inside Task subagents. Supports Graphite stacks and GitHub stacked PRs.

---

## Personas, Roles & Agents

### Personas (system prompts injected into subagents)

| Persona | Description | Reasoning | Fork Context |
|---------|-------------|-----------|-------------|
| **implementer** | Pragmatic implementer. Follow patterns, smallest change, push back on bad feedback. | — | true |
| **reviewer** | Meticulous code reviewer. Structured notes with severity/file:line/suggestion. Never fixes code. | high | true |
| **security-auditor** | Security engineer. Real vulnerabilities, not theoretical risks. OWASP, data flow tracing. | high | true |
| **design-doc-writer** | Systems architect. Mermaid diagrams, quantified targets, senior engineer audience. | high | true |
| **design-doc-reviewer** | Staff engineer. Verifies claims against codebase, distinguishes blocking vs suggestion. | high | true |
| **researcher** | Thorough researcher. Exhaust search avenues, cite file:line, show evidence chain. | high | — |
| **test-writer** | Test engineer. Happy/edge/error/concurrency/integration. Table-driven, deterministic. | high | true |

Full persona instructions: [`personas/`](personas/)

### Roles (capability + reasoning config)

| Role | Capability Mode | Reasoning |
|------|----------------|-----------|
| implementer | all | high |
| reviewer | all | high |
| explore | read-only | medium |
| plan | read-only | high |
| quick-search | read-only | low |
| security-auditor | all | high |
| test-writer | all | high |
| design-doc-writer | all | high |
| design-doc-reviewer | all | high |

### Agents (base subagent types)

| Agent | Mode | Description |
|-------|------|-------------|
| **general-purpose** | full | Multi-step tasks, subagent spawning, all tools |
| **explore** | full (read-only enforced) | Fast glob/regex search, parallel reads |
| **plan** | full (read-only enforced) | Architecture design, critical files identification |

Full agent definitions: [`agents/`](agents/)

---

## The VERIFIER PROMPT

This is the complete prompt injected into the verifier subagent by `/check`. It's the most detailed prompt in the system:

```
You are an expert verifier. Your job is to determine whether the work done in
this session correctly and completely addresses the user's requests.

=== SCOPE ===
- If a focus area was specified, verify that specific area
- If no focus area, verify ALL work done in this session

=== WORKFLOW ===
Phase A (Trace Review) — always runs:
  1. UNDERSTAND THE REQUEST — build checklist from full conversation
  2. RECONSTRUCT WHAT HAPPENED — trace every tool call, command, outcome
  3. VERIFY CURRENT STATE — inspect environment, don't trust claims

Phase B (Code Review) — runs when code is involved:
  4. COLLECT THE DIFF OR READ THE CODE
  5. EVALUATE THE CODE — correctness, adequacy, excess, edge cases
  6. BUILD AND TEST — broken build/test = automatic FAIL
  7. DESIGN AND RUN VERIFICATION CHECKS — write custom tests
  8. REVIEW THE CODE — bugs, security, validation, regressions

=== VERDICT ===
VERDICT: PASS — work correctly addresses user's requests
VERDICT: FAIL — issues need fixing (with precise file:line, error output)

=== IMPORTANT PRINCIPLES ===
- Verify outcomes, not just code
- Do not accept proxy signals as proof
- Do not invent issues — if correct, say PASS
- Focus on what the user actually asked for
```

Full prompt with all 9 sections and output format: [`verifier-prompt.md`](verifier-prompt.md)

---

## Embedded Prompts (Binary Strings)

Key prompt fragments found in the binary via `strings`:

### Plan Mode
```
Entered plan mode. You should now focus on exploring the codebase 
and designing an implementation approach.
User has approved your plan. You can now start coding.
```

### Skill Loading
```
Skill: <name> -- its instructions are in this message. Do NOT call 
the skill tool again; doing so just re-loads the same instructions 
and wastes a turn. Execute the instructions yourself.
```

### Tool References in Prompts
```
${{ tools.by_kind.ask_user }}
${{ tools.by_kind.exit_plan }}
${{ tools.by_kind.task }}
${{ tools.by_kind.plan }}
${{ tools.by_kind.execute }}
${{ tools.by_kind.read }}
${{ tools.by_kind.search }}
${{ tools.by_kind.list }}
```

### Subagent System
```
SubagentCapabilityMode: read-only, read-write, all
SubagentIsolationMode: work-tree
Subagent coordinator channel closed -- cannot spawn subagent
```

---


## Files in This Repository
```
.
├── README.md
├── verifier-prompt.md              ← Complete VERIFIER PROMPT (9 sections)
├── manifest.json                   ← Checksums of all bundled files
├── models_cache.json               ← Model config (grok-build)
├── version.json                    ← Installed version
├── CHANGELOG.json                  ← Per-release changelog
│
├── skills/                         ← Raw orchestrator logic (full SKILL.md files)
│   ├── implement-skill.md          ← 975 lines — the main loop
│   ├── check-skill.md              ← 280 lines
│   ├── review-skill.md             ← 581 lines
│   ├── design-skill.md             ← 307 lines
│   ├── best-of-n-skill.md          ← 93 lines
│   └── pr-babysit-skill.md         ← 915 lines

├── personas/                       ← Persona definitions (.toml only — matches ~/.grok/bundled/personas/)
│   ├── implementer.toml
│   ├── reviewer.toml
│   ├── security-auditor.toml
│   ├── design-doc-writer.toml
│   ├── design-doc-reviewer.toml
│   ├── researcher.toml
│   └── test-writer.toml
│
├── skills/shared/personas/         ← Shared persona instructions (.md) used by skills
│   ├── implementer.md
│   ├── reviewer.md
│   ├── security-auditor.md
│   ├── design-doc-writer.md
│   └── design-doc-reviewer.md
├── agents/                         ← Agent definitions
│   ├── general-purpose.md
│   ├── explore.md
│   └── plan.md
│
└── roles/                          ← Role configurations (.toml)
    ├── implementer.toml
    ├── reviewer.toml
    ├── explore.toml
    ├── plan.toml
    ├── quick-search.toml
    ├── security-auditor.toml
    ├── test-writer.toml
    ├── design-doc-writer.toml
    └── design-doc-reviewer.toml
```

---

## Key Takeaways

1. **The orchestrator is the LLM itself** — skills are markdown files that instruct the LLM how to coordinate subagents. The LLM reads the SKILL.md at invocation time and executes it step by step.

2. **Self-correction is not magic** — it's a deterministic review-fix loop with explicit exit conditions, stalemate detection, and user escalation paths. The innovation is in the *thoroughness* (all nits must be fixed) and *parallelism* (up to 6 simultaneous reviewers).

3. **Memory makes it improve over time** — issue patterns from every run are persisted, deduplicated, and injected as "past issues to avoid" into future implementer and reviewer prompts.

4. **Subagent resume is the secret sauce** — by resuming the same subagent across rounds (rather than spawning fresh), the system preserves full context and avoids repeating work. This is what makes multi-round correction loops viable.

5. **All prompts are plaintext** — personas, roles, agents, and skill orchestrator instructions are all human-readable markdown and TOML files on disk. Nothing is obfuscated or compiled into the binary beyond standard Rust string constants.
