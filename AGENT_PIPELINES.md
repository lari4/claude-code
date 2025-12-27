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

## 3. Plugin Creation Pipeline

**Command:** `/create-plugin [description]`

**Purpose:** End-to-end plugin creation workflow with component design, implementation, and validation.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        PLUGIN CREATION PIPELINE                             │
└─────────────────────────────────────────────────────────────────────────────┘

User Request: "Create a plugin for X"
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                          PHASE 1: DISCOVERY                                  │
│  ────────────────────────────────────────────────────────────────────────    │
│  • Parse $ARGUMENTS                                                          │
│  • Create 8-phase todo list                                                  │
│  • If unclear, ask: What problem? Who uses it? What does it do?              │
│  • Summarize and confirm with user                                           │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                      PHASE 2: COMPONENT PLANNING                             │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐     │
│  │              LOAD: plugin-structure skill                           │     │
│  └─────────────────────────────────────────────────────────────────────┘     │
│                                   │                                          │
│                                   ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐     │
│  │   Determine needed components:                                      │     │
│  │   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │     │
│  │   │  Skills  │ │ Commands │ │  Agents  │ │  Hooks   │ │   MCP    │ │     │
│  │   │ Knowledge│ │ Actions  │ │Autonomous│ │  Events  │ │ External │ │     │
│  │   └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ │     │
│  └─────────────────────────────────────────────────────────────────────┘     │
│                                   │                                          │
│                                   ▼                                          │
│              Present component table to user, get confirmation               │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                  PHASE 3: DETAILED DESIGN (CRITICAL)                         │
│  ────────────────────────────────────────────────────────────────────────    │
│  For EACH component type, identify:                                          │
│  • Triggers, arguments, tools, output format                                 │
│  • Present all questions in organized sections                               │
│  • WAIT for answers before proceeding                                        │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                  PHASE 4: PLUGIN STRUCTURE CREATION                          │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   mkdir -p plugin-name/.claude-plugin                                        │
│   mkdir -p plugin-name/skills      (if needed)                               │
│   mkdir -p plugin-name/commands    (if needed)                               │
│   mkdir -p plugin-name/agents      (if needed)                               │
│   mkdir -p plugin-name/hooks       (if needed)                               │
│                                                                              │
│   Create: plugin.json, README.md, .gitignore                                 │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 5: COMPONENT IMPLEMENTATION                         │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│  For each component type, LOAD relevant skill first:                         │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐     │
│  │ SKILLS:                                                             │     │
│  │  1. Load skill-development skill                                    │     │
│  │  2. Create SKILL.md with third-person description                   │     │
│  │  3. Create references/, examples/ as needed                         │     │
│  │  4. Launch skill-reviewer agent ────────▶ Validation feedback       │     │
│  └─────────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐     │
│  │ AGENTS:                                                             │     │
│  │  1. Load agent-development skill                                    │     │
│  │  2. Launch agent-creator agent ────────▶ Returns JSON config        │     │
│  │  3. Convert to agent .md file                                       │     │
│  │  4. Validate with validate-agent.sh                                 │     │
│  └─────────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐     │
│  │ COMMANDS:                                                           │     │
│  │  1. Load command-development skill                                  │     │
│  │  2. Write command .md with frontmatter                              │     │
│  │  3. Include allowed-tools, description, argument-hint               │     │
│  └─────────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐     │
│  │ HOOKS:                                                              │     │
│  │  1. Load hook-development skill                                     │     │
│  │  2. Create hooks/hooks.json                                         │     │
│  │  3. Test with validate-hook-schema.sh                               │     │
│  └─────────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐     │
│  │ MCP:                                                                │     │
│  │  1. Load mcp-integration skill                                      │     │
│  │  2. Create .mcp.json with server config                             │     │
│  │  3. Use ${CLAUDE_PLUGIN_ROOT} for portability                       │     │
│  └─────────────────────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 6: VALIDATION & QUALITY CHECK                       │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│           ┌─────────────────────────────────────────┐                        │
│           │        Launch: plugin-validator         │                        │
│           │        agent (comprehensive)            │                        │
│           └──────────────────┬──────────────────────┘                        │
│                              │                                               │
│                              ▼                                               │
│           ┌─────────────────────────────────────────┐                        │
│           │   Returns:                              │                        │
│           │   • Critical Issues                     │                        │
│           │   • Warnings                            │                        │
│           │   • Component Summary                   │                        │
│           │   • Overall Assessment: PASS/FAIL       │                        │
│           └──────────────────┬──────────────────────┘                        │
│                              │                                               │
│                              ▼                                               │
│                    Fix critical issues                                       │
│                              │                                               │
│                              ▼                                               │
│           ┌─────────────────────────────────────────┐                        │
│           │   For each skill: skill-reviewer agent  │                        │
│           │   For each agent: validate-agent.sh     │                        │
│           │   For hooks: validate-hook-schema.sh    │                        │
│           └─────────────────────────────────────────┘                        │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     PHASE 7: TESTING & VERIFICATION                          │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Provide user with:                                                         │
│   • Installation: cc --plugin-dir /path/to/plugin                            │
│   • Verification checklist for each component type                           │
│   • Testing recommendations                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 8: DOCUMENTATION & NEXT STEPS                       │
│  ────────────────────────────────────────────────────────────────────────    │
│  • Verify README completeness                                                │
│  • Add marketplace entry if publishing                                       │
│  • Final summary with component counts                                       │
│  • Suggested improvements                                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Skill Loading Sequence

