---
name: spckit2jirafmt-imptak-skill
description: >
  Reads spec-kit generated Markdown files (spec.md, plan.md, research.md, data-model.md, tasks.md, quickstart.md) from a completed spec-kit implementation cycle, classifies the spec as either a BUG/problem fix or a feature requirement, and formats the content into a structured Jira-ready document using the appropriate template. Automatically calls md2jira-html-skill to convert the result into Jira HTML source code for direct pasting.

  Use this skill whenever the user mentions uploading, updating, or syncing a task to Jira, posting spec-kit output to Jira, creating a Jira ticket from a spec, or any wording like "update jira", "upload to jira", "create jira task", "jira ticket from spec", "sync spec to jira", "post to jira", or "task jira". Trigger even if the user only says something like "prepare jira content" or "format for jira" in the context of a completed spec-kit implementation.
---

# Spec-Kit to Jira Formatter

This skill reads the output files from a completed spec-kit implementation cycle and produces a structured, Jira-ready document in the correct template format. It then calls `md2jira-html-skill` to convert the Markdown to Jira-compatible HTML.

## Workflow Overview

1. **Locate spec-kit files** for the relevant spec branch
2. **Read and analyze** the key generated files
3. **Classify** the spec as BUG or Requirement
4. **Fill in the appropriate template**, keeping content concise and structured
5. **Call md2jira-html-skill** to convert the result to Jira HTML

---

## Step 1: Locate the Spec-Kit Files

Spec-kit projects store artifacts under:

```
specs/<###-feature-name>/
├── spec.md           ← primary spec (from /speckit.specify)
├── plan.md           ← implementation plan (from /speckit.plan)
├── research.md       ← technology decisions (from /speckit.plan)
├── data-model.md     ← entity/data design (from /speckit.plan)
├── contracts/        ← interface contracts (from /speckit.plan)
├── quickstart.md     ← validation guide (from /speckit.plan)
└── tasks.md          ← implementation tasks (from /speckit.tasks)
```

If the user doesn't specify the branch directory, look for:
- A `specs/` directory in the current working directory or parent directories
- The most recently modified branch directory (highest `###` number or newest mtime)
- Ask the user to confirm if multiple branches exist

---

## Step 2: Read the Key Files

Read these files in priority order. Not all files need to be fully reproduced in the Jira doc — summarize large content and reference the file path.

| File | Purpose | What to extract |
|------|---------|-----------------|
| `spec.md` | Source of truth | Feature name, user stories, requirements, success criteria |
| `tasks.md` | Implementation steps | Completed task list, phases, what was done |
| `plan.md` | Technical decisions | Tech stack, architecture choices, constraints |
| `research.md` | Research decisions | Key decisions and rationale |
| `data-model.md` | Data design | Entities, relationships (reference path if large) |
| `quickstart.md` | Verification guide | Test/verification steps |
| `contracts/` | API/interface specs | Key interface contracts (reference path if large) |

---

## Step 3: Classify the Spec as BUG or Requirement

Read `spec.md` carefully. Look for these signals:

**Classify as BUG/Problem** if:
- Title or description mentions: "bug", "issue", "error", "fix", "crash", "failure", "broken", "incorrect", "unexpected", "regression", "defect", "wrong behavior", "not working"
- User stories describe restoring expected behavior rather than adding new capability
- Requirements focus on correcting existing behavior (`MUST NOT`, `MUST correctly`, etc.)
- The spec was created to address a reported problem

**Classify as Requirement** if:
- Title or description mentions: "feature", "add", "new", "implement", "support", "enhance", "improve", "optimize", "refactor", "change spec", "update behavior"
- User stories describe new capabilities or improved workflows
- Requirements introduce new functional behaviors

If ambiguous, lean toward BUG if there is any problem/failure language; lean toward Requirement if it is primarily additive work.

---

## Step 4: Fill in the Template

### Content Principles

- Keep everything **concise and scannable** — use bullet points or tables instead of prose wherever possible
- For **large files** (data-model.md, contracts/, research.md): summarize the key points and add a reference like `→ see: specs/001-feature-name/data-model.md`
- **Do not repeat** information across sections; cross-reference instead
- Use **code blocks** for commands, file paths, error messages, and code snippets
- If a section has no relevant content from the spec-kit files, mark it as `N/A` or omit it with a note

---

### Template A: BUG / Problem Fix

Use this template when the spec is classified as a bug or problem fix.

