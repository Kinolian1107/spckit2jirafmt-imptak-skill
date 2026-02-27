# Spec-Kit Generated File Reference

> Source: https://github.com/github/spec-kit
> Last reviewed: 2026-02

## Overview

Spec-kit (Specify CLI) is a Spec-Driven Development (SDD) toolkit. It generates structured Markdown artifacts via slash commands in AI coding agents (Claude Code, Copilot, Cursor, etc.).

## Directory Structure

```
<project-root>/
├── .specify/memory/constitution.md     # Project architectural law
└── specs/
    └── <###-feature-name>/             # One directory per feature/branch
        ├── spec.md                     # /speckit.specify output
        ├── checklists/
        │   └── requirements.md         # /speckit.specify output
        ├── plan.md                     # /speckit.plan output
        ├── research.md                 # /speckit.plan Phase 0 output
        ├── data-model.md               # /speckit.plan Phase 1 output
        ├── contracts/                  # /speckit.plan Phase 1 output
        │   └── [contract files]
        ├── quickstart.md               # /speckit.plan Phase 1 output
        └── tasks.md                    # /speckit.tasks output
```

Branch directories are auto-numbered: `001-feature-name`, `002-next-feature`, etc.

## File Details

### spec.md (from `/speckit.specify`)

Primary specification. Key sections:
- **Header**: Feature name, branch, date, status, input description
- **User Scenarios & Testing**: P1/P2/P3 user stories with Given/When/Then acceptance scenarios
- **Edge Cases**: Boundary conditions and error scenarios
- **Requirements**: FR-NNN functional requirements (with optional `[NEEDS CLARIFICATION]` markers)
- **Key Entities**: Domain objects and relationships (if data is involved)
- **Success Criteria**: SC-NNN measurable outcomes

BUG vs Feature signals are most visible in the header description and user story language.

### plan.md (from `/speckit.plan`)

Technical implementation plan. Key sections:
- **Summary**: One-paragraph technical approach
- **Technical Context**: Language, framework, storage, testing, platform, project type, performance goals, constraints, scale
- **Constitution Check**: Architectural gate review
- **Project Structure**: Directory tree for docs and source code
- **Complexity Tracking**: Table of necessary complexity violations

### research.md (from `/speckit.plan` Phase 0)

Resolves `NEEDS CLARIFICATION` items. Each entry has:
- Decision chosen
- Rationale
- Alternatives considered

### data-model.md (from `/speckit.plan` Phase 1)

Extracted from spec.md entities. Contains:
- Entity definitions with fields
- Relationships between entities
- Validation rules
- State transitions (if applicable)

### contracts/ (from `/speckit.plan` Phase 1)

Interface contract files. Format varies by project type:
- **Web services**: REST API endpoint schemas
- **Libraries**: Public API contracts
- **CLI tools**: Command schemas
- **Applications**: UI contracts or event schemas

### quickstart.md (from `/speckit.plan` Phase 1)

Developer validation guide:
- How to run the implemented feature
- Validation steps to confirm correct behavior
- Expected outputs for each user story

### tasks.md (from `/speckit.tasks`)

Ordered implementation checklist. Key sections:
- **Phase 1**: Setup (shared infrastructure)
- **Phase 2**: Foundational (blocking prerequisites)
- **Phase 3+**: One phase per user story (P1, P2, P3...)
- **Phase N**: Polish & cross-cutting concerns
- **Dependencies & Execution Order**: Phase dependency table
- **Implementation Strategy**: MVP-first, incremental delivery, parallel team

Task format: `[T-NNN] [P] [USN] Description`
- `[P]` = parallelizable
- `[USN]` = user story reference (US1, US2, US3)
- `[X]` = completed, `[ ]` = pending

## Workflow Commands

| Command | Generates |
|---------|-----------|
| `/speckit.specify <description>` | spec.md, checklists/requirements.md |
| `/speckit.clarify` | Refines spec.md |
| `/speckit.plan <tech details>` | plan.md, research.md, data-model.md, contracts/, quickstart.md |
| `/speckit.tasks` | tasks.md |
| `/speckit.implement` | Executes tasks; marks `[X]` in tasks.md |
| `/speckit.analyze` | Consistency report (no file changes) |
