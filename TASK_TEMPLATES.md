# Task Templates
Reusable prompt templates for common tasks.
Fill in the [BRACKETED] sections before
sending to Claude Code.

---

## TEMPLATE 1 — Feature Implementation

### When to use
Building a new feature that does not exist yet.

### Orchestrator generates this after approval:
```
Read the following files before touching anything:
  CLAUDE.md
  AGENTS.md
  [RELEVANT DIRECTORY CLAUDE.md FILES]

CONTEXT
[DESCRIBE THE FEATURE AND WHY IT IS NEEDED]

STEP 0 — Read reference implementations
Before writing any code read these existing files that use the same patterns:
  [LIST SIMILAR EXISTING FILES TO FOLLOW]

Understand:
  * The exact patterns used
  * Naming conventions
  * How similar features are structured
  * What to reuse vs create new

IMPLEMENTATION
[BREAK THE FEATURE INTO NUMBERED STEPS]
[EACH STEP TARGETS ONE FILE OR CONCERN]
[INCLUDE EXACT FIELD NAMES, TYPES, ROUTES]

ACCEPTANCE CRITERIA
[LIST EXACTLY WHAT MUST BE TRUE WHEN DONE]
[BE SPECIFIC — TESTABLE STATEMENTS ONLY]

VERIFICATION STEPS
After implementing, verify each acceptance
criterion with actual evidence:

For API/backend changes:
  Make a real request to the endpoint and
  confirm the response shape and values.
  [YOUR HTTP CLIENT COMMAND] [METHOD] \
    [BASE_URL]/[ENDPOINT] \
    [AUTH HEADER IF NEEDED]
  Expected: [DESCRIBE EXACT EXPECTED RESPONSE]

For UI/frontend/mobile changes:
  Add a temporary tagged log at the point
  of change, reproduce the scenario, and
  confirm the logged values are correct.
  [YOUR LOG CAPTURE COMMAND] | \
    [FILTER FOR YOUR TAG]
  Then remove the log.

For data store changes:
  Query the data store directly and confirm
  the records exist with the correct values.
  [YOUR DATA STORE QUERY COMMAND]
  Expected: [DESCRIBE EXPECTED RECORDS]

REPORT VERIFICATION RESULTS:
  For each acceptance criterion:
  ✅ VERIFIED — [how it was confirmed]
  ❌ FAILED   — [what was found instead]

CONSTRAINTS
  * Use [PACKAGE MANAGER] as package manager
  * Do not modify files outside scope above
  * Do not add new dependencies without noting
  * Follow all patterns in CLAUDE.md
  * Read reference files before writing
```

---

## TEMPLATE 2 — Bug Fix

### When to use
Something is broken and needs to be fixed.
Always diagnose before fixing.

### Step 1 — Orchestrator generates diagnosis:
```
Read the following files before touching anything:
  CLAUDE.md
  AGENTS.md
  [RELEVANT DIRECTORY CLAUDE.md FILES]

CONTEXT
[DESCRIBE THE BUG — EXACT SYMPTOMS]
[DESCRIBE THE EXACT USER FLOW THAT TRIGGERS IT]

TASK — DIAGNOSE ONLY, NO CODE CHANGES

Read every file involved in this flow:
  [LIST ALL RELEVANT FILES]

Trace the full data flow:
[DESCRIBE WHAT TO TRACE — e.g. "from the button press to the API call
to the response to the UI render"]

For each step report:
  1. What file and line handles this step
  2. What value/data is present
  3. Whether it matches what is expected

ROOT CAUSE: [one sentence — fill in after reading]
FILES INVOLVED: [list with line numbers]
FIX NEEDED: [one sentence per file]

Do NOT make any changes.
```

### Step 2 — After diagnosis confirmed,
### Orchestrator generates fix:
```
Read the following files before touching anything:
  CLAUDE.md
  [FILES IDENTIFIED IN DIAGNOSIS]

CONTEXT
[PASTE DIAGNOSIS ROOT CAUSE AND FIX NEEDED]

FIX
[TARGETED CHANGES ONLY — ONE STEP PER FILE]
[CITE EXACT LINE NUMBERS FROM DIAGNOSIS]

ACCEPTANCE CRITERIA
[EXACTLY WHAT MUST BE TRUE AFTER THE FIX]

VERIFICATION STEPS
After implementing, verify each acceptance
criterion with actual evidence:

For API/backend changes:
  Make a real request to the endpoint and
  confirm the response shape and values.
  [YOUR HTTP CLIENT COMMAND] [METHOD] \
    [BASE_URL]/[ENDPOINT] \
    [AUTH HEADER IF NEEDED]
  Expected: [DESCRIBE EXACT EXPECTED RESPONSE]

For UI/frontend/mobile changes:
  Add a temporary tagged log at the point
  of change, reproduce the scenario, and
  confirm the logged values are correct.
  [YOUR LOG CAPTURE COMMAND] | \
    [FILTER FOR YOUR TAG]
  Then remove the log.

For data store changes:
  Query the data store directly and confirm
  the records exist with the correct values.
  [YOUR DATA STORE QUERY COMMAND]
  Expected: [DESCRIBE EXPECTED RECORDS]

REPORT VERIFICATION RESULTS:
  For each acceptance criterion:
  ✅ VERIFIED — [how it was confirmed]
  ❌ FAILED   — [what was found instead]

CONSTRAINTS
  * Fix ONLY what the diagnosis identified
  * Do not modify any file outside scope
  * Do not refactor working code
  * Use [PACKAGE MANAGER] as package manager
```

