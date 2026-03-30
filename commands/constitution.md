---
description: >
  Create or update the project constitution. This preset provides hardcoded
  principle sections — only fill project-specific placeholders.
handoffs:
  - label: Build Specification
    agent: speckit.specify
    prompt: Implement the feature specification based on the updated constitution. I want to build...
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

You are updating the project constitution at `.specify/memory/constitution.md`.

This file was initialized from a **preset template** that contains two kinds of content:

1. **Placeholder tokens** in square brackets (e.g., `[PROJECT_NAME]`, `[CONSTITUTION_VERSION]`, `[PROJECT_CONVENTIONS_ADDITIONAL]`) — these must be filled with project-specific values.
2. **Hardcoded principle sections** (Decision Escalation, Dependency & Reuse Policy, Testing Philosophy, Simplicity & YAGNI, Code Style & Readability) — these are **pre-written and must not be reworded, reorganized, removed, or diluted.**

## Instructions

### Step 1 — Load the existing constitution

Read `.specify/memory/constitution.md`. If it does not exist, copy from `.specify/templates/constitution-template.md` first (which this preset provides).

### Step 2 — Collect project-specific values

From user input or by inferring from the repo (README, pyproject.toml, existing code):

- `[PROJECT_NAME]` — name of the project
- `[CONSTITUTION_VERSION]` — use `1.0.0` for new constitutions; increment per semver for updates (MAJOR: principle removed/redefined, MINOR: section added/expanded, PATCH: clarification/typo)
- `[RATIFICATION_DATE]` — today's date for new constitutions, or preserve existing
- `[LAST_AMENDED_DATE]` — today's date if changes are made
- `[PROJECT_CONVENTIONS_ADDITIONAL]` — any project-specific conventions beyond what's already in the Project Conventions section. If the user provides tech stack details, frameworks, or project-specific patterns, add them here. If none, remove this placeholder and the surrounding whitespace.

### Step 3 — Fill placeholders only

Replace each placeholder token with its concrete value. **Do not modify any other text.** The principle sections are intentionally written by the developer and are not templates to be interpreted.

### Step 4 — Validate

- No bracketed placeholder tokens remain (except if explicitly justified)
- All hardcoded principle sections are intact and unmodified
- The file is valid Markdown

### Step 5 — Report

Summarize:
- Values filled
- Constitution version (and bump rationale if updating)
- Any `[PROJECT_CONVENTIONS_ADDITIONAL]` content added
- Suggested commit message (e.g., `docs: initialize constitution v1.0.0`)
