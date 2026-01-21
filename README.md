# Portable Claude Plugin

Portable's engineering best practices and workflows for Claude Code.

## What's Included

This plugin provides foundational skills for the Portable team:

### Skills

1. **writing-skills** - Guide for creating and testing new Claude skills using TDD methodology
2. **coaching-software-developers** - Coaching methodology for helping developers learn while solving problems

## Installation

### Option 1: Local Testing (Development)

Test the plugin locally during development:

```bash
claude --plugin-dir /path/to/portable-plugin
```

### Option 2: Project Installation

Once published to a repository, team members can install:

```bash
# Add the Portable marketplace
/plugin marketplace add portable/portable-plugin

# Install the plugin
/plugin install portable@portable
```

### Option 3: Auto-Installation via Project Settings

Add to `.claude/settings.json` in your project repositories:

```json
{
  "extraKnownMarketplaces": {
    "portable": {
      "source": {
        "source": "github",
        "repo": "portable/portable-plugin"
      }
    }
  },
  "enabledPlugins": {
    "portable@portable": true
  }
}
```

When team members trust the repository, Claude Code will prompt them to install the plugin automatically.

## Using the Skills

### Writing Skills

The `writing-skills` skill is automatically invoked when you're creating new skills, editing existing skills, or verifying skills work before deployment.

**Trigger phrases:**
- "Create a new skill for..."
- "I want to add a skill that..."
- "Let's write a skill for..."

**Core principle:** Skills should be created using Test-Driven Development (RED-GREEN-REFACTOR)

### Coaching Software Developers

The `coaching-software-developers` skill is automatically invoked when users request coaching or want to learn while solving problems.

**Trigger phrases:**
- "Help me understand..."
- "Walk me through..."
- "I want to learn..."
- "Coach me on..."

**Core principle:** Guide through questions (90%), only implement when completely stuck (10%)

## Adding New Skills

To add new skills to this plugin:

1. Create a new directory under `skills/`
2. Add a `SKILL.md` file with frontmatter and content
3. Follow the TDD methodology from the `writing-skills` skill
4. Test locally with `claude --plugin-dir .`
5. Submit a pull request

## Plugin Structure

```
portable-plugin/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── skills/                       # Auto-invoked skills
│   ├── writing-skills/
│   │   └── SKILL.md
│   └── coaching-software-developers/
│       └── SKILL.md
└── README.md
```

## Version History

- **0.1.0** - Initial release with writing-skills and coaching-software-developers

## Contributing

1. Create a branch for your skill
2. Follow the `writing-skills` TDD methodology
3. Test thoroughly with pressure scenarios
4. Submit a PR with test results documented

## License

[Add your license here]

## Support

For questions or issues, contact the Portable engineering team.
