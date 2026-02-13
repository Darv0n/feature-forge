---
description: Feature development with explicit state propagation between phases
argument-hint: Feature description
---

# Feature Forge

Systematic feature development where every phase produces a readable artifact and every agent receives the premises it needs.

## State Layer

All phase outputs are written to a `.forge/` directory in the project root. This is the explicit state — the hypokeimenon that persists across all subagent boundaries.

At the start, create the workspace:
```
.forge/
├── 01-discovery.md        # Phase 1 output
├── 02-exploration.md      # Phase 2 output (explorer findings)
├── 03-requirements.md     # Phase 3 output (user answers)
├── 04-architecture.md     # Phase 4 output (chosen approach)
├── 05-implementation.md   # Phase 5 output (change log)
└── 06-review.md           # Phase 6 output (review findings)
```

**Rule: Every subagent spawn prompt MUST reference the artifact files it needs. Never rely on conversation context crossing the boundary.**

---

## Phase 1: Discovery

**Goal**: Understand what needs to be built

Input: $ARGUMENTS

**If $ARGUMENTS is empty:**
Ask the user:
1. What problem are they solving?
2. What should the feature do?
3. Any constraints or requirements?

**Actions:**
1. Create `.forge/` directory in project root
2. Summarize the feature request and confirm with user
3. Write `.forge/01-discovery.md` containing:
   - Feature description
   - User's stated goals
   - Known constraints
   - Open questions

---

## Phase 2: Codebase Exploration

**Goal**: Understand relevant existing code and patterns

**Actions:**
1. Launch 2-3 code-explorer agents **in parallel**. Each spawn prompt MUST include:
   - The feature description from `.forge/01-discovery.md` (paste the content, don't reference the file — agents can't read paths you haven't told them about)
   - A specific exploration focus:
     - Agent A: "Find features SIMILAR to [feature] and trace their implementation"
     - Agent B: "Map the architecture, abstractions, and conventions in [relevant area]"
     - Agent C: "Identify integration points, testing patterns, and extension mechanisms for [area]"
   - Instruction: "Return a list of 5-10 essential files with file:line references"

2. When agents return, **read all files they identified**
3. If explorers found unfamiliar libraries, frameworks, or external APIs, launch a **code-researcher** agent for each:
   - "What is [library]? How does its [specific API] work? We're building [feature] and the codebase uses it for [what explorer found]."
   - Researcher returns: key facts, API patterns, best practices
4. Consolidate ALL findings into `.forge/02-exploration.md`:
   - Key patterns and conventions found
   - Architecture layers identified
   - Similar features and how they're implemented
   - Essential files list (union of all agents' lists)
   - Technology stack and framework details
   - External library/API notes (from researcher, if used)

---

## Phase 3: Clarifying Questions

**Goal**: Resolve all ambiguities before designing

**CRITICAL: DO NOT SKIP THIS PHASE.**

**Actions:**
1. Review `.forge/01-discovery.md` and `.forge/02-exploration.md`
2. Identify underspecified aspects:
   - Edge cases and error handling
   - Integration points and boundaries
   - Design preferences and trade-offs
   - Backward compatibility needs
   - Performance requirements
   - Scope boundaries (what's in vs. out)
3. Present all questions to the user in a clear, organized list
4. **Wait for answers**
5. Write `.forge/03-requirements.md`:
   - Every question asked and the user's answer
   - Resolved decisions
   - Constraints confirmed
   - Out-of-scope items explicitly noted

---

## Phase 4: Architecture Design

**Goal**: Design approaches and let user choose

**Actions:**
1. Launch 2-3 code-architect agents **in parallel**. Each spawn prompt MUST include:
   - The full content of `.forge/01-discovery.md` (feature goals)
   - The full content of `.forge/02-exploration.md` (codebase patterns)
   - The full content of `.forge/03-requirements.md` (user decisions)
   - The agent's specific focus:
     - Agent A: "Design the MINIMAL approach — smallest change, maximum reuse of existing patterns found in the exploration"
     - Agent B: "Design the CLEAN ARCHITECTURE approach — best abstractions, maintainability, elegant design"
     - Agent C: "Design the PRAGMATIC approach — balance of speed and quality, practical trade-offs"
   - Instruction: "You are designing ONE of THREE approaches being explored in parallel. Commit to your approach. Explain its trade-offs honestly, including where it's weaker than alternatives."

2. Review all returned approaches
3. If any approach references a library, API, or pattern not covered in `.forge/02-exploration.md`, launch a **code-researcher** to fill the gap before recommending
4. Form your recommendation with reasoning
4. Present to user:
   - Brief summary of each approach with trade-offs
   - Your recommendation and why
   - Concrete differences (what files change, how components are structured)
5. **Ask user which approach they prefer**
6. Write `.forge/04-architecture.md`:
   - Chosen approach (full blueprint)
   - Rationale for choice
   - Files to create/modify
   - Component responsibilities
   - Data flow
   - Build sequence as checklist

---

## Phase 5: Implementation

**Goal**: Build the feature

**DO NOT START WITHOUT USER APPROVAL**

**Actions:**
1. Wait for explicit user approval
2. Read all essential files identified in `.forge/02-exploration.md`
3. Follow the blueprint in `.forge/04-architecture.md` exactly
4. Follow codebase conventions found during exploration
5. Track progress — update `.forge/05-implementation.md` as you go:
   - Files created/modified (with brief description of changes)
   - Deviations from blueprint (with reasoning)
   - Any new concerns discovered during implementation

---

## Phase 6: Quality Review

**Goal**: Verify code quality, correctness, and convention adherence

**Actions:**
1. Launch 3 code-reviewer agents **in parallel**. Each spawn prompt MUST include:
   - The content of `.forge/04-architecture.md` (so reviewer knows what was INTENDED)
   - The content of `.forge/03-requirements.md` (so reviewer knows user's REQUIREMENTS)
   - The content of `.forge/05-implementation.md` (so reviewer knows what FILES CHANGED)
   - The agent's specific focus:
     - Agent A: "Review for SIMPLICITY, DRY, and elegance. Flag unnecessary complexity."
     - Agent B: "Review for BUGS, logic errors, and security. Check edge cases from requirements."
     - Agent C: "Review for PROJECT CONVENTIONS and adherence to the chosen architecture."
   - Instruction: "You have the architecture blueprint and requirements. Only flag issues that CONTRADICT these documents or that represent genuine bugs. Do NOT flag intentional design decisions as issues."

2. Consolidate findings
3. Present findings to user with severity ratings
4. **Ask user what to fix** (fix now / fix later / proceed as-is)
5. Write `.forge/06-review.md`:
   - Issues found with severity
   - Issues fixed
   - Issues deferred
   - Final status

---

## Phase 7: Summary

**Goal**: Document what was accomplished

**Actions:**
1. Read all `.forge/` artifacts
2. Summarize:
   - What was built
   - Key decisions made and why
   - Files modified
   - Issues found and resolved
   - Suggested next steps
3. Ask user if they want to keep `.forge/` for reference or clean it up
