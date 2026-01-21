# Creating a Portable Claude Plugin

## Overview

This document outlines the requirements and process for creating a custom Claude Code plugin for Portable, containing language/framework-agnostic skills to share best practice workflows across the team.

## What You'll Build

A **Claude Code Plugin** is a packaged collection of:
- **Skills** - Instructions/workflows Claude follows (like TDD, code review, debugging patterns)
- **Commands** - User-invocable actions (via `/command-name`)
- **Agents** - Custom subagents for specialised tasks
- **Hooks** - Event handlers (e.g., auto-format on file save)
- **MCP Servers** - External tool integrations
- **LSP Servers** - Language server integrations

For Portable's use case, you'll primarily focus on **skills** - reusable workflows and best practices.

## Plugin Structure

### Minimal Plugin Structure
```
portable-claude-plugin/
├── .claude-plugin/
│   └── plugin.json              # Required: Plugin manifest
├── skills/                       # Agent-invoked skills
│   ├── code-review/
│   │   └── SKILL.md
│   ├── debugging-workflow/
│   │   └── SKILL.md
│   └── api-design/
│       └── SKILL.md
├── commands/                     # User-invoked commands
│   └── pr-template/
│       └── SKILL.md
└── README.md                     # Documentation
```

### Required File: plugin.json

Located at `.claude-plugin/plugin.json`:

```json
{
  "name": "portable-workflows",
  "description": "Portable's best practice workflows for Claude Code",
  "version": "1.0.0",
  "author": {
    "name": "Portable",
    "email": "[email protected]"
  },
  "homepage": "https://github.com/portable/claude-plugin",
  "license": "MIT"
}
```

**Important**: Only `plugin.json` goes inside `.claude-plugin/`. All other directories (`skills/`, `commands/`, etc.) must be at the plugin root level.

## Skill vs Command

| Type | Location | Invocation | Use Case |
|------|----------|------------|----------|
| **Skill** | `skills/` | Claude auto-invokes when relevant | Workflow patterns, best practices |
| **Command** | `commands/` | User invokes with `/plugin:command` | Templates, utilities, specific actions |

### Skill Example (Auto-Invoked)

`skills/defensive-coding/SKILL.md`:
```markdown
---
name: defensive-coding
description: Use when writing production code that handles external input, API calls, or user data. Applies defensive programming patterns.
---

# Defensive Coding Patterns

## When to Apply
- Handling external API responses
- Processing user input
- Database operations
- File system operations

## Core Principles

1. **Validate at Boundaries**
   - Validate all external input
   - Don't trust data from APIs, users, or databases

2. **Fail Fast with Clear Messages**
   ```typescript
   // ❌ Bad: Silent failure
   const user = await db.getUser(id);

   // ✅ Good: Explicit validation
   const user = await db.getUser(id);
   if (!user) {
     throw new Error(`User not found: ${id}`);
   }
   ```

3. **Use Type Guards**
   ```typescript
   function isValidEmail(email: unknown): email is string {
     return typeof email === 'string' && /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
   }
   ```

## Common Mistakes
- Assuming API responses match TypeScript types
- Not handling null/undefined explicitly
- Catching errors without proper logging
```

### Command Example (User-Invoked)

`commands/pr-template/SKILL.md`:
```markdown
---
description: Generate a pull request description following Portable standards
disable-model-invocation: true
argument-hint: [branch-name]
---

Generate a pull request description for branch "$ARGUMENTS" with:

## Summary
[Concise description of changes]

## Changes
- [Bullet point list of key changes]

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing completed

## Deployment Notes
[Any special deployment considerations]

## Screenshots/Videos
[If applicable]
```

Users invoke with: `/portable-workflows:pr-template feature/new-api`

## Creating Skills Following TDD Principles

According to the `writing-skills` guidance loaded earlier, **skills should be created using Test-Driven Development**:

### RED-GREEN-REFACTOR Cycle for Skills

1. **RED: Create Failing Test**
   - Run a "pressure scenario" with a subagent WITHOUT the skill
   - Document exact behaviour and rationalisations
   - Identify what goes wrong

2. **GREEN: Write Minimal Skill**
   - Write skill that addresses those specific failures
   - Test with subagent - verify compliance
   - Don't add hypothetical content

3. **REFACTOR: Close Loopholes**
   - Find new rationalisations
   - Add explicit counters
   - Re-test until bulletproof

### Example: Testing a TDD Skill

