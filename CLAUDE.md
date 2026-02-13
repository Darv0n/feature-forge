# Feature Forge -- Project Conventions

This document covers the rules and conventions for developing on Feature Forge. Read it before modifying any agent or command file.

## The .forge/ State Layer

Feature Forge uses a `.forge/` directory in the user's project root as an explicit state layer across subagent boundaries.

**Why it exists:** Claude Code subagents do not inherit the parent conversation's context. Any information not explicitly included in a spawn prompt is lost. The `.forge/` directory solves this by giving every phase a durable, readable artifact that subsequent phases can reference by content, not by memory.

**Convention:** Every phase writes a numbered Markdown file to `.forge/`. The numbering is sequential and fixed:

```
.forge/01-discovery.md
.forge/02-exploration.md
.forge/03-requirements.md
.forge/04-architecture.md
.forge/05-implementation.md
.forge/06-review.md
```

**Rule:** When a phase depends on a prior phase's output, the orchestrator must read the artifact file and paste its content into the subagent's spawn prompt. Referencing the file path alone is not sufficient -- the subagent may not have the tools or context to locate it.

## Agent Manifest Rules

Every agent definition lives in `agents/` as a Markdown file with YAML frontmatter.

**Tool lists are load-bearing.** Every tool in an agent's `tools:` field must serve a specific purpose for that agent's role. Do not add tools speculatively. The reasoning:

- **code-explorer** has `LS` because it needs directory orientation before deep-diving, and `NotebookRead` because notebooks are code artifacts in many projects.
- **code-researcher** has `WebSearch` and `WebFetch` but no codebase tools (`Glob`, `Grep`) because its job is external research, not codebase analysis. Giving it codebase tools would blur the boundary with the explorer.
- **code-architect** has `Glob`, `Grep`, `Read` -- read-only tools only. It must not have `Edit`, `Write`, or `Bash`. Architects design; they do not implement.
- **code-reviewer** has `Bash` specifically for `git diff`. It does not have `Edit` or `Write` because reviewers report findings; they do not fix them.

**If you add a new agent or modify a tool list, document the reason for every tool in the agent's constraints section.**

## Spawn Prompt Rules

When the orchestrator (the `feature-forge.md` command) launches a subagent, the spawn prompt must follow these rules:

1. **Include full artifact content.** Do not write "see `.forge/02-exploration.md`" in a spawn prompt. Paste the content. The subagent cannot reliably access files it was not explicitly told about with tools it has available.

2. **State the agent's specific focus.** Every parallel agent group (explorers, architects, reviewers) has agents with different focuses. The focus must be explicit in the prompt, not implied.

3. **Declare the premises.** The spawn prompt should tell the agent what information it is receiving and what that information represents. For example: "Below is the architecture blueprint (what was INTENDED) and the requirements (what was DECIDED)."

4. **Never rely on conversation context.** The subagent does not see the parent conversation. If a fact matters, it must be in the spawn prompt.

## The Elenchus Protocol

The code-reviewer agent uses the Elenchus Protocol -- a structured verification process before flagging any issue. It is defined in `agents/code-reviewer.md` under the "Elenchus Protocol" section.

**Why it matters:** Without this protocol, reviewers produce false positives by flagging intentional design decisions as problems. This happens because the reviewer lacks the context of why a decision was made. The Elenchus Protocol solves this by requiring the reviewer to check each potential issue against the architecture blueprint and user requirements before reporting it.

The four-step check:

1. Does this contradict the architecture blueprint or requirements? If yes, flag it.
2. Is this a genuine bug (logic error, null handling, security)? If yes, flag it.
3. Is this an intentional design decision documented in the blueprint? If yes, do NOT flag it.
4. Is this a style preference not mentioned in project conventions? If yes, do NOT flag it.

**Do not weaken or remove the Elenchus Protocol.** It is the mechanism that keeps review signal-to-noise ratio high. If you find it filtering out legitimate issues, the fix is to refine the four steps, not to remove the gate.

## Testing Changes

To test modifications to Feature Forge:

1. Load the plugin with `--plugin-dir`:
   ```
   claude --plugin-dir /path/to/feature-forge
   ```

2. Navigate to a test project (any codebase will do).

3. Run `/feature-forge` with a test feature description.

4. Verify each phase:
   - Phase 1: Does `.forge/01-discovery.md` get created with the correct content?
   - Phase 2: Are explorer agents launched in parallel? Do they return file:line references? Is `.forge/02-exploration.md` a meaningful consolidation?
   - Phase 3: Are clarifying questions asked and recorded?
   - Phase 4: Are architect agents given the full content of phases 1-3? Do they produce distinct approaches?
   - Phase 5: Does implementation follow the chosen blueprint?
   - Phase 6: Do reviewers receive the blueprint and requirements? Does the Elenchus Protocol filter noise?
   - Phase 7: Is the summary accurate and complete?

5. Check spawn prompts by reviewing agent output for evidence that they received their premises. If an architect references patterns from exploration, the spawn prompt worked. If it re-derives them from scratch, the prompt is missing content.

## File Structure

```
feature-forge/
├── agents/
│   ├── code-architect.md    # Read-only architect, designs implementation approaches
│   ├── code-explorer.md     # Read-only codebase analyst, maps patterns and files
│   ├── code-researcher.md   # Web researcher for external libraries and APIs
│   └── code-reviewer.md     # Reviewer with Elenchus Protocol
├── commands/
│   └── feature-forge.md     # Orchestrator command defining all 7 phases
├── CLAUDE.md                # This file
├── LICENSE                  # MIT
└── README.md                # Project documentation
```