---

## TEMPLATE 3 — Database Schema Change

### When to use
Adding or modifying database models,
fields, or relations.

### The Prompt:
```
Read the following files before touching anything:
  CLAUDE.md
  ARCHITECTURE.md
  [DATABASE SCHEMA FILE]

CONTEXT
[DESCRIBE WHAT NEEDS TO CHANGE IN THE SCHEMA AND WHY]

STEP 1 — Update the schema
File: [SCHEMA FILE PATH]

Add/modify: [EXACT MODEL/TABLE DEFINITION]

Rules:
  * Only ADD new models or fields
  * Never DROP or RENAME in this prompt
  * Add appropriate indexes for query patterns
  * Add reverse relations where needed

STEP 2 — Create and run migration
Run migration:
  [YOUR MIGRATION COMMAND] --name [NAME]

Verify migration file contains only safe
DDL (no DROP or RENAME statements).
Report the migration file contents.

STEP 3 — Update domain entity
File: [ENTITY FILE PATH]

Add new fields following the exact pattern of existing entities in this file.
No framework imports in entity files.

STEP 4 — Update repository port
File: [PORT INTERFACE FILE PATH]

Add any new repository methods needed for the new fields.

STEP 5 — Update repository adapter
File: [REPOSITORY IMPLEMENTATION FILE PATH]

Implement any new port methods. Map new DB fields to entity fields.

ACCEPTANCE CRITERIA
  * Migration file exists and contains only safe DDL (no drops)
  * Entity reflects new fields
  * Repository handles new fields
  * No existing tests broken

VERIFICATION STEPS
  Query data store to confirm schema:
    [YOUR SCHEMA INSPECTION COMMAND]

  Run existing tests:
    [YOUR TEST COMMAND]

CONSTRAINTS
  * Do not modify unrelated schema models
  * Do not create new framework modules yet
    (that comes in a separate prompt)
  * Use [PACKAGE MANAGER] as package manager
```

---

## TEMPLATE 4 — Code Inspection

### When to use
Before a release, after a major feature,
or when something feels wrong but you
cannot pinpoint it.

### The Prompt:
```
Read the following files before touching anything:
  CLAUDE.md
  ARCHITECTURE.md
  AGENTS.md

INSPECTION PHILOSOPHY
You are a senior engineer doing a pre-release code review. Inspect the
following feature(s) end-to-end as if you are a user going through the
app for the first time.

For every feature trace the FULL path:
[DESCRIBE THE FULL STACK PATH TO TRACE
  e.g. Controller → Service → Use Case → Repository → DB for backend]
[Screen → Hook → Service → API → Response → State → UI for mobile]

You are looking for:
  * URL/method mismatches
  * Request/response shape mismatches
  * Missing error handling
  * Missing loading states
  * Missing empty states
  * Wrong cache invalidation
  * TypeScript types that don't match reality
  * Navigation dead ends
  * Missing permission gates
  * Hardcoded mock data

Rate every issue:
  🔴 CRITICAL — will crash or silently fail
  🟡 IMPORTANT — user notices, can work around
  🟢 MINOR — polish issue

FEATURES TO INSPECT
[LIST EACH FEATURE WITH THE FILES TO READ]

REPORT FORMAT
For each feature:

ENDPOINT INVENTORY
| Endpoint | Mobile call | Match? | Issue |

TYPE INVENTORY
| Type | Backend shape | Mobile shape | Match? |

BUGS FOUND
  - Severity
  - Location (file + line)
  - Description
  - Impact
  - Fix (one sentence)

VERDICT
✅ CLEAN or ⚠️ BUGS FOUND [count]

FINAL SUMMARY
Total bugs: 🔴 [n] 🟡 [n] 🟢 [n]

READY FOR TESTING? ✅ READY or ❌ NOT READY

CONSTRAINTS
  * Read ALL files listed
  * Do not make any code changes
  * Cite file names and line numbers
  * Do not report non-scope items as bugs
```

