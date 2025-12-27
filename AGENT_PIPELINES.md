# Claude Code Agent Pipelines Documentation

This document describes all possible agent workflows and pipelines in Claude Code. Each pipeline shows the sequence of prompts/agents called, data flow between them, and decision points.

---

## Table of Contents

1. [Feature Development Pipeline](#1-feature-development-pipeline)
2. [PR Review Pipeline](#2-pr-review-pipeline)
3. [Plugin Creation Pipeline](#3-plugin-creation-pipeline)
4. [GitHub Issue Deduplication Pipeline](#4-github-issue-deduplication-pipeline)
5. [Oncall Triage Pipeline](#5-oncall-triage-pipeline)
6. [SDK Application Pipeline](#6-sdk-application-pipeline)
7. [Hookify Analysis Pipeline](#7-hookify-analysis-pipeline)
8. [Code Review After Implementation](#8-code-review-after-implementation)
9. [Agent Creation Pipeline](#9-agent-creation-pipeline)
10. [Plugin Validation Pipeline](#10-plugin-validation-pipeline)

---

## 1. Feature Development Pipeline

**Command:** `/feature-dev [description]`

**Purpose:** Guided feature development with codebase understanding and architecture focus.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        FEATURE DEVELOPMENT PIPELINE                         │
└─────────────────────────────────────────────────────────────────────────────┘

User Request: "Implement feature X"
         │
         ▼
┌─────────────────────┐
│  PHASE 1: DISCOVERY │
│  ─────────────────  │
│  • Parse $ARGUMENTS │
│  • Create todo list │
│  • Clarify if needed│
│  • Confirm with user│
└─────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        PHASE 2: CODEBASE EXPLORATION                         │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐        │
│  │  code-explorer    │  │  code-explorer    │  │  code-explorer    │        │
│  │  (Agent 1)        │  │  (Agent 2)        │  │  (Agent 3)        │        │
│  │                   │  │                   │  │                   │        │
│  │  Focus: Similar   │  │  Focus: High-     │  │  Focus: UI/Test   │        │
│  │  features         │  │  level arch       │  │  patterns         │        │
│  └─────────┬─────────┘  └─────────┬─────────┘  └─────────┬─────────┘        │
│            │                      │                      │                   │
│            └──────────────────────┼──────────────────────┘                   │
│                                   │                                          │
│                                   ▼                                          │
│                    ┌─────────────────────────────┐                           │
│                    │   Returns: Key files list   │                           │
│                    │   (5-10 files per agent)    │                           │
│                    └─────────────────────────────┘                           │
│                                   │                                          │
│                                   ▼                                          │
│                    ┌─────────────────────────────┐                           │
│                    │   Read all identified files │                           │
│                    │   Build deep understanding  │                           │
│                    └─────────────────────────────┘                           │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────┐
│ PHASE 3: CLARIFY (CRITICAL)│
│  ────────────────────────  │
│  • Review findings        │
│  • Identify ambiguities   │
│  • Present questions      │
│  • WAIT for user answers  │
└──────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        PHASE 4: ARCHITECTURE DESIGN                          │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐        │
│  │  code-architect   │  │  code-architect   │  │  code-architect   │        │
│  │  (Agent 1)        │  │  (Agent 2)        │  │  (Agent 3)        │        │
│  │                   │  │                   │  │                   │        │
│  │  Focus: Minimal   │  │  Focus: Clean     │  │  Focus: Pragmatic │        │
│  │  changes          │  │  architecture     │  │  balance          │        │
│  └─────────┬─────────┘  └─────────┬─────────┘  └─────────┬─────────┘        │
│            │                      │                      │                   │
│            └──────────────────────┼──────────────────────┘                   │
│                                   │                                          │
│                                   ▼                                          │
│                    ┌─────────────────────────────┐                           │
│                    │   Returns: Blueprints with  │                           │
│                    │   files, components, flow   │                           │
│                    └─────────────────────────────┘                           │
│                                   │                                          │
│                                   ▼                                          │
│                    ┌─────────────────────────────┐                           │
│                    │   Present approaches +      │                           │
│                    │   recommendation to user    │                           │
│                    │   ASK which to use          │                           │
│                    └─────────────────────────────┘                           │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────┐
│  PHASE 5: IMPLEMENTATION │
│  ────────────────────────│
│  • WAIT for approval     │
│  • Read relevant files   │
│  • Implement architecture│
│  • Update todos          │
└──────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                         PHASE 6: QUALITY REVIEW                              │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐        │
│  │  code-reviewer    │  │  code-reviewer    │  │  code-reviewer    │        │
│  │  (Agent 1)        │  │  (Agent 2)        │  │  (Agent 3)        │        │
│  │                   │  │                   │  │                   │        │
│  │  Focus:           │  │  Focus: Bugs/     │  │  Focus: Project   │        │
│  │  Simplicity/DRY   │  │  Correctness      │  │  conventions      │        │
│  └─────────┬─────────┘  └─────────┬─────────┘  └─────────┬─────────┘        │
│            │                      │                      │                   │
│            └──────────────────────┼──────────────────────┘                   │
│                                   │                                          │
│                                   ▼                                          │
│                    ┌─────────────────────────────┐                           │
│                    │   Consolidate findings      │                           │
│                    │   Present to user           │                           │
│                    │   ASK: fix/skip/proceed?    │                           │
│                    └─────────────────────────────┘                           │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────┐
│   PHASE 7: SUMMARY       │
│  ────────────────────────│
│  • Mark todos complete   │
│  • Summarize changes     │
│  • List files modified   │
│  • Suggest next steps    │
└──────────────────────────┘
```

### Data Flow

| Phase | Input | Processing Agent | Output |
|-------|-------|------------------|--------|
| 1 | User request | Main orchestrator | Confirmed feature spec |
| 2 | Feature spec | 2-3 code-explorer agents (parallel) | Key files lists, patterns |
| 3 | Patterns + spec | Main orchestrator | Resolved ambiguities |
| 4 | Spec + patterns | 2-3 code-architect agents (parallel) | Architecture blueprints |
| 5 | Chosen architecture | Main orchestrator | Implemented code |
| 6 | Implemented code | 3 code-reviewer agents (parallel) | Review findings |
| 7 | All results | Main orchestrator | Summary documentation |

### Decision Points

1. **After Phase 1**: User confirms understanding (continue/clarify)
2. **After Phase 3**: User answers questions (required before design)
3. **After Phase 4**: User chooses architecture approach
4. **Before Phase 5**: User approves implementation start
5. **After Phase 6**: User decides: fix now/fix later/proceed

---

## 2. PR Review Pipeline

**Command:** `/review-pr [aspects]`

**Purpose:** Comprehensive PR review using specialized agents for different quality aspects.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          PR REVIEW PIPELINE                                 │
└─────────────────────────────────────────────────────────────────────────────┘

User Request: "/review-pr [tests] [errors] [all]"
         │
         ▼
┌──────────────────────────────┐
│  STEP 1: DETERMINE SCOPE     │
│  ─────────────────────────   │
│  • git status                │
│  • git diff --name-only      │
│  • Parse user arguments      │
│  • Identify file types       │
└──────────────────────────────┘
         │
         ▼
┌──────────────────────────────┐
│  STEP 2: SELECT AGENTS       │
│  ─────────────────────────   │
│  Based on changes:           │
│  • Always: code-reviewer     │
│  • If tests: pr-test-analyzer│
│  • If docs: comment-analyzer │
│  • If errors: silent-failure │
│  • If types: type-design     │
│  • After pass: code-simplify │
└──────────────────────────────┘
         │
         ├─── Sequential Mode ───┐
         │                       │
         ▼                       │
┌──────────────────────────────────────────────────────────────────────────────┐
│                      PARALLEL MODE (if requested)                            │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ │
│  │   code-    │ │    pr-     │ │  comment-  │ │  silent-   │ │   type-    │ │
│  │  reviewer  │ │   test-    │ │  analyzer  │ │  failure-  │ │  design-   │ │
│  │            │ │  analyzer  │ │            │ │  hunter    │ │  analyzer  │ │
│  │            │ │            │ │            │ │            │ │            │ │
│  │ Guidelines │ │  Coverage  │ │  Comments  │ │   Error    │ │   Types    │ │
│  │ + Bugs     │ │  + Gaps    │ │  + Docs    │ │  Handling  │ │ + Invariant│ │
│  └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ │
│        │              │              │              │              │        │
│        └──────────────┴──────────────┴──────────────┴──────────────┘        │
│                                      │                                       │
│                                      ▼                                       │
│                       ┌─────────────────────────────┐                        │
│                       │   Each agent returns:       │                        │
│                       │   • Critical issues         │                        │
│                       │   • Important issues        │                        │
│                       │   • Suggestions             │                        │
│                       │   • Positive observations   │                        │
│                       └─────────────────────────────┘                        │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                         STEP 3: AGGREGATE RESULTS                            │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│    ┌─────────────────────────────────────────────────────────────────┐       │
│    │                    PR REVIEW SUMMARY                            │       │
│    ├─────────────────────────────────────────────────────────────────┤       │
│    │ ## Critical Issues (must fix before merge)                      │       │
│    │ - [code-reviewer]: Issue @ file:line                           │       │
│    │ - [silent-failure-hunter]: Issue @ file:line                   │       │
│    ├─────────────────────────────────────────────────────────────────┤       │
│    │ ## Important Issues (should fix)                                │       │
│    │ - [pr-test-analyzer]: Missing test @ file:line                 │       │
│    ├─────────────────────────────────────────────────────────────────┤       │
│    │ ## Suggestions (nice to have)                                   │       │
│    │ - [comment-analyzer]: Improvement @ file:line                  │       │
│    ├─────────────────────────────────────────────────────────────────┤       │
│    │ ## Strengths                                                    │       │
│    │ - Well-structured types                                         │       │
│    │ - Good test coverage for happy path                            │       │
│    └─────────────────────────────────────────────────────────────────┘       │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────┐
│  STEP 4: ACTION PLAN         │
│  ─────────────────────────   │
│  1. Fix critical issues      │
│  2. Address important issues │
│  3. Consider suggestions     │
│  4. Re-run after fixes       │
└──────────────────────────────┘
         │
         ▼
    (Optional)
┌──────────────────────────────┐
│  STEP 5: CODE SIMPLIFIER     │
│  ─────────────────────────   │
│  After issues resolved:      │
│  • Polish code               │
│  • Improve clarity           │
│  • Apply project standards   │
└──────────────────────────────┘
```

### Agent Specializations

| Agent | Focus Area | Confidence Threshold | Severity Levels |
|-------|------------|---------------------|-----------------|
| code-reviewer | Guidelines, bugs, quality | ≥80 | Critical (90-100), Important (80-89) |
| pr-test-analyzer | Test coverage, gaps | 1-10 rating | 9-10 critical, 7-8 important |
| comment-analyzer | Documentation accuracy | N/A | Critical, Improvement, Removal |
| silent-failure-hunter | Error handling | CRITICAL/HIGH/MEDIUM | Must catch silent failures |
| type-design-analyzer | Type invariants | 1-10 ratings | Encapsulation, Expression, Usefulness |
| code-simplifier | Clarity, maintainability | N/A | Preserves functionality |

### Data Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   git diff  │────▶│  File list  │────▶│  Determine  │
│             │     │  + types    │     │  agents     │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
              ┌────────────────────────────────┤
              │                                │
              ▼                                ▼
     ┌────────────────┐             ┌────────────────┐
     │ SEQUENTIAL     │             │ PARALLEL       │
     │ (one by one)   │             │ (all at once)  │
     └───────┬────────┘             └───────┬────────┘
             │                              │
             └──────────────┬───────────────┘
                            │
                            ▼
                  ┌──────────────────┐
                  │   Merge results  │
                  │   by severity    │
                  │   Deduplicate    │
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │   Final report   │
                  │   + Action plan  │
                  └──────────────────┘
```

---
