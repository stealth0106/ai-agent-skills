# ai-agent-skills

Reusable AI agent skills for developer workflows. Works with Claude Code, Cursor, and other AI coding agents.

## Skills

| Skill | Description |
|-------|-------------|
| **commit** | Smart commit and push — reviews changes, generates commit messages, enforces safety rules |
| **pull** | Smart git pull — fetches, shows incoming changes with context, explains what changed |
| **design-eval** | Scaffolds an LLM evaluation system — orchestrates error analysis, judge creation, validation, and prompt versioning |

## Installation

### Using the Skills CLI

```bash
# Install all skills
npx skills add https://github.com/stealth0106/ai-agent-skills

# Install a single skill
npx skills add https://github.com/stealth0106/ai-agent-skills --skill commit
```

### Manual Installation

Copy the `SKILL.md` file from any `skills/<skill-name>/` directory into your project's `.claude/commands/` (for Claude Code) or equivalent agent commands directory.

## Usage

After installation, invoke skills by name:

```
/commit          # Commit and push with smart message
/pull            # Pull with change context
/design-eval     # Design an eval system for an AI feature
```

## Dependencies

- **design-eval** works best with [Hamel Husain's evals-skills](https://github.com/hamelsmu/evals-skills) installed for the underlying methodology (error-analysis, write-judge-prompt, validate-evaluator, etc.)

## License

MIT
