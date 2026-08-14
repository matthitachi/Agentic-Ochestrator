# Bootstrap Prompts
Run these four prompts IN ORDER on any new
project. Each prompt builds on the previous.

---

## B1 — Stack Detection

### When to use
Run this FIRST on any project — whether the
codebase already exists or is empty.

### The Prompt
```
STACK DETECTION

Check whether the project directory contains existing code or is empty.

If the project HAS existing code:
Read the following files if they exist:
  package.json (root and any subdirectories)
  requirements.txt / pyproject.toml (Python)
  go.mod (Go)
  Cargo.toml (Rust)
  pom.xml / build.gradle (Java/Kotlin)
  Gemfile (Ruby)
  composer.json (PHP)
  docker-compose.yml
  .env.example
  README.md (root and any subdirectories)

Also check for lockfiles to confirm the package manager in use:
  package-lock.json → npm
  yarn.lock → yarn
  pnpm-lock.yaml → pnpm
  bun.lockb → bun

Report:
  PROJECT TYPE: [monorepo / single app / microservices]
  BACKEND: [framework, language, version]
  FRONTEND: [framework, language, version]
  DATABASE: [type and ORM if any]
  CACHE: [Redis / Memcached / none]
  PACKAGE MANAGERS: [directory] → [package manager]
  INFRASTRUCTURE: [Docker / K8s / none]
  KEY DEPENDENCIES: [list top 10]

If the project IS empty:
Report: PROJECT IS EMPTY

Then ask the human:
  1. What is the project name?
  2. What is the backend stack? (language, framework, version)
  3. What is the frontend stack? (web / mobile / desktop, framework)
  4. What database will you use?
  5. What package manager for each?
  6. Do you want Docker for local infra?

Wait for answers before doing anything else.
Do not scaffold anything without confirmation.
```

---

## B2-EXPLORE — Codebase Structure Mapping

### When to use
Run after B1 confirms the stack, BEFORE
writing any documentation. Maps the structure
using shell commands only — no deep file reads.
This pass costs very few tokens and produces
the reading plan for B2-DOCUMENT.

### The Prompt
```
B2-EXPLORE — CODEBASE STRUCTURE MAPPING

TASK: Map the structure only. Do not read file
contents in depth. Do not write documentation yet.

STEP 1 — File tree
Run:
  find . -type f \
    -not -path '*/node_modules/*' \
    -not -path '*/.git/*' \
    -not -path '*/dist/*' \
    -not -path '*/build/*' \
    -not -path '*/.expo/*' \
    | sort

Output the complete file tree.

STEP 2 — Read only these files
  package.json (root + any subdirectory)
  README.md (root + any subdirectory)
  docker-compose.yml (if exists)
  .env.example (if exists)
  Any main entry point file
    (main.ts, index.ts, app.py, main.go, etc.)

STEP 3 — Output structure map
Produce a structured map:

DIRECTORY STRUCTURE:
  [indented tree with one-line purpose per dir]

TECH STACK:
  [confirmed from package.json and README]

ENTRY POINTS:
  [list of main files and what they do]

KEY DIRECTORIES:
  [list with one-line description each]

READING PRIORITY ORDER:
  [list the order Claude Code should read files
   in B2-DOCUMENT for maximum efficiency —
   most important/foundational files first]

Do NOT create any documentation files yet.
Output only the structure map.

```

---

## B2-DOCUMENT — Codebase Documentation

### When to use
Run after B2-EXPLORE. Paste the B2-EXPLORE
output into the context section below, then
send. Creates all five continuity files.