**Pressure Scenario** (without skill):
```
Task: Implement a user authentication feature
Pressure: "The client needs this today"
```

**Expected Failure**: Agent writes implementation code before tests

**Skill Content** (addressing failure):
```markdown
## Red Flags - STOP and Start Over

These thoughts mean you're about to violate TDD:
- "Too simple to test"
- "I'll test after"
- "Tests after achieve same goals"
- "This is different because..."

**All of these mean: Delete code. Start over with TDD.**
```

## Distribution Options

### Option 1: GitHub Repository (Recommended)

1. Create a GitHub repository: `portable/claude-plugin`
2. Add plugin structure
3. Team members install with:
   ```bash
   /plugin marketplace add portable/claude-plugin
   /plugin install portable-workflows@portable
   ```

### Option 2: Internal Git Server

```bash
/plugin marketplace add https://git.portable.com/tools/claude-plugin.git
```

### Option 3: Team Auto-Installation

Add to `.claude/settings.json` in your project repositories:

```json
{
  "extraKnownMarketplaces": {
    "portable": {
      "source": {
        "source": "github",
        "repo": "portable/claude-plugin"
      }
    }
  },
  "enabledPlugins": {
    "portable-workflows@portable": true
  }
}
```

When team members trust the repository, Claude Code will prompt them to install the plugin automatically.

### Option 4: Managed Settings (Organisation-Wide)

For enterprise deployment, configure managed settings to:
- Auto-install approved plugins
- Restrict to approved marketplaces only
- Deploy organisation-wide standards

## Marketplace Structure

If you want to distribute multiple plugins:

```
portable-claude-marketplace/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   ├── workflows/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   ├── templates/
│   └── integrations/
└── README.md
```

**marketplace.json**:
```json
{
  "name": "portable",
  "owner": {
    "name": "Portable",
    "email": "[email protected]"
  },
  "metadata": {
    "description": "Portable's approved Claude Code plugins",
    "pluginRoot": "./plugins"
  },
  "plugins": [
    {
      "name": "portable-workflows",
      "source": "workflows",
      "description": "Best practice workflows for development",
      "category": "Development Workflows",
      "keywords": ["tdd", "code-review", "debugging"]
    },
    {
      "name": "portable-templates",
      "source": "templates",
      "description": "Code and document templates"
    }
  ]
}
```

## Recommended Skills for Portable

Based on language/framework-agnostic workflows:

### Development Workflows
- **Test-Driven Development** - Write tests first
- **Code Review Checklist** - Systematic review process
- **Debugging Workflow** - Root cause analysis process
- **API Design Patterns** - RESTful/GraphQL best practices

### Quality & Security
- **Defensive Coding** - Input validation, error handling
- **Security Review** - OWASP top 10 checks
- **Performance Checklist** - Common optimization patterns
- **Accessibility Guidelines** - WCAG compliance patterns

### Documentation
- **Technical Documentation** - ADRs, runbooks
- **PR Description Template** - Standardised PR format
- **Incident Report Template** - Post-mortem structure

### Portable-Specific
- **Deployment Workflow** - Portable's deployment process
- **Architecture Patterns** - Portable's architectural standards
- **Testing Standards** - Portable's test coverage requirements
- **Code Style Guide** - Portable's coding conventions

## Testing Your Plugin Locally

### During Development

```bash
# Test plugin without installing
claude --plugin-dir ./portable-claude-plugin

# Or from within Claude Code
/plugin marketplace add ./portable-claude-plugin
```

### Verification Steps

1. **Check skills load**: `/context` to see loaded skills
2. **Test commands**: `/portable-workflows:pr-template test-branch`
3. **Verify auto-invocation**: Trigger scenarios where skills should activate
4. **Check for errors**: `/plugin` → "Errors" tab

## Skill Quality Guidelines

### SKILL.md Frontmatter

```yaml
---
name: skill-name-with-hyphens
description: Use when [specific triggering conditions]. For [specific symptoms/situations].
user-invocable: true  # If users can invoke with /command
disable-model-invocation: false  # If Claude should auto-invoke
allowed-tools: Read, Grep, Bash  # Tools Claude can use without permission
---
```

### Description Best Practices

**Critical**: The `description` field determines when Claude loads your skill.

✅ **Good Descriptions** (specific triggering conditions):
```yaml
description: Use when implementing features or fixing bugs, before writing implementation code
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently
description: Use when code review is complete and ready to merge to production
```

