# AI-Assisted Development Framework
## The orchestrated workflow for building software with Claude + Claude Code

---

## What is this?

This framework defines a structured workflow for building software with two AI roles working together: an **Orchestrator** (Claude in a chat window) that analyses requests, writes plans, and generates implementation prompts, and an **Implementor** (Claude Code in a terminal) that reads files and executes those prompts precisely. The core principle is that no code is written without the human approving a plan first — Claude plans, you approve, Claude Code implements. This solves the most common failure mode of AI-assisted development: code that gets written before anyone is sure what the right change is.

---

## How it works

```
┌─────────────────────────────────────────────────┐
│                                                 │
│   Human describes task                          │
│        ↓                                        │
│   Orchestrator (Claude chat) produces PLAN      │
│        ↓                                        │
│   Human approves or pushes back                 │
│        ↓                                        │
│   Orchestrator generates Claude Code prompt     │
│        ↓                                        │
│   Human runs prompt in Claude Code (terminal)   │
│        ↓                                        │
│   Human pastes results back to Orchestrator     │
│        ↓                                        │
│   Orchestrator reviews and confirms             │
│        ↓                                        │
│   Repeat                                        │
│                                                 │
└─────────────────────────────────────────────────┘
```

**The 8 workflow steps:**

1. Human describes a feature or bug
2. Orchestrator produces a PLAN (confidence level, blast radius, what changes, what doesn't)
3. If confidence is LOW: Orchestrator generates a diagnosis prompt first, then replans at HIGH confidence
4. Human approves or pushes back on the plan
5. Orchestrator generates the Claude Code prompt
6. Human runs it in Claude Code and pastes the results back
7. Orchestrator reviews the results and confirms
8. Repeat until the task is complete

---

## The Two Roles

| Role | Tool | Responsibility |
|---|---|---|
| Orchestrator | Claude (chat window) | Reads context, produces plans, generates Claude Code prompts, reviews results, tracks progress. Never writes code directly. |
| Implementor | Claude Code (terminal) | Reads files, implements exactly what the prompt says, reports results. Never makes decisions — only implements. |

---

## The Five Continuity Files

These five files live at the project root. Every new session reads them first to restore full context without re-reading the entire codebase.

| File | Purpose | Updated when |
|---|---|---|
| `AGENTS.md` | Package manager rules, dev commands, Gotcha Registry, workflow rules | End of every session (new gotchas); when new lessons are learned |
| `PROJECT_STATUS.md` | What is built, in progress, not started, known issues, next steps, post-MVP backlog | End of every session |
| `DECISIONS.md` | Every architectural and non-obvious decision, with reason and rejected alternatives | When a new decision is made |
| `CLAUDE.md` | Codebase orientation: stack, directory map, domain model, conventions, gotchas | After major refactors or structural changes |
| `ARCHITECTURE.md` | System design, DB schema, data flow, external integrations, auth model | After schema changes or architectural shifts |

---

## Getting Started on a New Project

### Step 1 — Copy the framework

Copy the `framework/` directory into the root of your new project:

```bash
cp -r /path/to/this/framework /path/to/your/project/framework
```

The framework files live alongside your source code and are committed to your repo.

### Step 2 — Run the Bootstrap Sequence

Open Claude Code in your project directory and run these prompts **in order**. Copy each prompt from `framework/BOOTSTRAP_PROMPTS.md` and paste it into Claude Code.

| Prompt | What it does | When to run |
|---|---|---|
| **B1 — Stack Detection** | Detects your tech stack, package managers, and infrastructure. If the project is empty, asks you what stack to use. | First — always |
| **B2-EXPLORE** | Maps the directory structure using shell commands only. No file reads. Produces a reading priority order for B2-DOCUMENT. | After B1 |
| **B2-DOCUMENT** | Reads up to 15 source files in priority order and creates all five continuity files (CLAUDE.md, ARCHITECTURE.md, AGENTS.md, PROJECT_STATUS.md, DECISIONS.md). Also creates CLAUDE.md in each key subdirectory. | After B2-EXPLORE — paste B2-EXPLORE output into the prompt |
| **B3 — Documentation Verification** | Closes gaps flagged in B2-DOCUMENT's unverified items report. Patches docs with ground-truth information from source files. | After B2-DOCUMENT — paste the unverified items list into the prompt |
| **B4 — Environment Bootstrap** | Installs dependencies, copies `.env.example`, starts Docker infra, runs migrations, seeds the database, starts the dev server. | After B3 |

**If the project has existing code:** B1 detects the stack automatically. B2-EXPLORE maps it. B2-DOCUMENT documents it. B3 verifies it. B4 gets it running.

**If the project is empty:** B1 asks you six questions about your stack before doing anything. After you answer, scaffold the project, then run B2-EXPLORE through B4.

### Step 3 — Start the Orchestrator session

1. Open a new Claude chat (claude.ai or the Claude desktop app)
2. Open `framework/ORCHESTRATOR_STARTER.md`
3. Copy everything between `---START---` and `---END---`
4. Replace `[PROJECT NAME]` with your actual project name
5. Paste it as your first message in the new chat
6. The Orchestrator will ask Claude Code to read the five continuity files and summarise the current project state

### Step 4 — Start building

From here, every piece of work follows the same loop:

1. Tell the Orchestrator what you want to build or fix
2. Wait for the plan — review the confidence level and blast radius
3. Approve (or push back) — the Orchestrator will not generate a prompt without your approval
4. Copy the generated Claude Code prompt, run it in your terminal
5. Paste the results back into the Orchestrator chat
6. Orchestrator confirms the result or flags issues
7. Repeat

---

## Starting a New Chat Session

Start a **new** Orchestrator chat session when any of these are true:

- More than ~30 back-and-forth exchanges in the current chat
- Switching to a completely different feature area
- Orchestrator responses start feeling generic or losing specificity
- Claude Code starts missing context from earlier in the session
- A new day of work begins
- A major feature is complete

**Steps to start a new session cleanly:**

1. Run the Session End Protocol in the current session (see below)
2. Confirm `PROJECT_STATUS.md` is updated
3. Open a new Claude chat
4. Paste the `ORCHESTRATOR_STARTER.md` content (replace `[PROJECT NAME]`)
5. The Orchestrator asks Claude Code to read the five continuity files
6. Pick up from "Next Steps" in `PROJECT_STATUS.md`

---

## Ending a Session

The Session End Protocol is **non-negotiable**. It is what makes the next session start informed instead of from scratch.

**Why it matters:** The Orchestrator has no memory between chats. `PROJECT_STATUS.md` is its memory. If you skip the end protocol, the next session starts blind.

**Steps to end a session:**

1. Copy the Session End Prompt from `framework/FRAMEWORK.md` (under "Session End Protocol")
2. Paste it into Claude Code in your terminal
3. Claude Code updates three files automatically:
   - **`PROJECT_STATUS.md`** — moves completed items, updates in-progress, records new bugs, sets next steps
   - **`DECISIONS.md`** — appends any new decisions made this session
   - **`AGENTS.md` Gotcha Registry** — appends any new runtime gotchas discovered
4. Claude Code outputs a SESSION END SUMMARY — review it before closing

---

## Available Task Templates

All templates live in `framework/TASK_TEMPLATES.md`. Copy the relevant template, fill in the `[BRACKETED]` sections, and paste it as a starting point for the Orchestrator's prompt generation.

| Template | Use when |
|---|---|
| **1 — Feature Implementation** | Building something new that does not exist yet |
| **2 — Bug Fix (Diagnosis)** | Something is broken — run this first to find root cause without making changes |
| **2 — Bug Fix (Fix)** | Root cause confirmed — run this to apply the targeted fix |
| **3 — Database Schema Change** | Adding new models, fields, or relations to the database |
| **4 — Code Inspection** | Pre-release review, after a major feature, or when something feels wrong |
| **5 — Debug Toolkit** | Runtime bug with no obvious code cause — classify the layer, add targeted logs, capture output |
| **6 — Post-MVP Backlog Entry** | Deferring a feature or fix that is out of current scope |

---

## Key Rules (Quick Reference)

**Always:**

- ✅ Plan before prompting
- ✅ Get human approval before generating implementation prompts
- ✅ Diagnose before fixing — never jump to a fix from a LOW confidence plan
- ✅ Read `CLAUDE.md` files before reading source files
- ✅ Check the Gotcha Registry in `AGENTS.md` before starting any debugging session
- ✅ Run the Session End Protocol before closing any chat session
- ✅ Start a new Orchestrator session after ~30 exchanges
- ✅ Use the correct package manager per `AGENTS.md` — never mix them
- ✅ Verify implementation against acceptance criteria before closing a task

**Never:**

- ❌ Generate a prompt without plan approval
- ❌ Generate a fix prompt from a LOW confidence plan — diagnose first
- ❌ Trust `CLAUDE.md` documentation over actual runtime evidence
- ❌ Read more than 15 files in a single Claude Code prompt
- ❌ Mix package managers (e.g. don't use `npm install` in a `pnpm` project)
- ❌ Skip the Session End Protocol

---

## Debugging Quick Reference

### Classify the symptom layer first

Before adding any logs, identify which
layer is producing the wrong output:

| Symptom | Layer | Where to look |
|---|---|---|
| Right data sent, wrong response | Network/API | Log raw API response immediately after the call |
| Right response, wrong state | State/Store | Log state values after the response is processed |
| Right state, wrong UI | Render | Log props and data at the top of the render function |
| Right UI, wrong navigation | Routing | Log route params and navigation calls on screen mount |
| Works sometimes, not always | Timing/Race | Log timestamps at each step to find the sequence |
| Correct locally, wrong in staging | Config/Env | Compare env vars between environments |

### Log before you read

When a bug appears at runtime:
1. Add a temporary tagged log at the
   suspected layer
2. Reproduce the bug
3. Read the log output
4. Diagnose from evidence
5. Fix
6. Remove all temporary logs
7. Confirm removal

Never re-read the codebase before
checking runtime output first.

### General log capture pattern

```
Start your runtime with log output visible
[YOUR DEV SERVER COMMAND]

Add temporary tagged logs in your code:
[TAG] log message: { key: value }

Filter log output to your tag:
[YOUR LOG FILTER COMMAND] | [FILTER FOR TAG]

After diagnosis — remove ALL tagged logs
Search for your tag prefix to find them all
```

### Check these first when stuck

- Is the environment variable set correctly?
- Is the service/server actually running?
- Is the correct package manager being used?
- Is there a cached/stale value interfering?
- Is the route/handler declared in the
  right order?
- Is an explicit condition disabling the
  query or fetch?
- Is there a known gotcha in AGENTS.md
  for this symptom?

### Specific commands for your stack

The commands for your runtime, framework,
database, and device are documented in
your project's AGENTS.md — not here.
This framework is stack-agnostic; the
project-specific commands belong in the
project documentation.

---

## Token Management Quick Reference

Claude has a finite context window. These rules keep every session sharp.

| Rule | Detail |
|---|---|
| Session length | Start a new chat after ~30 exchanges |
| Files per prompt | Maximum 15 source files |
| Read order | `CLAUDE.md` files first; source files only for gaps |
| Large tasks | Split into multiple prompts — never combine schema change + implementation |
| Searching | Use shell search commands (grep/find on Unix, findstr on Windows) instead of reading files |
| Schema + impl | Always two separate Claude Code prompts |
| Large codebases (50+ files) | Pass 1: shell commands only → Pass 2: CLAUDE.md files → Pass 3: targeted source reads |

**Prompt size guide:**

| Size | Files to read | Use for |
|---|---|---|
| SMALL | 1-2 | Trivial one-liner fix |
| MEDIUM | 3-5 | Standard bug fix, small change |
| LARGE | 5-10 | New screen, complete feature |
| SPLIT | 10+ | Split into multiple prompts |

---

## Framework Files Reference

| File | Purpose |
|---|---|
| `README.md` | This file — how to use the framework |
| `FRAMEWORK.md` | Complete rules, protocols, and token management guidelines |
| `ORCHESTRATOR_STARTER.md` | Paste into every new Orchestrator chat session to restore context |
| `BOOTSTRAP_PROMPTS.md` | B1 through B4 prompts for bootstrapping any new project |
| `TASK_TEMPLATES.md` | Six reusable prompt templates for features, bugs, schema changes, inspections, debugging, and backlog entries |