```
Phase 2 ────▶ plugin-structure skill
                    │
Phase 5 ────┬──────▶ skill-development skill (for skills)
            ├──────▶ command-development skill (for commands)
            ├──────▶ agent-development skill (for agents)
            ├──────▶ hook-development skill (for hooks)
            ├──────▶ mcp-integration skill (for MCP)
            └──────▶ plugin-settings skill (for settings)
```

### Agent Invocations

| Phase | Agent | Purpose | Output |
|-------|-------|---------|--------|
| 5 | agent-creator | Generate agent config from requirements | JSON with identifier, whenToUse, systemPrompt |
| 5 | skill-reviewer | Review skill quality | Quality assessment, recommendations |
| 6 | plugin-validator | Validate entire plugin | PASS/FAIL with issues list |

---

## 4. GitHub Issue Deduplication Pipeline

**Command:** `/dedupe [issue-number]`

**Purpose:** Find duplicate issues using parallel search agents and false-positive filtering.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     GITHUB ISSUE DEDUPLICATION PIPELINE                     │
└─────────────────────────────────────────────────────────────────────────────┘

Input: Issue #123
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        STEP 1: ELIGIBILITY CHECK                             │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│               ┌────────────────────────────────────┐                         │
│               │           Agent 1                  │                         │
│               │  Check if issue:                   │                         │
│               │  (a) is closed                     │                         │
│               │  (b) doesn't need deduping         │                         │
│               │  (c) already has dupe comment      │                         │
│               └─────────────────┬──────────────────┘                         │
│                                 │                                            │
│                    ┌────────────┴────────────┐                               │
│                    │                         │                               │
│                    ▼                         ▼                               │
│              [STOP: Skip]           [CONTINUE: Proceed]                      │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        STEP 2: ISSUE SUMMARY                                 │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│               ┌────────────────────────────────────┐                         │
│               │           Agent 2                  │                         │
│               │  gh issue view #123                │                         │
│               │  Return: Summary of issue          │                         │
│               └─────────────────┬──────────────────┘                         │
│                                 │                                            │
│                                 ▼                                            │
│                        Issue Summary Text                                    │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 3: PARALLEL DUPLICATE SEARCH                         │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────┐│
│  │  Agent 3a   │ │  Agent 3b   │ │  Agent 3c   │ │  Agent 3d   │ │Agent 3e ││
│  │             │ │             │ │             │ │             │ │         ││
│  │ Keyword     │ │ Error msg   │ │ Component   │ │ Symptom     │ │Stacktrace│
│  │ search      │ │ search      │ │ search      │ │ search      │ │ search  ││
│  │             │ │             │ │             │ │             │ │         ││
│  │ gh search   │ │ gh search   │ │ gh search   │ │ gh search   │ │gh search││
│  │ issues...   │ │ issues...   │ │ issues...   │ │ issues...   │ │issues...││
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ └────┬────┘│
│         │               │               │               │              │     │
│         └───────────────┴───────────────┴───────────────┴──────────────┘     │
│                                         │                                    │
│                                         ▼                                    │
│                          ┌─────────────────────────────┐                     │
│                          │  Candidate duplicates list  │                     │
│                          │  (potentially many results) │                     │
│                          └─────────────────────────────┘                     │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 4: FALSE POSITIVE FILTERING                          │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│               ┌────────────────────────────────────┐                         │
│               │           Agent 4                  │                         │
│               │                                    │                         │
│               │  Input:                            │                         │
│               │  • Original issue summary          │                         │
│               │  • All candidate duplicates        │                         │
│               │                                    │                         │
│               │  Output:                           │                         │
│               │  • Filtered list (true duplicates) │                         │
│               │  • Max 3 issues                    │                         │
│               └─────────────────┬──────────────────┘                         │
│                                 │                                            │
│                    ┌────────────┴────────────┐                               │
│                    │                         │                               │
│                    ▼                         ▼                               │
│              [0 duplicates]          [1-3 duplicates]                        │
│                    │                         │                               │
│                    ▼                         ▼                               │
│               [STOP]                   [CONTINUE]                            │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                      STEP 5: COMMENT ON ISSUE                                │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   gh issue comment #123 --body "                                             │
│   Found 3 possible duplicate issues:                                         │
│                                                                              │
│   1. https://github.com/org/repo/issues/100                                  │
│   2. https://github.com/org/repo/issues/101                                  │
│   3. https://github.com/org/repo/issues/102                                  │
│                                                                              │
│   This issue will be automatically closed as a duplicate in 3 days.         │
│                                                                              │
│   - If your issue is a duplicate, please close it and 👍 the existing issue │
│   - To prevent auto-closure, add a comment or 👎 this comment                │
│                                                                              │
│   🤖 Generated with Claude Code                                             │
│   "                                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Data Flow

