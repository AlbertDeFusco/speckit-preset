# Pragmatic Python — Spec Kit Preset

An opinionated constitution and command overrides for Python projects that enforce:

- **Dependency-first development** — prefer libraries over custom code
- **Minimal mocking** — mock external boundaries only, never your own code
- **YAGNI** — no speculative abstractions, no premature generalization
- **Explicit, linear code** — functions read top-to-bottom, guard clauses over nesting
- **Developer escalation** — the agent asks before making non-obvious decisions

## Templates Included

| Template | Type | Description |
|----------|------|-------------|
| `constitution-template` | template | Pragmatic Python constitution with escalation checkpoints |
| `constitution` | command | Constitution command that preserves hardcoded principle sections |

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
specify preset add --from https://github.com/<you>/speckit-preset-pragmatic-python/archive/refs/tags/v2026.3.0.zip
```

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

## Development

1. Edit `preset.yml` — set your preset's ID, name, description, and templates
2. Add or modify templates in `templates/`
3. Test locally: `specify preset add --dev ./`
4. Verify resolution: `specify preset resolve constitution-template`
5. Remove when done testing: `specify preset remove pragmatic-python`

## Manifest Reference (`preset.yml`)

Required fields:

- `schema_version` — always `"1.0"`
- `preset.id` — lowercase alphanumeric with hyphens
- `preset.name` — human-readable name
- `preset.version` — calendar version (e.g. `2026.3.0`)
- `preset.description` — brief description
- `requires.speckit_version` — version constraint (e.g. `>=0.3.0`)
- `provides.templates` — list of templates with `type`, `name`, and `file`

## Template Types

- **template** — Document scaffolds (spec-template.md, plan-template.md, constitution-template.md, etc.)
- **command** — AI agent workflow prompts (e.g. speckit.specify, speckit.constitution)
- **script** — Custom scripts (reserved for future use)

## License

MIT
