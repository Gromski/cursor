# Cursor IDE Rules Documentation

This repo contains a collection of rules that I've developed, designed to guide and enhance the AI assistant's behavior in Cursor. 

These rules help ensure consistent, safe, and high-quality development practices.

## What Are Cursor Rules?

Cursor rules are `.mdc` (Markdown Cursor) files that provide instructions to the AI assistant about how to approach specific tasks, handle certain scenarios, and maintain project standards. They work as prompts that activate automatically based on:

- **File patterns** (`globs`): Rules activate when working with specific file types or paths
- **Always apply** (`alwaysApply`): Some rules are always active regardless of context
- **Manual activation**: Rules can be referenced directly when needed

## Rule Files Overview

### 1. `core-development-workflow.mdc`
**Status**: Always Applied (`alwaysApply: true`)

**Purpose**: The foundational workflow that governs all development actions.

**What it does**:
- Requires checking `/docs/implementation.md` before ANY development action
- Verifies task scope matches documented requirements
- Checks dependencies and prerequisites
- Enforces documentation consultation as the first step
- Classifies tasks as simple (direct implementation) or complex (requires todo list)

**When it activates**: Automatically applied to every development task, ensuring consistent workflow.

---

### 2. `documentation-reference.mdc`
**Status**: Applied to documentation files (`**/docs/**`, `**/*.md`)

**Purpose**: Defines a mandatory hierarchy for consulting documentation.

**What it does**:
- Establishes priority order: Bug Tracking → Implementation Guide → Project Structure → UI/UX Specs
- Ensures bugs are checked before fixes
- Guides documentation reading order
- Requires following documentation links completely

**When it activates**: When working with documentation files or when documentation needs to be consulted.

---

### 3. `bug-tracking-rules.mdc`
**Status**: Applied to bug tracking files and logs

**Purpose**: Comprehensive bug tracking and error management protocol.

**What it does**:
- Mandates all errors be documented in `/docs/bug_tracking.md`
- Requires checking existing bugs before fixing anything
- Prevents regression bugs by reviewing history
- Defines bug status workflow: Open → In Progress → Resolved → Verified
- Specifies that only humans can mark bugs as "Verified"
- Enforces sequential bug numbering and complete documentation

**When it activates**: When working with bug tracking files, log files, or when errors are encountered.

---

### 4. `bug-squash.mdc`
**Status**: Manually activated (not always applied)

**Purpose**: Deep diagnostic protocol for persistent bugs that haven't been resolved through normal methods.

**What it does**:
- Initiates a systematic root cause analysis when simpler attempts have failed
- Requires creating minimal reproducible test cases
- Mandates evidence-based hypothesis testing
- Enforces read-write-reread protocol for all file changes
- Requires comprehensive verification and self-audit
- Produces structured after-action reports

**When to use**: Activate this rule when a bug has proven difficult to resolve or when previous fix attempts have failed.

---

### 5. `ui-implementation.mdc`
**Status**: Applied to UI component files (`**/*.tsx`, `**/*.jsx`, `**/*.vue`, `**/*.css`, etc.)

**Purpose**: Ensures UI/UX implementation follows documented specifications.

**What it does**:
- Prohibits UI implementation without consulting `/docs/uiux_doc.md`
- Requires checking page and component specifications
- Enforces responsive design requirements (mobile, tablet, desktop)
- Mandates accessibility compliance (ARIA, keyboard navigation, contrast)
- Ensures design system compliance (tokens, patterns, conventions)
- Requires visual, functional, accessibility, and performance testing

**When it activates**: When working with frontend components, stylesheets, or UI-related files.

---

### 6. `terminal-safety.mdc`
**Status**: Applied to shell scripts and config files (`**/*.sh`, `**/*.zsh`, `**/package.json`, etc.)

**Purpose**: Prevents hanging commands and system issues on macOS/zsh.

**What it does**:
- Mandates output limits (default: 20 lines) for verbose commands
- Requires background execution (`&!`) for long-running processes
- Prohibits interactive commands without safeguards
- Enforces timeout handling for network requests
- Provides safe alternatives for development servers and builds
- Includes emergency procedures for hanging processes
- macOS/zsh-specific optimizations

**When it activates**: When working with shell scripts, package files, or executing terminal commands.

---

### 7. `implementation-plan-generator.mdc`
**Status**: Manually activated (not always applied)