```
Issue #123 ────▶ Agent 1 ────▶ Eligibility Decision
                                      │
                                      ▼ (if eligible)
                              Agent 2 ────▶ Issue Summary
                                      │
                                      ▼
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
              ▼                       ▼                       ▼
         Agent 3a               Agent 3b-3d              Agent 3e
              │                       │                       │
              └───────────────────────┼───────────────────────┘
                                      │
                                      ▼
                              Candidate List
                                      │
                                      ▼
                              Agent 4 (Filter)
                                      │
                                      ▼
                              Verified Duplicates
                                      │
                                      ▼
                              gh issue comment
```

---

## 5. Oncall Triage Pipeline

**Command:** `/oncall-triage`

**Purpose:** Identify critical blocking issues and label them for oncall attention.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ONCALL TRIAGE PIPELINE                               │
└─────────────────────────────────────────────────────────────────────────────┘

Start: Triage oncall issues
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        STEP 1: FETCH HIGH-ENGAGEMENT BUGS                    │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   gh issue list --repo anthropics/claude-code                                │
│     --state open                                                             │
│     --label bug                                                              │
│     --limit 1000                                                             │
│   | filter: updated in last 3 days AND 50+ engagements                       │
│                                                                              │
│   Output: List of issue numbers                                              │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     STEP 2: CREATE TODO LIST                                 │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   TodoWrite: Add ALL issue numbers to todo list                              │
│   This ensures every issue is processed                                      │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     STEP 3: PROCESS EACH ISSUE                               │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   FOR EACH issue in todo list:                                               │
│   ┌────────────────────────────────────────────────────────────────────┐     │
│   │ 1. gh issue view <number> --json title,body,labels,comments        │     │
│   │ 2. Read full content and comments                                  │     │
│   │ 3. Evaluate: Is this TRULY blocking?                               │     │
│   │    • "crash", "stuck", "frozen", "hang", "unresponsive"            │     │
│   │    • "cannot use", "blocked", "broken"                             │     │
│   │    • Prevents core functionality?                                   │     │
│   │    • No workaround available?                                       │     │
│   │ 4. Be CONSERVATIVE - only flag truly blocking issues               │     │
│   └────────────────────────────────────────────────────────────────────┘     │
│                          │                                                   │
│              ┌───────────┴───────────┐                                       │
│              │                       │                                       │
│              ▼                       ▼                                       │
│     [Not blocking]           [Truly blocking]                                │
│              │                       │                                       │
│              ▼                       ▼                                       │
│     Mark complete           gh issue edit --add-label "oncall"               │
│                                      │                                       │
│                                      ▼                                       │
│                              Mark complete                                   │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        STEP 4: SUMMARY                                       │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Report:                                                                    │
│   • List of issues that received "oncall" label                              │
│   • For each: issue title + brief reason why it qualified                    │
│   • If none qualified: state that clearly                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Decision Criteria

