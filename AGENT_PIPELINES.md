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
