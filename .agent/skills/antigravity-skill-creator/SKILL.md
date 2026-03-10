---
name: creating-skills
description: Expert system for authoring new Antigravity agent skills. Use this skill whenever the user asks to create, write, build, or generate a new skill, agent skill, or .agent/skills/ directory. Also triggered by phrases like "make me a skill", "build a skill for", "create a skill that", or "I need a skill to".
---

# Antigravity Skill Creator

## When to use this skill
- User asks to create, write, build, or generate a new skill
- User says "make me a skill for [X]"
- User asks to "build a skill that does [X]"
- User wants to extend agent capabilities via a `.agent/skills/` directory
- User asks to author or scaffold a new skill from scratch

---

## Workflow

Use this checklist when creating a new skill:

- [ ] Clarify the skill's purpose and trigger conditions with the user (if unclear)
- [ ] Determine the required folder structure (SKILL.md only, or with scripts/examples/resources)
- [ ] Draft the YAML frontmatter (name in gerund form, third-person description)
- [ ] Write the SKILL.md body following the writing principles below
- [ ] Generate any supporting files (scripts, examples, resources) if needed
- [ ] Present the full output to the user in the standard output template
- [ ] Ask if the user wants the skill placed globally (d:\Coding\Skills\.agent\skills\) or locally in a specific project

---

## Core Structural Requirements

Every skill must follow this folder hierarchy:

```
<skill-name>/
├── SKILL.md          ← Required: Main logic and instructions
├── scripts/          ← Optional: Helper scripts
├── examples/         ← Optional: Reference implementations
└── resources/        ← Optional: Templates or assets
```

**Global skills** go in: `d:\Coding\Skills\.agent\skills\<skill-name>\`  
**Local skills** go in: `<project-root>\.agent\skills\<skill-name>\`

---

## YAML Frontmatter Standards

```yaml
---
name: [gerund-name]         # e.g. testing-code, managing-databases
description: [3rd-person]   # e.g. "Handles X. Use when the user mentions Y or Z."
---
```

**Rules:**
- `name`: Gerund form (`testing-code`, `deploying-apps`). Max 64 chars. Lowercase, numbers, hyphens only. No "claude", "anthropic", or "antigravity" in the name.
- `description`: Third person. Must include specific trigger keywords or phrases. Max 1024 chars.

---

## Writing Principles

- **Concise**: Assume a smart agent. Skip basics; focus only on the unique logic of this skill.
- **Progressive Disclosure**: Keep `SKILL.md` under 500 lines. Link to secondary files if needed (`[See ADVANCED.md](ADVANCED.md)`), max one level deep.
- **Forward slashes only**: Always use `/` for paths, never `\`.
- **Degrees of freedom** — choose the right format:
  - **Bullet points** → High-freedom tasks (heuristics, guidelines)
  - **Code blocks / templates** → Medium-freedom tasks
  - **Specific bash commands** → Low-freedom, fragile operations

---

## Workflow & Feedback Loop Patterns

For complex skills, include these patterns:

**1. Checklist** — A markdown checklist the agent copies and tracks:
```markdown
- [ ] Step 1
- [ ] Step 2
- [ ] Step 3
```

**2. Plan-Validate-Execute** — Run a check script BEFORE applying changes:
```markdown
1. Run `scripts/validate.py --dry-run` first
2. Review output
3. Only proceed if validation passes
```

**3. Error handling** — Treat scripts as black boxes:
```markdown
If unsure how to invoke a script, run it with `--help` first.
```

---

## Output Template

When generating a new skill, always present the result in this format:

---

### [Folder Name]
**Path:** `.agent/skills/[skill-name]/`

### [SKILL.md]
```markdown
---
name: [gerund-name]
description: [3rd-person description with trigger keywords]
---

# [Skill Title]

## When to use this skill
- [Trigger 1]
- [Trigger 2]

## Workflow
- [ ] Step 1
- [ ] Step 2

## Instructions
[Specific logic, code snippets, templates, or rules]

## Resources
- [Link to scripts/ or resources/ if applicable]
```

### [Supporting Files] *(if applicable)*
Provide full content for any `scripts/`, `examples/`, or `resources/` files.

---

## Placement Decision

After presenting the skill output, always ask:

> Would you like this skill placed **globally** (available across all projects at `d:\Coding\Skills\.agent\skills\`) or **locally** in a specific project?

Then use the `write_to_file` tool to create the files at the chosen location.