### The Prompt
```
B2-DOCUMENT — CODEBASE DOCUMENTATION

CONTEXT: B2-EXPLORE has been completed.
The structure map is:
[PASTE B2-EXPLORE OUTPUT HERE]

You are a senior software architect. Using
this map as your guide, read files in the
READING PRIORITY ORDER listed above, then
create documentation that allows any future
AI agent to orient quickly without reading
every file from scratch.

TOKEN RULES
  * Read foundational files first
    (entities, models, core types)
  * Skip generated files, dist/, build/
  * If a directory has many similar files
    (e.g. 20 repository files), read 2-3 as
    examples and document the pattern, not
    each file individually
  * Stop reading and start writing when you
    have enough to document the pattern

CREATE THESE FILES IN ORDER:

1. CLAUDE.md (root)
   Include:
   * Project overview (2 sentences)
   * Tech stack table with versions
   * Directory map with one-line descriptions
   * Key domain concepts and data model
   * Data flow (request lifecycle)
   * Development setup (install, run, test)
   * Conventions and patterns:
       Naming conventions
       File organisation
       State management (if frontend)
       API design patterns (if backend)
       Error handling strategy
       Testing approach
   * Key files table (file → purpose)
   * Environment variables table
   * Known gotchas

2. ARCHITECTURE.md
   Include:
   * System context (ASCII diagram)
   * Component diagram
   * Database schema (if applicable)
   * External integrations
   * Auth/security model
   * Deployment topology

3. AGENTS.md
   Include these required sections:
   * Project name and one-line description
   * Tech stack summary
   * Package manager rules (CRITICAL — specify
     exact package manager per directory,
     e.g. "backend: pnpm", "mobile: bun")
   * Local development commands
   * Gotcha Registry (REQUIRED — always
     create this section, even if empty.
     Future agents check this BEFORE
     debugging anything):

     ## Gotcha Registry
     Add every non-obvious runtime discovery
     here. Check this section BEFORE
     diagnosing any bug — the answer may
     already be here.

     | # | Area | Symptom | Root Cause | Fix |
     |---|---|---|---|---|
     (empty — populate as gotchas are found)

     ### How to add a gotcha
     When something unexpected is discovered:
       1. Add it to this table immediately
       2. Note it in the session end summary
       3. Reference it in the relevant
          CLAUDE.md section

   * Workflow rules (copy from framework
     AGENTS.md template — plan before prompt,
     approve before implement, diagnose
     before fix, read before write,
     verify after implement (with evidence),
     cleanup after verify (remove debug logs),
     document decisions, update status)

4. PROJECT_STATUS.md
   Include:
   * Last updated: [date]
   * Project phase:
     [planning / development / testing / production]
   * What is built and working: [list]
   * In progress: [list]
   * Not started: [list]
   * Known issues: [list]
   * Next steps: [list]
   * Post-MVP Backlog: (empty table, ready
     to be populated — see TASK_TEMPLATES.md
     Template 6 for format)

5. DECISIONS.md
   Start with any decisions already visible
   in the codebase (framework choice, DB
   choice, patterns used). Format:

   DEC-001: [Decision Title]
     Decision: [what was decided]
     Reason: [why]
     Rejected: [what was considered and not chosen]

6. CLAUDE.md in each meaningful subdirectory
   Each file must include:
   * Purpose (2-3 sentences)
   * Contents table (file → what it does)
   * Patterns used in this layer
   * Dependencies (what it needs, what needs it)
   * How to extend (step by step)
   * Gotchas


AFTER CREATING ALL FILES
Output:
  1. List of files created
  2. One-paragraph project summary
  3. Unverified items for B3
  4. TOKEN USAGE NOTE: how many files were
     read vs skipped

CONSTRAINTS
  * Do not modify any existing source files
  * Only create .md documentation files
  * If a directory only contains generated
    code or assets, create a minimal CLAUDE.md
  * Be concise — prefer tables and bullets
    over prose
  * Write for senior engineers new to this
    specific codebase
```

---

## B3 — Documentation Verification

### When to use
Run after B2. Closes any gaps flagged in
the B2 verification report.

### The Prompt
```
DOCUMENTATION VERIFICATION

The B2 documentation pass flagged the following unverified items:
[PASTE B2 UNVERIFIED ITEMS HERE]

For each unverified item:
  1. Read the actual source file
  2. Patch the relevant CLAUDE.md or ARCHITECTURE.md with ground-truth information
  3. Only edit the specific sections that need updating

After completing all patches output:

GAP STATUS TABLE
| Gap | Files Read | Action | Docs Updated |

NEW DISCOVERIES
Anything found that contradicts existing documentation:
  * File where found
  * What docs say
  * What file actually shows
  * Which doc was updated

REMAINING UNKNOWNS
Files attempted but could not access, or patterns still unexplained.

If all gaps resolved output:
✅ BASELINE DOCUMENTATION COMPLETE

CONSTRAINTS
  * Do not modify any source code files
  * Only edit the specific sections called out above
  * If a file does not exist, say so and skip that gap
```

---

## B4 — Environment Bootstrap

### When to use
Run after B3. Gets the development
environment fully operational.

### The Prompt
```
ENVIRONMENT BOOTSTRAP

Read the following files before touching anything:
  CLAUDE.md
  AGENTS.md

CRITICAL — Package Managers
Read AGENTS.md for the exact package manager rules for this project.
Follow them exactly. Never mix package managers.

STEP 1 — Install dependencies
Install dependencies for each codebase using the correct package manager
per AGENTS.md.
Report: package count, any warnings.

STEP 2 — Environment file
Copy .env.example to .env if it exists.
Report which required variables have no default value and will need to
be filled in.

STEP 3 — Start infrastructure
Start any required infrastructure services (database, cache, etc.) using
Docker if a docker-compose.yml exists.
Wait for services to be healthy. Report status of each service.
If no Docker config exists, report what infrastructure needs to be running
and how to start it.

STEP 4 — Run migrations
If a migration system exists (Prisma, Flyway, Alembic, etc.):
  Run pending migrations.
  Report which migrations were applied.
If no migration system exists: Report and skip.

STEP 5 — Seed the database
If a seed script or seed endpoint exists:
  Run the seed.
  Report what was seeded.
If no seed exists: Report and skip.

STEP 6 — Start dev server
Start the development server(s). Report:
  * Port(s) running on
  * Any startup errors
  * URL to access the app/API

OUTPUT FORMAT
  ✅ STEP N — what succeeded
  ❌ STEP N — exact error, then STOP

Final line must be one of:
  ✅ ENVIRONMENT READY
  ❌ BLOCKED AT STEP N — awaiting instructions

CONSTRAINTS
  * Use correct package manager per AGENTS.md
  * If any step fails, report exact error and STOP — do not attempt fixes
    without reporting first
```

---