```markdown
## 1. Background

> Context: what triggered this bug report, when/where it occurs, who is affected.

- **Reported by**: [user/team from spec context]
- **Environment**: [platform, version, conditions]
- **Scenario**: [brief description from spec.md user stories]

## 2. Problem Analysis

> Observations, logs, root cause. Reference file paths for large log data.

- **Symptoms**: [what was observed — from spec.md user stories / FR items]
- **Root Cause**: [if identified in spec.md or plan.md]
- **Relevant logs/artifacts**: [file path if applicable]

## 3. Solution

> Options considered and final chosen approach with rationale.

| Option | Description | Chosen? |
|--------|-------------|---------|
| Option A | ... | ✓ |
| Option B | ... | |

**Selected approach**: [summary from plan.md]
**Rationale**: [from research.md or plan.md]

→ Detailed plan: `specs/<branch>/plan.md`

## 4. Implementation

> What was built/changed.

- **Tech stack**: [from plan.md Technical Context]
- **Key changes**:
  - [T-NNN] [task description from tasks.md — completed items only]
  - [T-NNN] ...
- **Data model changes**: [if any — from data-model.md]
  → Full model: `specs/<branch>/data-model.md`

## 5. Verification

> Tests run and results.

- **Unit tests**: [from tasks.md test tasks or quickstart.md]
- **Integration tests**: [from tasks.md or quickstart.md]
- **Manual validation**: [from quickstart.md]
  → Validation guide: `specs/<branch>/quickstart.md`
- **Success criteria met**:
  - [SC-001]: ✓/✗
  - [SC-002]: ✓/✗
```

---

### Template B: Requirement (New Feature / Enhancement / Spec Change)

Use this template when the spec is classified as a new feature, enhancement, or specification change.

```markdown
## 1. Requirements

> Why this was needed and who requested it.

- **Requested by**: [user/team from spec context]
- **Business reason**: [from spec.md background / user stories context]
- **Priority user stories**:
  - P1: [User Story 1 title]
  - P2: [User Story 2 title]
  - P3: [User Story 3 title if applicable]

## 2. Specification / Description

> Direction taken to satisfy the requirement. Summarize spec.md key points.

- **Approach**: [from plan.md Summary]
- **Key functional requirements**:
  - FR-001: [requirement text]
  - FR-002: [requirement text]
- **Success criteria**:
  - SC-001: [metric]
  - SC-002: [metric]

→ Full spec: `specs/<branch>/spec.md`

## 3. Features / Optimization

> What was designed and how.

- **Architecture**: [from plan.md Technical Context]
- **Key design decisions**: [from research.md — summarize, reference file for details]
  → Research details: `specs/<branch>/research.md`
- **Data model**: [key entities and relationships — summarize]
  → Full model: `specs/<branch>/data-model.md`
- **Interface contracts**: [API endpoints, CLI commands, etc. — summarize]
  → Contracts: `specs/<branch>/contracts/`

## 4. Implementation

> What was built.

- **Tech stack**: [from plan.md]
- **Project structure**: [from plan.md Project Structure section]
- **Completed tasks** (key items from tasks.md):
  - [T-NNN] [Phase]: [description]
  - [T-NNN] [Phase]: [description]

→ Full task list: `specs/<branch>/tasks.md`

## 5. Verification

> Tests and validation.

- **Unit tests**: [from tasks.md test phases]
- **Integration tests**: [from tasks.md or quickstart.md]
- **Contract tests**: [from tasks.md if present]
- **Manual validation steps**: [from quickstart.md]
  → Validation guide: `specs/<branch>/quickstart.md`
- **Success criteria met**:
  - [SC-001]: ✓/✗
  - [SC-002]: ✓/✗
```

---

## Step 5: Expand Beyond the Template If Needed

If the spec-kit files contain important information that does not fit neatly into any template section, add it as an additional numbered section. For example:
- **6. Migration / Rollout Plan** — if plan.md describes a phased rollout
- **6. Known Limitations** — if spec.md lists edge cases that were deferred
- **6. Dependencies / Blockers** — if tasks.md lists external dependencies

Keep the same style: concise, bullet points, table or list format.

---

## Step 6: Call md2jira-html-skill

After assembling the complete Markdown document, invoke the `md2jira-html-skill` to convert it to Jira-compatible HTML source code. Pass the entire assembled Markdown content to it.

The output HTML can be pasted directly into the Jira ticket's "Source" editor (HTML mode).

---

## Reference

For spec-kit file formats and section details, see: `references/speckit-files.md`