| Signal | Likely Blocking | Likely Not Blocking |
|--------|----------------|---------------------|
| Keywords | crash, stuck, frozen, hang | slow, annoying, wish |
| Functionality | Core features broken | Edge case issues |
| Workaround | None available | User can work around |
| Impact | All users affected | Specific conditions |

---

## 6. SDK Application Pipeline

**Command:** `/new-sdk-app [project-name]`

**Purpose:** Create and set up a new Claude Agent SDK application (TypeScript or Python).

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SDK APPLICATION PIPELINE                               │
└─────────────────────────────────────────────────────────────────────────────┘

User Request: "Create SDK app"
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     STEP 1: FETCH DOCUMENTATION                              │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   WebFetch official docs:                                                    │
│   1. https://docs.claude.com/en/api/agent-sdk/overview                       │
│   2. https://docs.claude.com/en/api/agent-sdk/typescript (or /python)        │
│   3. Relevant guides (Streaming, Permissions, MCP, Subagents, Sessions)      │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│               STEP 2: GATHER REQUIREMENTS (ONE AT A TIME)                    │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Q1: Language? ─────────────▶ TypeScript / Python                           │
│         │                                                                    │
│         ▼                                                                    │
│   Q2: Project name? ─────────▶ my-agent-app                                  │
│         │                                                                    │
│         ▼                                                                    │
│   Q3: Agent type? ───────────▶ Coding / Business / Custom                    │
│         │                                                                    │
│         ▼                                                                    │
│   Q4: Starting point? ───────▶ Minimal / Basic / Specific                    │
│         │                                                                    │
│         ▼                                                                    │
│   Q5: Tooling? ──────────────▶ npm/yarn/pnpm or pip/poetry                   │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        STEP 3: CHECK LATEST VERSIONS                         │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   WebSearch/WebFetch:                                                        │
│   • TypeScript: npmjs.com/package/@anthropic-ai/claude-agent-sdk             │
│   • Python: pypi.org/project/claude-agent-sdk                                │
│                                                                              │
│   Inform user which version will be installed                                │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        STEP 4: CREATE SETUP PLAN                             │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │ TypeScript:                      │ Python:                          │    │
│   │ • npm init -y                    │ • requirements.txt / poetry init │    │
│   │ • package.json type: "module"    │ • python version constraints     │    │
│   │ • tsconfig.json                  │ • virtual environment docs       │    │
│   │ • typecheck script               │                                  │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│   Present plan to user, get confirmation                                     │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                        STEP 5: IMPLEMENTATION                                │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   1. Create project directory                                                │
│   2. Initialize package manager                                              │
│   3. Install SDK: @anthropic-ai/claude-agent-sdk OR claude-agent-sdk         │
│   4. Create starter files (index.ts / main.py)                               │
│   5. Create .env.example with ANTHROPIC_API_KEY                              │
│   6. Add .env to .gitignore                                                  │
│   7. (Optional) Create .claude/ directory structure                          │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 6: VERIFICATION (CRITICAL)                           │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │ TypeScript:                                                         │    │
│   │ 1. npx tsc --noEmit                                                 │    │
│   │ 2. Fix ALL type errors until clean                                  │    │
│   │ 3. DO NOT proceed until types pass                                  │    │
│   │                                                                     │    │
│   │ Python:                                                             │    │
│   │ 1. Verify imports correct                                           │    │
│   │ 2. Check for syntax errors                                          │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
│                                   │                                          │
│                                   ▼                                          │
│           ┌─────────────────────────────────────────┐                        │
│           │     Launch appropriate verifier:        │                        │
│           │     • agent-sdk-verifier-ts             │                        │
│           │     • agent-sdk-verifier-py             │                        │
│           └──────────────────┬──────────────────────┘                        │
│                              │                                               │
│                              ▼                                               │
│           ┌─────────────────────────────────────────┐                        │
│           │   Verifier returns:                     │                        │
│           │   • Overall Status: PASS/WARNINGS/FAIL  │                        │
│           │   • Critical Issues                     │                        │
│           │   • Warnings                            │                        │
│           │   • Recommendations                     │                        │
│           └─────────────────────────────────────────┘                        │
│                              │                                               │
│                              ▼                                               │
│                    Address any issues found                                  │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     STEP 7: GETTING STARTED GUIDE                            │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Provide:                                                                   │
│   • How to set ANTHROPIC_API_KEY                                             │
│   • How to run: npm start / python main.py                                   │
│   • Links to SDK documentation                                               │
│   • Common next steps: custom prompts, tools, permissions, subagents         │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Language-Specific Flow

