# Recommended Portable Claude Plugin Structure

## Repository Structure

```
portable-claude-plugin/
├── .claude-plugin/
│   └── plugin.json
│
├── skills/                           # Auto-invoked by Claude
│   ├── development/
│   │   ├── test-driven-development/
│   │   │   └── SKILL.md
│   │   ├── code-review-workflow/
│   │   │   └── SKILL.md
│   │   ├── debugging-systematic/
│   │   │   └── SKILL.md
│   │   └── pair-programming/
│   │       └── SKILL.md
│   │
│   ├── architecture/
│   │   ├── api-design/
│   │   │   └── SKILL.md
│   │   ├── database-design/
│   │   │   └── SKILL.md
│   │   ├── microservices-patterns/
│   │   │   └── SKILL.md
│   │   └── event-driven-architecture/
│   │       └── SKILL.md
│   │
│   ├── quality/
│   │   ├── defensive-coding/
│   │   │   └── SKILL.md
│   │   ├── security-review/
│   │   │   └── SKILL.md
│   │   ├── performance-optimization/
│   │   │   └── SKILL.md
│   │   └── accessibility-standards/
│   │       └── SKILL.md
│   │
│   └── portable-specific/
│       ├── deployment-workflow/
│       │   └── SKILL.md
│       ├── incident-response/
│       │   └── SKILL.md
│       └── data-pipeline-patterns/
│           └── SKILL.md
│
├── commands/                         # User-invoked with /portable:command
│   ├── pr-template/
│   │   └── SKILL.md
│   ├── adr-template/                # Architecture Decision Record
│   │   └── SKILL.md
│   ├── incident-report/
│   │   └── SKILL.md
│   └── runbook-template/
│       └── SKILL.md
│
├── docs/
│   ├── creating-skills.md           # Team guide for adding skills
│   ├── skill-testing.md             # How to test skills with TDD
│   └── contributing.md
│
├── examples/                         # Example skills for reference
│   └── example-skill/
│       └── SKILL.md
│
├── .github/
│   └── workflows/
│       └── validate-plugin.yml      # CI to validate plugin structure
│
├── README.md
└── LICENSE
```

## Plugin Manifest

`.claude-plugin/plugin.json`:

```json
{
  "name": "portable",
  "description": "Portable's engineering best practices and workflows for Claude Code",
  "version": "1.0.0",
  "author": {
    "name": "Portable",
    "email": "[email protected]"
  },
  "homepage": "https://github.com/portable/claude-plugin",
  "repository": "https://github.com/portable/claude-plugin",
  "license": "MIT",
  "keywords": [
    "portable",
    "best-practices",
    "workflows",
    "engineering",
    "data-pipelines"
  ]
}
```

## Starter Skills (Prioritised)

### Phase 1: Core Development Workflows (Weeks 1-2)

These are the highest-value, most broadly applicable skills:

#### 1. Test-Driven Development
**Priority**: Critical
**File**: `skills/development/test-driven-development/SKILL.md`
**Why**: Foundational practice that applies to all code

```yaml
---
name: test-driven-development
description: Use when implementing features or fixing bugs, before writing implementation code
---
```

#### 2. Code Review Workflow
**Priority**: Critical
**File**: `skills/development/code-review-workflow/SKILL.md`
**Why**: Standardises review process across team

```yaml
---
name: code-review-workflow
description: Use when reviewing pull requests or preparing code for review
---
```

#### 3. Defensive Coding
**Priority**: High
**File**: `skills/quality/defensive-coding/SKILL.md`
**Why**: Prevents production issues, especially important for data pipelines

```yaml
---
name: defensive-coding
description: Use when writing production code handling external input, API calls, database operations, or file system operations
---
```

#### 4. Systematic Debugging
**Priority**: High
**File**: `skills/development/debugging-systematic/SKILL.md`
**Why**: Reduces time spent on bug investigation

```yaml
---
name: systematic-debugging
description: Use when encountering bugs, test failures, or unexpected behaviour before proposing fixes
---
```

### Phase 2: Portable-Specific (Weeks 3-4)

#### 5. Data Pipeline Patterns
**Priority**: High (Portable-specific)
**File**: `skills/portable-specific/data-pipeline-patterns/SKILL.md`
**Why**: Core to Portable's business

```yaml
---
name: data-pipeline-patterns
description: Use when designing or implementing data pipelines, ETL processes, or data transformations
---

# Data Pipeline Patterns

## Core Principles

1. **Idempotency**
   - Pipelines can be re-run safely
   - Same input → same output

2. **Explicit Error Handling**
   - Fail fast with clear errors
   - Distinguish transient vs permanent failures

3. **Observable Operations**
   - Log key metrics and checkpoints
   - Enable debugging in production

## Pattern: Checkpointing

```python
# ✅ Good: Resumable pipeline
def process_batch(checkpoint_id: str):
    if is_already_processed(checkpoint_id):
        logger.info(f"Skipping {checkpoint_id} - already processed")
        return

    result = expensive_operation()
    save_checkpoint(checkpoint_id, result)
    return result
