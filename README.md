# Claude Code Skills

A collection of reusable skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Anthropic's CLI tool for Claude.

## Available Skills

| Skill | Description | Invocation | Context |
|-------|-------------|------------|---------|
| **arXiv** | Fetch today's new astro-ph papers from arXiv and produce an HTML summary table, prioritizing dark energy, flux calibration, and AI/ML papers. | `/arXiv` | Forked subagent |
| **latexify** | Convert images of handwritten notes (PNG, JPG, PDF) into LaTeX source code and compiled PDF output. | `/latexify [-h] [-t] [-o <output>] [file1 file2 ...]` | Inline |
| **newskill** | Interactively create a new Claude Code skill through conversation. Gathers requirements, then iteratively drafts and refines the skill with user feedback. | `/newskill [skill-name]` | Inline |

## How to Install a Skill

Claude Code skills are Markdown files (`SKILL.md`) that live in a specific directory structure. Each skill gets its own folder.

### 1. Choose a scope

- **Personal skills** (available in all your projects): `~/.claude/skills/<skill-name>/SKILL.md`
- **Project skills** (available only in one repo): `<project-root>/.claude/skills/<skill-name>/SKILL.md`

### 2. Download and install

Clone this repo (or download individual skill folders) and copy them into your skills directory:

```bash
# Clone the repo
git clone https://github.com/stubbslab/ClaudeSkills.git

# Install a skill for personal use (all projects)
cp -r ClaudeSkills/skills/arXiv ~/.claude/skills/
cp -r ClaudeSkills/skills/newskill ~/.claude/skills/

# Or install for a specific project only
cp -r ClaudeSkills/skills/arXiv /path/to/your/project/.claude/skills/
```

### 3. Restart Claude Code

Skills are loaded at startup. After installing, restart Claude Code (or start a new session) to pick up the new skills. You can then invoke them with `/<skill-name>`.

## How to Create and Share Your Own Skills

### Skill file structure

Each skill is a single `SKILL.md` file with YAML frontmatter and Markdown instructions:

```markdown
---
name: my-skill
description: Short description of what the skill does.
context: fork          # "fork" for subagent, omit for inline
agent: general-purpose # agent type if forked
allowed-tools: WebFetch, Write, Bash, Read
---

# Skill Title

## Step 1: Do something
Instructions for Claude...

## Step 2: Do something else
More instructions...
```

### Key frontmatter fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Skill name (used for `/name` invocation) |
| `description` | Yes | Short description shown in skill listings |
| `context` | No | Set to `fork` to run as a subagent |
| `agent` | No | Agent type for forked skills (e.g., `general-purpose`) |
| `allowed-tools` | No | Comma-separated list of tools the skill can use |
| `argument-hint` | No | Hint for arguments (e.g., `[filename]`) |

### Sharing a skill

1. Create a folder named after your skill containing a `SKILL.md` file
2. Place it under `skills/` in this repo
3. Update the summary table in this README
4. Submit a pull request

## License

Copyright (c) 2025 President and Fellows of Harvard College. Non-commercial use only. See [LICENSE](LICENSE) for details.