```
                    ┌─────────────────┐
                    │  User chooses   │
                    │    language     │
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
              ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │   TypeScript    │           │     Python      │
    └────────┬────────┘           └────────┬────────┘
             │                             │
             ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │ npm + tsconfig  │           │ pip + venv      │
    │ @anthropic-ai/  │           │ claude-agent-   │
    │ claude-agent-sdk│           │ sdk             │
    └────────┬────────┘           └────────┬────────┘
             │                             │
             ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │ index.ts        │           │ main.py         │
    │ + types check   │           │ + syntax check  │
    └────────┬────────┘           └────────┬────────┘
             │                             │
             ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │ agent-sdk-      │           │ agent-sdk-      │
    │ verifier-ts     │           │ verifier-py     │
    └─────────────────┘           └─────────────────┘
```

---

## 7. Hookify Analysis Pipeline

**Command:** `/hookify`

**Purpose:** Analyze conversations to find problematic behaviors and generate hook rules.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        HOOKIFY ANALYSIS PIPELINE                            │
└─────────────────────────────────────────────────────────────────────────────┘

User Request: "/hookify" (analyze conversation)
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 1: LAUNCH CONVERSATION ANALYZER                      │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│           ┌─────────────────────────────────────────┐                        │
│           │     conversation-analyzer agent         │                        │
│           │                                         │                        │
│           │     Tools: Read, Grep                   │                        │
│           └──────────────────┬──────────────────────┘                        │
│                              │                                               │
│                              ▼                                               │
│           Search user messages for:                                          │
│           • "Don't use X", "Stop doing Y"                                    │
│           • "Why did you do X?", "That was wrong"                            │
│           • User reverting/fixing Claude's changes                           │
│           • Repeated similar mistakes                                        │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 2: IDENTIFY TOOL PATTERNS                            │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   For each issue found:                                                      │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │ • Which tool: Bash, Edit, Write, MultiEdit                          │    │
│   │ • What action: Specific command or code pattern                     │    │
│   │ • When: During what task/phase                                      │    │
│   │ • Why problematic: User's stated reason                             │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 3: CREATE REGEX PATTERNS                             │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Bash patterns:        Code patterns:          File patterns:               │
│   • rm\s+-rf           • console\.log\(        • \.env$                     │
│   • sudo\s+            • eval\(                • /node_modules/             │
│   • chmod\s+777        • innerHTML\s*=         • dist/|build/               │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 4: CATEGORIZE SEVERITY                               │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐          │
│   │      HIGH        │  │     MEDIUM       │  │       LOW        │          │
│   │  (should block)  │  │    (warn)        │  │   (optional)     │          │
│   │                  │  │                  │  │                  │          │
│   │ • Dangerous cmds │  │ • Style issues   │  │ • Preferences    │          │
│   │ • Security risks │  │ • Wrong files    │  │ • Non-critical   │          │
│   │ • Data loss      │  │ • Missing best   │  │                  │          │
│   │                  │  │   practices      │  │                  │          │
│   └──────────────────┘  └──────────────────┘  └──────────────────┘          │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 5: GENERATE ANALYSIS RESULTS                         │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   ## Hookify Analysis Results                                                │
│                                                                              │
│   ### Issue 1: [Name]                                                        │
│   **Severity**: High/Medium/Low                                              │
│   **Tool**: Bash/Edit/Write                                                  │
│   **Pattern**: `regex_pattern`                                               │
│   **Occurrences**: N times                                                   │
│   **Context**: Description                                                   │
│   **User Reaction**: Quote                                                   │
│                                                                              │
│   **Suggested Rule:**                                                        │
│   - Name: rule-name                                                          │
│   - Event: bash/file                                                         │
│   - Pattern: regex                                                           │
│   - Message: "Warning message"                                               │
│                                                                              │
│   ## Summary                                                                 │
│   Found {N} behaviors: {N} high, {N} medium, {N} low                         │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 6: USER SELECTION                                    │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Present findings to user                                                   │
│   Ask: Which rules do you want to create?                                    │
│   User selects rules to implement                                            │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 7: GENERATE HOOK CONFIGURATION                       │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Create .claude/hookify.*.local.md files                                    │
│   Save rules to .claude directory                                            │
│   Rules will activate on future tool usage                                   │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Code Review After Implementation

**Pattern:** Proactive code review after writing code

**Purpose:** Automatically review code after significant implementation chunks.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  CODE REVIEW AFTER IMPLEMENTATION                           │
└─────────────────────────────────────────────────────────────────────────────┘

User: "Write a function that does X"
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 1: IMPLEMENT CODE                                    │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Assistant writes the requested function/feature                            │
│   Uses Edit/Write tools to create code                                       │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 2: DETECT COMPLETION                                 │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Agent detects:                                                             │
│   • Logical chunk of code was written                                        │
│   • Task appears complete                                                    │
│   • Significant implementation was done                                      │
│                                                                              │
│   Triggers proactive review based on agent description:                      │
│   "Use this agent after implementing a new feature"                          │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 3: LAUNCH CODE REVIEWER                              │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│           ┌─────────────────────────────────────────┐                        │
│           │        code-reviewer agent              │                        │
│           │                                         │                        │
│           │  Input: Recent changes (git diff)       │                        │
│           │  Focus: Bugs, conventions, quality      │                        │
│           │  Threshold: Confidence ≥ 80             │                        │
│           └──────────────────┬──────────────────────┘                        │
│                              │                                               │
│                              ▼                                               │
│           ┌─────────────────────────────────────────┐                        │
│           │   Returns:                              │                        │
│           │   • Critical issues (confidence 90-100) │                        │
│           │   • Important issues (confidence 80-89) │                        │
│           │   • File:line references                │                        │
│           │   • Fix suggestions                     │                        │
│           └─────────────────────────────────────────┘                        │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 4: PRESENT FINDINGS                                  │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   If issues found:                                                           │
│   • Present grouped by severity                                              │
│   • Ask user: "Should I fix these issues?"                                   │
│                                                                              │
│   If no issues:                                                              │
│   • Confirm code meets standards                                             │
│   • Provide brief positive summary                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Triggering Examples

```
<example>
Context: User asked for a function, assistant wrote it
user: "Please write a function that checks if a number is prime"
assistant: [Writes isPrime function using Edit tool]
<commentary>
Since a logical chunk of code was written and the task was completed,
now use the code-reviewer agent to review the code.
</commentary>
assistant: "Now let me use the code-reviewer agent to review the code"
[Launches code-reviewer agent]
</example>
```

---

## 9. Agent Creation Pipeline

**Trigger:** User asks to "create an agent" or describes needed agent functionality

**Purpose:** Generate a new agent configuration using AI-assisted generation.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       AGENT CREATION PIPELINE                               │
└─────────────────────────────────────────────────────────────────────────────┘

User: "Create an agent that reviews API documentation"
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 1: LAUNCH AGENT-CREATOR                              │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│           ┌─────────────────────────────────────────┐                        │
│           │        agent-creator agent              │                        │
│           │        (uses agent-creator prompt)      │                        │
│           │                                         │                        │
│           │  Input: User's description of need      │                        │
│           │  Context: CLAUDE.md project guidelines  │                        │
│           └──────────────────┬──────────────────────┘                        │
│                              │                                               │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 2: EXTRACT CORE INTENT                               │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   • Identify fundamental purpose                                             │
│   • Determine key responsibilities                                           │
│   • Define success criteria                                                  │
│   • Consider project context from CLAUDE.md                                  │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 3: DESIGN EXPERT PERSONA                             │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   • Create compelling expert identity                                        │
│   • Embody deep domain knowledge                                             │
│   • Inspire confidence in outputs                                            │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 4: ARCHITECT SYSTEM PROMPT                           │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Structure:                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │ You are [role] specializing in [domain]...                          │    │
│   │                                                                     │    │
│   │ **Your Core Responsibilities:**                                     │    │
│   │ 1. [Primary task]                                                   │    │
│   │ 2. [Secondary task]                                                 │    │
│   │ 3. [Additional tasks]                                               │    │
│   │                                                                     │    │
│   │ **Process:**                                                        │    │
│   │ 1. [Step 1]                                                         │    │
│   │ 2. [Step 2]                                                         │    │
│   │ ...                                                                 │    │
│   │                                                                     │    │
│   │ **Quality Standards:**                                              │    │
│   │ - [Standard 1]                                                      │    │
│   │ - [Standard 2]                                                      │    │
│   │                                                                     │    │
│   │ **Output Format:**                                                  │    │
│   │ [Specification]                                                     │    │
│   │                                                                     │    │
│   │ **Edge Cases:**                                                     │    │
│   │ - [Case 1]: [Handling]                                              │    │
│   │ - [Case 2]: [Handling]                                              │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 5: GENERATE JSON OUTPUT                              │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   {                                                                          │
│     "identifier": "api-docs-reviewer",                                       │
│     "whenToUse": "Use this agent when...\n\n<example>...",                   │
│     "systemPrompt": "You are an expert..."                                   │
│   }                                                                          │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 6: CREATE AGENT FILE                                 │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Write to agents/api-docs-reviewer.md:                                      │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │ ---                                                                 │    │
│   │ name: api-docs-reviewer                                             │    │
│   │ description: Use this agent when...                                 │    │
│   │ model: inherit                                                      │    │
│   │ color: blue                                                         │    │
│   │ ---                                                                 │    │
│   │                                                                     │    │
│   │ [System Prompt Content]                                             │    │
│   └─────────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 7: EXPLAIN TO USER                                   │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   Summary:                                                                   │
│   • What the agent does                                                      │
│   • When it will trigger                                                     │
│   • Where it was saved                                                       │
│   • How to test it                                                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Plugin Validation Pipeline

**Trigger:** User asks to "validate my plugin" or "check plugin structure"

**Purpose:** Comprehensive validation of Claude Code plugin structure and components.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      PLUGIN VALIDATION PIPELINE                             │
└─────────────────────────────────────────────────────────────────────────────┘

User: "Validate my plugin"
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 1: LAUNCH PLUGIN-VALIDATOR                           │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│           ┌─────────────────────────────────────────┐                        │
│           │        plugin-validator agent           │                        │
│           │                                         │                        │
│           │  Tools: Read, Glob, Grep, Bash          │                        │
│           └──────────────────┬──────────────────────┘                        │
│                              │                                               │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 2: LOCATE PLUGIN ROOT                                │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   • Find .claude-plugin/plugin.json                                          │
│   • Verify plugin directory structure                                        │
│   • Note plugin location (project vs marketplace)                            │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 3: VALIDATE COMPONENTS                               │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐       │
│   │   Manifest   │ │   Commands   │ │    Agents    │ │    Skills    │       │
│   │              │ │              │ │              │ │              │       │
│   │ • JSON valid │ │ • Frontmatter│ │ • Frontmatter│ │ • SKILL.md   │       │
│   │ • name field │ │ • description│ │ • name       │ │ • name       │       │
│   │ • kebab-case │ │ • tools list │ │ • description│ │ • description│       │
│   │              │ │ • content    │ │ • model      │ │ • references │       │
│   │              │ │              │ │ • color      │ │              │       │
│   └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘       │
│                                                                              │
│   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                        │
│   │    Hooks     │ │     MCP      │ │   Security   │                        │
│   │              │ │              │ │              │                        │
│   │ • Valid JSON │ │ • Config OK  │ │ • No secrets │                        │
│   │ • Event names│ │ • HTTPS/WSS  │ │ • HTTPS only │                        │
│   │ • matcher +  │ │ • Plugin root│ │ • No creds   │                        │
│   │   hooks array│ │   variable   │ │              │                        │
│   └──────────────┘ └──────────────┘ └──────────────┘                        │
└──────────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STEP 4: GENERATE VALIDATION REPORT                        │
│  ────────────────────────────────────────────────────────────────────────    │
│                                                                              │
│   ## Plugin Validation Report                                                │
│                                                                              │
│   ### Plugin: [name]                                                         │
│   Location: [path]                                                           │
│                                                                              │
│   ### Summary                                                                │
│   [Overall assessment - pass/fail with key stats]                            │
│                                                                              │
│   ### Critical Issues ([count])                                              │
│   - `file/path` - [Issue] - [Fix]                                            │
│                                                                              │
│   ### Warnings ([count])                                                     │
│   - `file/path` - [Issue] - [Recommendation]                                 │
│                                                                              │
│   ### Component Summary                                                      │
│   - Commands: X found, Y valid                                               │
│   - Agents: X found, Y valid                                                 │
│   - Skills: X found, Y valid                                                 │
│   - Hooks: present/not present, valid/invalid                                │
│   - MCP Servers: X configured                                                │
│                                                                              │
│   ### Positive Findings                                                      │
│   - [What's done well]                                                       │
│                                                                              │
│   ### Recommendations                                                        │
│   1. [Priority fix]                                                          │
│   2. [Secondary fix]                                                         │
│                                                                              │
│   ### Overall Assessment                                                     │
│   [PASS/FAIL] - [Reasoning]                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Validation Checklist

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     COMPONENT VALIDATION MATRIX                             │
├─────────────────────────────────────────────────────────────────────────────┤
│ Component │ Required Fields    │ Format Rules        │ Quality Checks      │
├───────────┼────────────────────┼─────────────────────┼─────────────────────┤
│ manifest  │ name               │ kebab-case          │ No unknown fields   │
├───────────┼────────────────────┼─────────────────────┼─────────────────────┤
│ commands  │ description        │ YAML frontmatter    │ Markdown content    │
├───────────┼────────────────────┼─────────────────────┼─────────────────────┤
│ agents    │ name, description, │ lowercase hyphens   │ Examples present    │
│           │ model, color       │ 3-50 chars          │ Prompt substantial  │
├───────────┼────────────────────┼─────────────────────┼─────────────────────┤
│ skills    │ name, description  │ SKILL.md required   │ References exist    │
├───────────┼────────────────────┼─────────────────────┼─────────────────────┤
│ hooks     │ matcher, hooks[]   │ Valid event names   │ Scripts exist       │
├───────────┼────────────────────┼─────────────────────┼─────────────────────┤
│ MCP       │ server config      │ Valid JSON          │ HTTPS/WSS only      │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Summary

This documentation covers **10 major agent pipelines** in Claude Code:

| Pipeline | Command/Trigger | Agents Used | Key Feature |
|----------|-----------------|-------------|-------------|
| Feature Development | /feature-dev | code-explorer, code-architect, code-reviewer | 7-phase workflow |
| PR Review | /review-pr | 6 specialized reviewers | Parallel/sequential modes |
| Plugin Creation | /create-plugin | agent-creator, skill-reviewer, plugin-validator | 8-phase workflow |
| Issue Deduplication | /dedupe | 5 parallel search + filter agent | Multi-strategy search |
| Oncall Triage | /oncall-triage | - | Conservative labeling |
| SDK Application | /new-sdk-app | agent-sdk-verifier-ts/py | Language-specific |
| Hookify Analysis | /hookify | conversation-analyzer | Pattern extraction |
| Code Review After Impl | Proactive | code-reviewer | Automatic triggering |
| Agent Creation | User request | agent-creator | JSON generation |
| Plugin Validation | User request | plugin-validator | Comprehensive checks |

**Total unique agents across all pipelines: 15+**