```

## Pattern: Schema Validation

```python
# ✅ Good: Validate early
def load_data(source: DataSource) -> pd.DataFrame:
    df = source.read()

    required_columns = {'user_id', 'timestamp', 'event_type'}
    missing = required_columns - set(df.columns)
    if missing:
        raise ValueError(f"Missing required columns: {missing}")

    return df
```
```

#### 6. Deployment Workflow
**Priority**: Medium
**File**: `skills/portable-specific/deployment-workflow/SKILL.md`
**Why**: Standardises deployment process

```yaml
---
name: deployment-workflow
description: Use when deploying code to staging or production environments
---
```

### Phase 3: Architecture & Design (Month 2)

#### 7. API Design Patterns
#### 8. Database Design Patterns
#### 9. Event-Driven Architecture
#### 10. Microservices Patterns

### Phase 4: Quality & Security (Month 2-3)

#### 11. Security Review Checklist
#### 12. Performance Optimization Patterns
#### 13. Accessibility Standards

## User-Invocable Commands

### PR Template
**File**: `commands/pr-template/SKILL.md`

```yaml
---
description: Generate pull request description following Portable standards
disable-model-invocation: true
argument-hint: [branch-name]
---

Generate a PR description for branch "$ARGUMENTS":

## Summary
[What does this PR do?]

## Motivation
[Why is this change needed?]

## Changes
- [Key change 1]
- [Key change 2]

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Performance tested (if applicable)

## Deployment
- [ ] Database migrations (if any)
- [ ] Configuration changes (if any)
- [ ] Feature flags (if any)

## Screenshots/Logs
[If applicable]

## Rollback Plan
[How to revert if issues arise]
```

Usage: `/portable:pr-template feature/new-connector`

### ADR Template
**File**: `commands/adr-template/SKILL.md`

```yaml
---
description: Create an Architecture Decision Record for significant technical decisions
disable-model-invocation: true
argument-hint: [decision-title]
---

Create an ADR for "$ARGUMENTS":

# ADR-XXXX: [Decision Title]

## Status
Proposed | Accepted | Deprecated | Superseded

## Context
[What is the issue we're seeing that is motivating this decision?]

## Decision
[What is the change we're proposing and/or doing?]

## Consequences
**Positive:**
- [What becomes easier?]

**Negative:**
- [What becomes harder?]

**Neutral:**
- [What trade-offs are we making?]

## Alternatives Considered
1. **[Alternative 1]**
   - Pros: ...
   - Cons: ...
   - Why rejected: ...
```

Usage: `/portable:adr-template Use PostgreSQL for event store`

### Incident Report
**File**: `commands/incident-report/SKILL.md`

```yaml
---
description: Generate incident report template following Portable's post-mortem process
disable-model-invocation: true
argument-hint: [incident-id]
---

Create incident report for "$ARGUMENTS":

# Incident Report: [ID]

## Summary
**Date**: [YYYY-MM-DD]
**Duration**: [X hours]
**Severity**: Critical | High | Medium | Low
**Services Affected**: [List]
**Customer Impact**: [Description]

## Timeline
- **HH:MM** - [First detection]
- **HH:MM** - [Key investigation steps]
- **HH:MM** - [Resolution]

## Root Cause
[Technical explanation of what went wrong]

## Resolution
[What fixed the issue]

## Action Items
- [ ] **[Owner]** - [Action item with deadline]
- [ ] **[Owner]** - [Preventative measure]

## Lessons Learned
**What went well:**
- [Positive aspects of response]

**What to improve:**
- [Areas for improvement]
```

Usage: `/portable:incident-report INC-2026-001`

## Installation Instructions for Team

### Option 1: Manual Installation

Add to team documentation:

```bash
# Add Portable's marketplace
/plugin marketplace add portable/claude-plugin

# Install the plugin
/plugin install portable@portable
```

### Option 2: Auto-Installation via Project Settings

Add to `.claude/settings.json` in your main repositories:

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
    "portable@portable": true
  }
}
```

Commit this file. When team members trust the repository, Claude Code will prompt them to install the plugin.

### Option 3: Managed Settings (Enterprise)

For organisation-wide deployment, contact your Claude Code administrator to configure managed settings.

## Development Workflow

### Adding a New Skill

1. **Identify the need**
   - What pattern/workflow is being repeated?
   - Is it broadly applicable or project-specific?

2. **Test without the skill (RED)**
   ```bash
   # Spawn subagent without skill
   # Document what goes wrong
   # Capture exact rationalisations
   ```

3. **Write the skill (GREEN)**
   ```bash
   mkdir -p skills/category/skill-name
   vim skills/category/skill-name/SKILL.md
   ```

4. **Test with the skill**
   ```bash
   # Test locally
   claude --plugin-dir .

   # Verify skill loads and works correctly
   ```

5. **Refactor based on feedback**
   - Find loopholes
   - Add explicit counters
   - Test again

6. **Submit PR**
   - Include test results
   - Document use cases
   - Update README if needed

### CI/CD

Create `.github/workflows/validate-plugin.yml`:

```yaml
name: Validate Plugin

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate plugin structure
        run: |
          # Check required files exist
          test -f .claude-plugin/plugin.json

          # Validate JSON syntax
          jq empty .claude-plugin/plugin.json

          # Check skill frontmatter
          for skill in skills/**/SKILL.md; do
            echo "Checking $skill"
            # Validate YAML frontmatter exists
            grep -q "^---$" "$skill"
          done

      - name: Check for common issues
        run: |
          # No files in .claude-plugin except plugin.json
          files=$(find .claude-plugin -type f ! -name plugin.json)
          if [ -n "$files" ]; then
            echo "Error: Only plugin.json should be in .claude-plugin/"
            exit 1
          fi
