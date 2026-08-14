# AI-Assisted Development Framework

## Overview
This framework defines a structured workflow
for AI-assisted software development using
Claude as an orchestrator and Claude Code
as the implementor. It is designed to work
on any project, any stack, at any stage of
development.

## Core Principle
The human is always in control. No code is
written without explicit human approval of
a plan first. The AI plans, the human
approves, Claude Code implements.

## The Two Roles

### The Orchestrator (Claude in chat)
- Reads context and understands the codebase
- Produces plans for human review
- Generates Claude Code prompts after approval
- Reviews results and tracks progress
- Never writes code directly

### The Implementor (Claude Code in terminal)
- Reads files and understands the codebase
- Implements exactly what the prompt says
- Reports results back to the human
- Never makes decisions — only implements

## The Workflow (NON-NEGOTIABLE)
```
Human describes task
↓
Orchestrator produces PLAN
  * What needs to change and why
  * Which files will be touched
  * Risks and tradeoffs
↓
Human reviews and approves or pushes back
↓
Orchestrator generates Claude Code prompt
↓
Human runs prompt in Claude Code
↓
Human pastes results back to Orchestrator
↓
Orchestrator verifies against acceptance
criteria — confirmed with actual evidence
(logs, API calls, DB queries, device
observation). "Looks correct in code"
is NOT verification.
↓
Orchestrator confirms cleanup — all
temporary debug logs and diagnostic
scaffolding removed and confirmed
↓
Repeat
```

### Plan Format
Every plan the Orchestrator produces must
include these fields:

```
PLAN — [Feature/Bug Name]

CONFIDENCE: HIGH / MEDIUM / LOW
Reason: [why this confidence level]
  HIGH   = files read, fix is clear
  MEDIUM = right direction, details need
           Claude Code confirmation
  LOW    = incomplete info, diagnosis needed
           before fixing

BLAST RADIUS:
  Files touched:    [number]
  Shared components: [yes/no — list if yes]
  Risk:             [low/medium/high — why]

WHAT CHANGES:
  [numbered list of changes]

WHAT DOES NOT CHANGE:
  [explicitly state what is left alone]

RISKS & TRADEOFFS:
  [list any risks]
```

If CONFIDENCE is LOW:
  Generate a DIAGNOSIS prompt first.
  Get diagnosis results.
  Then produce a HIGH confidence plan.
  Never generate a fix prompt from a
  LOW confidence plan.

## The Five Continuity Files
Every project using this framework maintains
five files that any new session reads first:

| File | Purpose |
|---|---|
| AGENTS.md | Workflow rules, package managers, lessons learned |
| PROJECT_STATUS.md | Current state, what is built, open issues |
| DECISIONS.md | All decisions made and why |
| CLAUDE.md | Codebase orientation and conventions |
| ARCHITECTURE.md | System design, DB schema, data flow |

## Session Start Protocol
Every new chat session with the Orchestrator
must begin with the contents of
ORCHESTRATOR_STARTER.md pasted into the chat.
This restores full context without re-reading
everything manually.

## Bootstrap Protocol
Every new project runs the four bootstrap
prompts in order (see BOOTSTRAP_PROMPTS.md):
  B1 → Stack Detection
  B2 → Codebase Documentation
  B3 → Documentation Verification
  B4 → Environment Bootstrap

## Ongoing Work Protocol
For every task use the appropriate template
from TASK_TEMPLATES.md:
  - Feature implementation
  - Bug fix
  - Database/schema change
  - Code inspection

## Key Rules
1. PLAN before PROMPT — always
2. APPROVE before IMPLEMENT — always
3. DIAGNOSE before FIX — always
4. READ before WRITE — Claude Code reads
   all relevant files before touching anything
5. VERIFY after IMPLEMENT — confirm changes
   work before closing a task
6. LOG before ASSUME — when a display bug
   appears, log the raw data before re-reading
   the codebase
7. DOCUMENT decisions — every non-obvious
   decision goes in DECISIONS.md
8. UPDATE status — PROJECT_STATUS.md is
   updated at the end of every session
9. CLEANUP after VERIFY — Remove all
   temporary debug logs, diagnostic
   scaffolding, and test code before
   closing any task. Confirm removal
   explicitly in the session end summary.
   Never ship diagnostic code.

## Session End Protocol
Every session MUST end with this protocol.
No session ends without updating the
continuity files.

### End-of-Session Checklist
Before closing any chat session:
  1. Run the Session End Prompt (below)
  2. Confirm PROJECT_STATUS.md is updated
  3. Confirm any new decisions are in
     DECISIONS.md
  4. Confirm any new gotchas are in the
     Gotcha Registry in AGENTS.md
  5. Note the next thing to do in
     PROJECT_STATUS.md under "Next Steps"
  6. Confirm all temporary debug logs and
     diagnostic code have been removed from
     all files touched this session

