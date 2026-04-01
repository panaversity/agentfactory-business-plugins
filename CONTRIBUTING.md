# Contributing to AgentFactory Business Plugins

Thank you for your interest in contributing! This guide will help you get started.

## How to Contribute

1. **Fork** the repository
2. **Clone** your fork locally
3. **Create a branch** for your changes (`git checkout -b feature/your-feature`)
4. **Make your changes** following the conventions below
5. **Test** your changes using the eval framework
6. **Commit** with a clear message
7. **Push** and open a Pull Request

## Types of Contributions

### Bug Fixes
- Version mismatches, typos, broken links
- Incorrect routing or jurisdiction mappings

### New Jurisdiction Overlays
- Add jurisdiction-specific reference files under `skills/<skill-name>/references/`
- Follow the naming pattern: `jurisdiction-<CODE>.md` (e.g., `jurisdiction-IN.md`)
- Include relevant regulatory body, standards, and local requirements

### New Skills for Existing Plugins
- Each skill lives in its own directory under `skills/`
- Must include a `SKILL.md` with proper frontmatter
- Must include `evals/evals.json` for evaluation

### New Plugins
- Follow the standard plugin directory structure (see below)
- Must include `.claude-plugin/plugin.json`, `CLAUDE.md`, `README.md`
- Must include at least one skill with evaluations

### Documentation Improvements
- README updates, better examples, clearer instructions

## Plugin Directory Structure

Every plugin must follow this layout:

```
plugin-name/
  .claude-plugin/plugin.json    # Plugin manifest
  CLAUDE.md                     # Plugin-level instructions
  README.md                     # Documentation
  skills/                       # Skill definitions
    skill-name/
      SKILL.md                  # Skill frontmatter + instructions
      references/               # Reference docs, jurisdiction overlays
      evals/evals.json          # Per-skill evaluations
  agents/                       # Subagent definitions (*.md)
  commands/                     # Slash command definitions (*.md)
  hooks/hooks.json              # Session-start and post-tool-use hooks
  scripts/                      # Validation scripts
  evals/                        # Plugin-level eval harness
    cases.yaml                  # Test scenarios
    run.py                      # Eval runner
```

## SKILL.md Frontmatter Rules

Only these fields are allowed in SKILL.md frontmatter:

- `name` (required) — lowercase-hyphenated, must match directory name
- `description` (required) — one-line description

**Forbidden fields:** `version`, `author`, `standard`, `background`, `memory`, `tools`

## Naming Conventions

- Plugin and skill names: **lowercase-hyphenated** (e.g., `islamic-finance`, `lead-scoring`)
- Directory names must match the `name` field exactly
- Jurisdiction overlay files: `jurisdiction-<CODE>.md` (e.g., `jurisdiction-UK.md`)

## Output Header Convention

Every skill response must include these headers:

```
GOVERNING STANDARD: <applicable standard>
DOMAIN: <business domain>
JURISDICTION: <applicable jurisdiction>
```

## Running Evaluations

```bash
# Run plugin-level evals
cd plugin-name/evals
python run.py

# Or use Claude CLI
claude eval plugin-name
```

## Pull Request Guidelines

- Keep PRs focused — one feature or fix per PR
- Include a clear description of what changed and why
- Update the plugin version in `.claude-plugin/plugin.json` if adding new skills
- Ensure all existing evals still pass
- Reference the relevant chapter from *The AI Agent Factory* if applicable

## Code of Conduct

Be respectful, constructive, and collaborative. We are building tools for the community.

## Questions?

Open an issue or reach out to [Panaversity](https://github.com/panaversity).