```

## Governance

### Skill Approval Process

1. **Anyone can propose** - Create PR with new skill
2. **Team review** - At least 2 reviewers approve
3. **Test requirement** - Must include evidence of TDD testing
4. **Documentation** - Must include clear description and examples
5. **Merge** - Once approved, merged and published

### Version Strategy

- **Patch (1.0.x)**: Fix typos, improve clarity, no behaviour change
- **Minor (1.x.0)**: Add new skills, backward compatible
- **Major (x.0.0)**: Remove/rename skills, breaking changes

### Maintenance

- **Quarterly review**: Review usage, deprecate unused skills
- **Feedback collection**: Monthly team retro on skill effectiveness
- **Update cycle**: Skills updated as patterns evolve

## Metrics for Success

Track:
1. **Adoption**: How many team members have installed?
2. **Usage**: Which skills are most frequently triggered?
3. **Effectiveness**: Has code quality improved? (measured via review feedback)
4. **Time savings**: Reduction in common mistakes/rework

## Example: Creating Your First Skill

Let's create the TDD skill as an example:

```bash
# 1. Create directory structure
mkdir -p skills/development/test-driven-development

# 2. Create the skill file
cat > skills/development/test-driven-development/SKILL.md << 'EOF'
---
name: test-driven-development
description: Use when implementing features or fixing bugs, before writing implementation code
---

# Test-Driven Development

## The Rule
**Write the test BEFORE writing implementation code.**

No exceptions. No "I'll test after." No "this is too simple."

## The Cycle

```text
RED → GREEN → REFACTOR → REPEAT
```

1. **RED**: Write a failing test
   - Run it
   - Watch it fail
   - Confirms test is actually testing something

2. **GREEN**: Write minimal code to pass
   - Only enough to make test pass
   - Don't add features not tested

3. **REFACTOR**: Clean up
   - Improve code quality
   - Tests still pass
   - Don't change behaviour

4. **REPEAT**: Next feature

## Quick Reference

| Situation | Action |
|-----------|--------|
| Starting new feature | Write test first |
| Fixing bug | Write failing test that reproduces bug |
| Code already written | Delete it. Start over with test. |
| "Too simple to test" | Still write test. Takes 30 seconds. |

## Red Flags - STOP

These thoughts mean you're violating TDD:

- "Too simple to test"
- "I'll test after implementing"
- "Already manually tested it"
- "Tests after achieve the same purpose"
- "This is different because..."

**All of these mean: Delete code. Start over with test first.**

## Why This Matters

| Writing tests after | Writing tests first |
|-------------------|-------------------|
| Tests ask "what does this do?" | Tests ask "what should this do?" |
| Easy to write tests that pass | Tests fail until code works |
| Confirms code works *now* | Confirms code works *correctly* |
| No guarantee of coverage | Coverage by design |

## Common Mistakes

**Mistake**: Writing multiple tests before any implementation
**Fix**: One test, make it pass, then next test

**Mistake**: Writing implementation "just to try something"
**Fix**: Write test describing what you want to try

**Mistake**: Skipping TDD for "quick fixes"
**Fix**: Quick fixes cause more bugs. Write test first.

## Example

```typescript
// ❌ WRONG: Implementation first
function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

// ✅ RIGHT: Test first
describe('validateEmail', () => {
  it('should reject emails without @', () => {
    expect(validateEmail('invalid')).toBe(false);
  });

  it('should accept valid emails', () => {
    expect(validateEmail('[email protected]')).toBe(true);
  });
});

// NOW write implementation to pass tests
function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

## Resources

- [Test-Driven Development by Example](https://www.amazon.com/Test-Driven-Development-Kent-Beck/dp/0321146530) - Kent Beck
- [Growing Object-Oriented Software, Guided by Tests](https://www.amazon.com/Growing-Object-Oriented-Software-Guided-Tests/dp/0321503627)
EOF

# 3. Test locally
claude --plugin-dir .

# 4. Try triggering it
# Start implementing a feature without tests - the skill should activate
```

## Next Steps

1. Create GitHub repository: `portable/claude-plugin`
2. Set up basic structure (copy from this document)
3. Create first skill (TDD recommended)
4. Test with 2-3 team members
5. Gather feedback
6. Iterate and add more skills
7. Document team installation process
8. Roll out to full team
