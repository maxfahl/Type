# Agent OS

Multi-agent task orchestration for Claude Code with parallel execution.

## Quick Start

```bash
# Install in your project
~/.claude/plugins/agent-os/install.sh

# Create specification
/spec feature-name

# Break into tasks
/tasks feature-name

# Execute with parallel agents
/develop feature-name

# Monitor progress
/status

# Review and commit
/review
/commit
```

## Core Workflow

1. **Plan** - `/spec` creates intelligent specifications from requirements research
2. **Break Down** - `/tasks` transforms specs into parallelizable task groups
3. **Execute** - `/develop` orchestrates specialized agents in parallel batches
4. **Verify** - Built-in quality loops test and re-implement until passing
5. **Ship** - `/review` and `/commit` for code quality and version control

## Key Commands

| Command | Purpose |
|---------|---------|
| `/spec [name]` | Create or update specification with requirements gathering |
| `/tasks [name]` | Break spec into task groups with dependencies |
| `/develop [name] [range]` | Execute tasks with parallel orchestration (range: 1, 2-5, 1.3-1.7) |
| `/status [opts]` | Real-time workflow monitoring and progress |
| `/review [path]` | Profile-aware code review |
| `/commit [opts]` | Fast commit workflow with cleanup and push |
| `/product [name]` | Initialize product planning and roadmap |

## Features

- **⚡ Parallel Execution** - Independent tasks run concurrently
- **🔄 Verification Loops** - Automatic testing and re-implementation
- **👥 22 Specialized Agents** - Backend, frontend, testing, infrastructure, etc.
- **📊 Real-time Monitoring** - Live status updates with `/status`
- **🎨 8 Profiles** - Pre-configured for Node.js, Python, Web, Cloud, Mobile, Tauri, Data Science, Content
- **🔍 Dev Log Integration** - Pattern tracking across agent sessions

## Agents

- **Planning**: product-planner, spec-researcher, spec-writer, backend-architect, cloud-architect
- **Implementation**: implementer, frontend-specialist, database-optimizer, deployment-engineer
- **Quality**: test-automator, qa-expert, code-reviewer-pro, implementation-verifier, security-compliance-auditor
- **Support**: devops-incident-responder, documentation-expert, ui-designer, ux-designer
- **Orchestration**: orchestrator, task-list-creator, task-quick-planner

## Profiles

Select during installation:

- **nodejs** - Express, NestJS, testing
- **python** - Django, Flask, FastAPI
- **web** - React, Vue, Svelte, Next.js
- **cloud** - AWS, Azure, GCP, Terraform
- **mobile** - React Native, iOS, Android
- **tauri** - Rust + Web desktop/mobile
- **data-science** - Pandas, Jupyter, ML
- **content-writing** - Technical docs

## Project Structure

```
your-project/
├── .claude/
│   ├── agents/          # Profile-specific agents
│   ├── skills/          # Profile-specific skills
│   └── CLAUDE.md        # Agent OS instructions
├── agent-os/
│   ├── specs/           # Specifications
│   │   └── YYYY-MM-DD-feature/
│   │       ├── spec.md
│   │       ├── tasks.md
│   │       └── orchestration.yml
│   ├── product/         # Product planning
│   └── dev-logs/        # Debugging context
└── ... (your files)
```

## Example

```bash
# 1. Create spec
/spec user-authentication
# → agent-os/specs/2025-11-14-user-authentication/
#   ├── planning/requirements.md
#   └── spec.md

# 2. Break into tasks
/tasks user-authentication
# → tasks.md with dependency graph

# 3. Execute in parallel (all tasks or specific range)
/develop user-authentication        # All task groups
/develop user-authentication 1      # Task Group 1 only
/develop user-authentication 2-3    # Task Groups 2-3
/develop user-authentication 1.3-1.7 # Group 1, Tasks 3-7

# 4. Monitor
/status --detailed
# Overall Progress: [████████░░] 8/10 (80%)
# Active Agents:
#   ✓ backend-architect → API endpoints (85%)
#   ⟳ frontend-specialist → Login UI (60%)

# 5. Ship
/review
/commit --cleanup --push
```

## Requirements

- Claude Code ≥ 1.0.0
- Node.js ≥ 18.0.0 (for installer)

## Documentation

- Full README: `~/.claude/plugins/agent-os/README.md`
- Changelog: `~/.claude/plugins/agent-os/CHANGELOG.md`
- Docs: `~/.claude/plugins/agent-os/docs/`

## License

MIT © Max Fahl
