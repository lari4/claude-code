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
