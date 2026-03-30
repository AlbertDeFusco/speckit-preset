# Pragmatic Python — Spec Kit Preset

An opinionated preset for Python projects that enforces:

- **Dependency-first development** — prefer libraries over custom code
- **Minimal mocking** — mock external boundaries only, never your own code
- **YAGNI** — no speculative abstractions, no premature generalization
- **Explicit, linear code** — functions read top-to-bottom, guard clauses over nesting
- **Developer escalation** — the agent asks before making non-obvious decisions

## Installation

### During project init

```bash
specify init my-project --ai opencode --preset pragmatic-python
```

### After init (from local directory)

```bash
specify preset add --dev /path/to/speckit-preset-pragmatic-python
```

### From a tagged release

```bash
specify preset add --from https://github.com/<you>/speckit-preset-pragmatic-python/archive/refs/tags/v1.0.0.zip
```

## What it overrides

| Artifact | Purpose |
|---|---|
| `constitution-template.md` | Replaces the default constitution template with hardcoded principle sections and minimal placeholders |
| `constitution` command | Instructs the LLM to fill placeholders only and preserve principle sections verbatim |

## Usage

After installation, run `/speckit.constitution` as usual. The agent will:

1. Fill project-specific placeholders (`[PROJECT_NAME]`, dates, version)
2. Optionally add project-specific conventions based on your input
3. **Leave all principle sections untouched**

You can still make project-local overrides by editing `.specify/memory/constitution.md` directly after generation.

## Customization

To adjust the principles for a specific project without modifying the preset:

1. Run `/speckit.constitution` to generate the initial file
2. Edit `.specify/memory/constitution.md` directly
3. The local file takes precedence over the preset template on subsequent runs

To permanently change a principle, edit `templates/constitution-template.md` in this preset and bump the version in `preset.yml`.