**Purpose**: Guides the creation of comprehensive implementation plans from Product Requirements Documents (PRDs).

**What it does**:
- Analyzes PRDs to extract features, pages, and data entities
- Creates structured implementation stages
- Generates detailed frontend page specifications
- Defines complete backend CRUD operations
- Recommends technology stack with documentation links
- Creates organized documentation structure in `/docs/`
- Produces comprehensive implementation plans with checkboxes

**When to use**: Activate when starting a new project or major feature that requires planning and documentation.

---

## How Rules Work Together

The rules form a layered system where different rules activate based on context:

```
┌─────────────────────────────────────────┐
│ core-development-workflow.mdc           │ ← Always Active
│ (Foundation for all development)        │
└─────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
┌───────▼──────────┐   ┌────────▼──────────┐
│ documentation-   │   │ Working on UI?    │
│ reference.mdc    │   │ ui-implementation │
│ (Consults docs)  │   │ .mdc activates    │
└───────┬──────────┘   └────────┬──────────┘
        │                       │
        │  If bugs/errors:      │
        └───────┬───────────────┘
                │
    ┌───────────▼───────────┐
    │ bug-tracking-rules    │
    │ (Documents & checks)  │
    └───────────┬───────────┘
                │
        If bug persists:
                │
    ┌───────────▼───────────┐
    │ bug-squash.mdc        │
    │ (Deep analysis)       │
    └───────────────────────┘
```

### Example Workflow

1. **Starting a task**: `core-development-workflow.mdc` activates, requiring documentation check
2. **Reading docs**: `documentation-reference.mdc` ensures proper consultation order
3. **Implementing UI**: `ui-implementation.mdc` activates for React/Vue components
4. **Running commands**: `terminal-safety.mdc` ensures safe execution
5. **Encountering error**: `bug-tracking-rules.mdc` requires documentation
6. **Persistent bug**: Manually activate `bug-squash.mdc` for deep analysis

---

## Rule Activation

### Automatic Activation
Rules activate automatically based on:
- **File patterns** in `globs` field
- **Always apply** setting (`alwaysApply: true`)
- **File types** being edited (e.g., `.tsx` files trigger UI rules)

### Manual Activation
To manually reference a rule:
- Mention the rule name in your request
- Reference the specific rule file
- Describe the scenario that requires the rule

### Rule Headers
Each rule file contains metadata:
```yaml
---
description: Brief description of what the rule does
globs: ["file patterns that trigger this rule"]
alwaysApply: true/false
---
```

---

## Best Practices for Using Rules

1. **Trust the workflow**: The `core-development-workflow` ensures proper process
2. **Let rules activate automatically**: File-based activation works seamlessly
3. **Check documentation first**: The rules enforce this, but be aware of it
4. **Document bugs immediately**: `bug-tracking-rules` requires this for quality
5. **Use terminal safety**: Always consider command safety, especially on macOS
6. **Follow UI specifications**: Never skip documentation when implementing UI

---

## Rule File Structure

Each rule file follows this structure:

```markdown
---
description: What the rule does
globs: ["file patterns"]
alwaysApply: false
---

# Rule Title

## Main Directive
[Primary purpose]

## Protocols
[Specific procedures and requirements]

## Critical Rules
[Absolute requirements that must be followed]
```

---

## Customization

These rules can be customized for your project by:

1. **Modifying glob patterns**: Adjust which files trigger rules
2. **Editing protocols**: Adapt procedures to your workflow
3. **Adding project-specific rules**: Create new `.mdc` files for your needs
4. **Adjusting priorities**: Change the order or hierarchy as needed

---

## Troubleshooting

### Rule Not Activating?
- Check the `globs` patterns match your file paths
- Verify `alwaysApply` is set correctly
- Ensure the file extension matches expected patterns

### Conflicting Rules?
- Rules are designed to complement each other
- `core-development-workflow` provides the foundation
- More specific rules (UI, terminal) add specialized behavior

### Want to Disable a Rule?
- Set `alwaysApply: false`
- Remove or modify `globs` patterns to exclude files
- Or simply don't reference it in your requests

---

## Additional Resources

- [Cursor IDE Documentation](https://cursor.sh/docs)
- [Cursor Rules Guide](https://cursor.sh/docs/rules)

---

**Note**: These rules are designed to work seamlessly with Cursor IDE's AI assistant. They help maintain consistency, prevent common mistakes, and ensure high-quality development practices across your projects.