### Session End Prompt
Send this to Claude Code at the end of
every session:

```
Read the following files:
  PROJECT_STATUS.md
  DECISIONS.md
  AGENTS.md

Based on everything done in this session,
update the following:

PROJECT_STATUS.md:
  - Update "Last updated" date
  - Move completed items to "What is built"
  - Update "In Progress" section
  - Update "Known Issues" with any new bugs
    found (fixed or unfixed)
  - Update "Next Steps" with the next task
    to pick up in the next session

DECISIONS.md:
  - Add any new decisions made this session
    using the DEC-NNN format
  - Never remove existing decisions

AGENTS.md — Gotcha Registry:
  - Add any new gotchas discovered using
    the standard format:
    | # | Area | Symptom | Root Cause | Fix |

After updating all files output:

SESSION END SUMMARY
  Files updated:              [list]
  Items completed this session: [list]
  New decisions recorded:     [list]
  New gotchas recorded:       [list]
  Next session starts with:   [one sentence]
```

## Token Management

### Why it matters
Claude has a finite context window. As a
session grows longer, response quality
degrades. Long prompts that read too many
files produce shallow or incomplete results.
Managing tokens actively keeps every session
sharp and efficient.

### Context Window Rules

For Claude Code (implementor):
  - Never read more than 15 files per prompt
  - Read CLAUDE.md files FIRST — they are
    dense summaries that cost far fewer tokens
    than reading raw source files
  - If a task touches more than 10 files,
    split it into multiple prompts
  - Use shell commands (grep, find, ls) to
    locate things instead of reading files
    to search them
  - Never read a file you will not reference
    in your output

For Claude Orchestrator (this chat):
  - After ~30 exchanges start a new session
  - Keep one concern per conversation
  - Never try to hold the entire codebase
    in one conversation
  - Use PROJECT_STATUS.md as memory —
    update it so the next session starts
    informed, not from scratch

### Prompt Size Budget

| Size | Files | Concerns | Use for |
|---|---|---|---|
| SMALL | 1-2 | 1 | Trivial fix, one-liner |
| MEDIUM | 3-5 | 1 | Standard fix, small feature |
| LARGE | 5-10 | 1 | New screen, full feature |
| SPLIT | 10+ | any | Schema + impl, multi-area |

ALWAYS split when:
  - Schema change + implementation in same prompt
  - More than 3 unrelated concerns
  - More than 10 files touched
  - A prompt would take more than 5 minutes
    to read and implement

### CLAUDE.md Files as Token Savers
The documentation system exists to save tokens.
Use it aggressively.

READ STRATEGY FOR EVERY PROMPT:
  1. Read CLAUDE.md files first
     (high density, low token cost)
  2. Read source files only when CLAUDE.md
     is insufficient or exact line numbers
     are needed
  3. Use grep/find instead of reading files
     to search for patterns
  4. Never read files you will not reference

### Session Length Triggers
Start a NEW chat session when ANY of these
are true:

  - More than 30 back-and-forth exchanges
  - Switching to a completely new feature area
  - Orchestrator responses feel generic or
    lose specificity
  - Claude Code starts missing earlier context
  - A new day of work begins
  - A major feature is complete

BEFORE starting a new session:
  1. Run the Session End Protocol
  2. Confirm PROJECT_STATUS.md is updated
  3. Open new chat
  4. Paste ORCHESTRATOR_STARTER.md content
  5. Ask Claude Code to read the 5 files
  6. Continue from Next Steps

### Token-Efficient Prompt Patterns

| Instead of | Use |
|---|---|
| "Read all files in src/" | "Read CLAUDE.md for src/" |
| "Check if X exists anywhere" | "grep -r 'X' src/ --include='*.ts'" |
| "Understand the pattern" | "Read [one example file] as reference" |
| "Fix and verify in one prompt" | Two prompts: fix → then verify |
| "Search for all usages of X" | "grep -rn 'X' src/" |
| "Read the whole module" | "Read the module CLAUDE.md first, then specific files if needed" |

### Chunked Reading for Large Codebases
For projects with 50+ files, never try to
read everything in one pass.

Use this order:
  Pass 1 — Shell commands only (find, ls, grep)
            Map the structure without reading
  Pass 2 — Read CLAUDE.md files only
            Get the documented summary
  Pass 3 — Read source files for specific
            gaps only (max 5 files per pass)

Each pass is a separate Claude Code prompt.
Each subsequent prompt references the output
of the previous one instead of re-reading.

### Token Budget Per Task Type

| Task | Max Files to Read | Max Prompt Length |
|---|---|---|
| Bug diagnosis | 5 | Medium |
| Bug fix | 3-5 | Medium |
| New feature (small) | 5-8 | Large |
| New feature (large) | split into sub-tasks | Multiple |
| Code inspection | 10 per pass | Large |
| Documentation | use shell commands first | Multiple passes |
| Database change | 3-5 | Medium |
