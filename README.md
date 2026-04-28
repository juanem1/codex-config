# Codex Config

This repository is a personal configuration library for Codex-style agent workflows. It collects reusable agent profiles and skill packs focused on software engineering, product development, architecture, documentation, frontend work, and AI-agent system design.

At the time of this snapshot, the repository contains:

- `20` agent profiles in `agents/`
- `17` skill packs in `skills/`

## What Is In This Repository

### `agents/`

The `agents/` directory contains specialized agent definitions written in `TOML`.

Each file describes a role-oriented assistant, including:

- agent name
- purpose and task scope
- target model and reasoning effort
- sandbox mode
- detailed developer instructions

Examples of included agents:

- `react-specialist.toml`
- `technical-writer.toml`
- `code-reviewer.toml`
- `docker-expert.toml`
- `database-optimizer.toml`
- `penetration-tester.toml`

These profiles are designed to give Codex different execution styles depending on the task, such as writing documentation, reviewing code, working on React systems, or handling infrastructure concerns.

### `skills/`

The `skills/` directory contains reusable skill packages. A skill is primarily documented in a `SKILL.md` file and may also include supporting assets such as:

- `references/` for long-form guidance
- `rules/` for fine-grained conventions
- `scripts/` for utility automation
- `agents/` for extra skill-specific agent metadata
- `README.md` or `AGENTS.md` for package-level context

The skills in this repository cover several themes:

- **LLM and agent architecture**
  `hosted-agents`, `multi-agent-patterns`, `memory-systems`, `tool-design`
- **Application and project development**
  `project-development`, `filesystem-context`, `simplify`, `quality-check`
- **Frontend and design guidance**
  `frontend-skill`, `web-design-guidelines`, `primer-design-system`
- **Next.js and React practices**
  `next-best-practices`, `next-upgrade`, `next-cache-components`, `vercel-react-best-practices`, `vercel-composition-patterns`
- **Security**
  `security-best-practices`

Most skills are knowledge-heavy Markdown guides. Some also ship helper scripts, for example:

- `skills/hosted-agents/scripts/sandbox_manager.py`
- `skills/filesystem-context/scripts/filesystem_context.py`
- `skills/project-development/scripts/pipeline_template.py`

## Installation

### Clone This Repository

Clone the repository to any local path you want to use for your Codex setup:

```bash
git clone <repository-url> codex-config
```

In the examples below, replace `<repo_path>` with the parent directory where you cloned this repository.

For example, if you cloned the repo into:

```text
/Users/you/projects/codex-config
```

then `<repo_path>` would be:

```text
/Users/you/projects
```

## Codex Setup

### Install Agents

To register an agent, add an entry to `~/.codex/config.toml`.

For example:

```toml
[agents."docker-expert"]
description = "Use when a task needs Dockerfile review ...."
config_file = "<repo_path>/codex-config/agents/docker-expert.toml"
```

Repeat this pattern for any other agent file you want to enable from the `agents/` directory.

### Install Skills

The easiest way to install the skills from this repository is to create a symbolic link from this repo's `skills` directory into `~/.agents`.

Expected layout:

```text
~/.agents/
└── skills -> <repo_path>/codex-config/skills
```

Example commands:

```bash
mkdir -p ~/.agents
ln -s <repo_path>/codex-config/skills ~/.agents/skills
```

After that, Codex can load the skills directly from the linked directory.

## Custom Instructions

This repository also includes [CUSTOM_INSTRUCTIONS.md](CUSTOM_INSTRUCTIONS.md), a file that defines custom instructions for personalizing Codex.

These are my own working rules, adapted to the way I prefer to build software. They cover areas such as code style, error handling, tooling, testing, workflow, and documentation standards.

Use this file as the reference for my personal operating preferences when extending or adapting this Codex setup.