---

## TEMPLATE 5 — Debug Toolkit

### When to use
Something is wrong at runtime and static
code analysis has not found the cause.
Use this before re-reading the codebase.
Always classify the symptom layer first.

### Step 1 — Classify the symptom

```
Which layer is wrong?

  NETWORK  → right data sent, wrong response
  STATE    → right response, wrong state update
  RENDER   → right state, wrong UI display
  ROUTING  → right UI, wrong navigation
  TIMING   → works sometimes, not always

Evidence for classification:
  NETWORK  → check Network tab / runtime logs
  STATE    → log store values at render time
  RENDER   → log props/data at component mount
  ROUTING  → log router params and navigation calls
  TIMING   → log timestamps of state changes
```

### Step 2 — Add targeted logs

```
Read the following files before touching anything:
  [FILES INVOLVED IN THE SUSPECTED LAYER]

Add TEMPORARY debug logs only. No logic changes.

LOG PLACEMENT RULES:
  NETWORK layer → log raw API response
                  immediately after fetch
  STATE layer   → log store values in
                  useEffect on mount
  RENDER layer  → log props/data at top
                  of component function
  ROUTING layer → log params on screen mount
  TIMING layer  → log with Date.now()
                  at each step

LOG FORMAT (use consistent prefixes):
  console.log('[COMPONENT_NAME] EVENT', {
    key: value,
    key2: value2,
  });

Mark every log with: // DEBUG — remove after diagnosis

Do NOT change any logic.
```

### Step 3 — Capture runtime output

Start your runtime environment with log
output visible. Use your stack's log
capture command (documented in AGENTS.md).

Filter output to show only your tagged
logs. On Unix systems use grep; on Windows
use findstr. Or pipe to a file and search
manually.

Reproduce the exact scenario that triggers
the bug while logs are running.

### Step 4 — Reproduce and capture

```
Perform the EXACT user flow that triggers
the bug while logs are running.
Capture the complete log output.
```

### Step 5 — Remove logs and return findings

```
After root cause is confirmed:
  1. Remove ALL debug logs
  2. Confirm removal
  3. Return to Orchestrator with findings

The Orchestrator will then generate a
targeted fix prompt.
```

### Quick Debug Commands Reference

Replace these with your stack's actual
commands. Add them to your project's
AGENTS.md for easy reference.

```
Start runtime with logging:
  [YOUR DEV SERVER COMMAND]

Capture log output:
  [YOUR LOG CAPTURE COMMAND]

Filter logs by tag:
  [YOUR LOG CAPTURE COMMAND] | \
    [FILTER COMMAND] "YOUR_TAG"
    # Unix:    grep "YOUR_TAG"
    # Windows: findstr "YOUR_TAG"

Save logs to file:
  [YOUR LOG CAPTURE COMMAND] > debug.log

Clear log buffer (if applicable):
  [YOUR LOG CLEAR COMMAND]

Query data store directly:
  [YOUR DATA STORE CLIENT COMMAND]

Run tests:
  [YOUR TEST COMMAND]

Check connected devices (mobile only):
  [YOUR DEVICE CHECK COMMAND]
```

NOTE: The specific commands for your
project (Android, iOS, web, backend,
database) live in your project's AGENTS.md
— not in this framework template.

---

## TEMPLATE 6 — Post-MVP Backlog Entry

### When to use
When deferring a feature or fix that is
out of current scope. Always record it
immediately so it is not forgotten.

### How to use
Add to PROJECT_STATUS.md under a
"## Post-MVP Backlog" section (create the
section if it does not exist yet):

```
## Post-MVP Backlog

| ID | Feature/Fix | Why Deferred | Dependencies | Effort | Priority |
|---|---|---|---|---|---|
| BL-001 | [name] | [reason] | [what must exist first] | [S/M/L/XL] | [H/M/L] |
```

Effort scale:
  S  = less than 1 day
  M  = 1-3 days
  L  = 3-7 days
  XL = more than a week

Priority scale:
  H = users will notice and complain
  M = users will notice, can work around
  L = polish, nice to have

### Prompt for Claude Code
```
Read PROJECT_STATUS.md.

Add the following entry to the
"Post-MVP Backlog" table (create the section
and table if it does not exist):

  ID:           BL-[NEXT NUMBER]
  Feature/Fix:  [NAME]
  Why Deferred: [REASON]
  Dependencies: [WHAT MUST EXIST FIRST]
  Effort:       [S/M/L/XL]
  Priority:     [H/M/L]

Do not modify any other section.
```

---