❌ **Bad Descriptions** (too vague or includes workflow summary):
```yaml
description: For test-driven development  # Too vague
description: Helps with writing better code  # Not specific
description: Use for TDD - write test first, watch it fail  # Summarises workflow
```

**Why**: If you summarise the workflow in the description, Claude may follow just the description instead of reading the full skill content.

### Token Efficiency

Skills load into conversation context. Keep them concise:

- **Target**: < 500 words per skill
- **Frequently-loaded skills**: < 200 words
- Use tables and lists over paragraphs
- Reference external files for heavy documentation
- Cross-reference other skills instead of repeating

### Structure Template

```markdown
---
name: skill-name
description: Use when [triggering conditions]
---

# Skill Name

## Overview
What is this? Core principle in 1-2 sentences.

## When to Use
- Bullet list of symptoms/situations
- When NOT to use

## Quick Reference
| Situation | Action |
|-----------|--------|
| ... | ... |

## Implementation
[Code examples, patterns]

## Common Mistakes
- What goes wrong + how to fix
```

## Versioning and Updates

### Semantic Versioning

Use semantic versioning in `plugin.json`:
- `1.0.0` - Initial release
- `1.1.0` - New skills added (backward compatible)
- `2.0.0` - Breaking changes (rename/remove skills)

### Auto-Updates

By default:
- Official Anthropic marketplace: Auto-update enabled
- Third-party marketplaces: Auto-update **disabled**

Users can enable auto-updates:
```bash
/plugin marketplace update portable
```

Or disable globally:
```bash
export DISABLE_AUTOUPDATER=true
```

## Security Considerations

### Private Repositories

For private GitHub repos, team members need:
```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
```

### Restricted Marketplaces

Use managed settings to restrict which marketplaces teams can install:

```json
{
  "strictKnownMarketplaces": [
    {
      "source": "github",
      "repo": "portable/claude-plugin"
    }
  ]
}
```

### Allowed Tools

Restrict tool access in skill frontmatter:
```yaml
allowed-tools: Read, Grep, Glob
```

Prevents skills from using potentially dangerous tools like `Bash` without permission.

## Getting Started Checklist

- [ ] Create GitHub repository (e.g., `portable/claude-plugin`)
- [ ] Set up basic plugin structure
- [ ] Create `plugin.json` with metadata
- [ ] Identify first 3-5 skills to create
- [ ] For each skill:
  - [ ] Run baseline test (without skill)
  - [ ] Document failures/rationalisations
  - [ ] Write skill addressing those failures
  - [ ] Test with skill present
  - [ ] Refine based on new rationalisations
- [ ] Add README with installation instructions
- [ ] Test locally with `--plugin-dir`
- [ ] Push to GitHub
- [ ] Share installation instructions with team
- [ ] Gather feedback and iterate

## Resources

- [Official Skills Documentation](https://code.claude.com/docs/en/skills)
- [Plugin Creation Guide](https://code.claude.com/docs/en/plugins)
- [Plugin Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [Discover Plugins](https://code.claude.com/docs/en/discover-plugins)

## Example: Minimal Portable Plugin

```bash
# Create structure
mkdir -p portable-claude-plugin/.claude-plugin
mkdir -p portable-claude-plugin/skills/tdd

# Create manifest
cat > portable-claude-plugin/.claude-plugin/plugin.json << 'EOF'
{
  "name": "portable-workflows",
  "description": "Portable's best practice development workflows",
  "version": "1.0.0",
  "author": {
    "name": "Portable"
  }
}
EOF

# Create first skill
cat > portable-claude-plugin/skills/tdd/SKILL.md << 'EOF'
---
name: test-driven-development
description: Use when implementing any feature or bugfix, before writing implementation code
---

# Test-Driven Development

## The Rule
Write the test BEFORE writing implementation code. No exceptions.

## Process
1. Write a failing test
2. Run it and watch it fail
3. Write minimal code to pass
4. Run test and watch it pass
5. Refactor
6. Repeat

## Red Flags - STOP and Start Over
- "Too simple to test"
- "I'll test after"
- "Already manually tested"

**All of these mean: Delete code. Start over with test first.**
EOF

# Test locally
claude --plugin-dir ./portable-claude-plugin
```

## Next Steps

1. **Decide on initial skills** - What workflows/patterns do you want to standardise?
2. **Create GitHub repository** - Host the plugin for team distribution
3. **Build incrementally** - Start with 2-3 high-value skills
4. **Test with team** - Get feedback before adding more
5. **Iterate based on usage** - Add skills as patterns emerge
