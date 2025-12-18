# Agent OS Project

This project uses **Agent OS** for multi-agent orchestrated development.

## Core Workflow

```bash
/product [name]           # Product planning and roadmap
/spec [name]              # Specification with requirements research
/tasks [spec]             # Break spec into parallelizable task groups
/develop [spec] [range]   # Execute with agents (optional: 1, 2-5, 1.3-1.7)
/status [opts]            # Real-time workflow monitoring
/review [path]            # Profile-aware code review
/commit [opts]            # Fast commit (--cleanup, --review, --push)
```

**Standard Flow:** `/spec` → `/tasks` → `/develop` → `/review` → (→ `/develop` → `/review` →) `/commit`

**Task Range Format:** `[GROUP].[TASK]-[GROUP].[TASK]` (e.g., `1`, `2-5`, `1.3-1.7`, `2.3-4.1`)

## Key Features

### Parallel Execution
- Independent task groups run concurrently
- DAG analysis identifies parallelization opportunities
- Batched execution respects dependencies

### Verification Loops
- Automatic testing after each task completion
- Failed tasks re-implemented until tests pass
- Quality gates at every step

### 22 Specialized Agents
- **Planning**: product-planner, spec-researcher, spec-writer, backend-architect, cloud-architect
- **Implementation**: implementer, frontend-specialist, database-optimizer, deployment-engineer
- **Quality**: test-automator, qa-expert, code-reviewer-pro, implementation-verifier, security-compliance-auditor
- **Support**: devops-incident-responder, documentation-expert, ui-designer, ux-designer
- **Orchestration**: orchestrator, task-list-creator, task-quick-planner

### Dev Log Integration
- Pattern tracking across debugging sessions
- Prevents repeating failed approaches (3+ failures)
- Shared context across all agents in task range
- Use `/log` command for session management

## Project Structure

```
your-project/
├── .claude/
│   ├── agents/          # Profile-specific agents
│   ├── skills/          # Profile-specific skills
│   └── CLAUDE.md        # This file + user instructions
├── agent-os/
│   ├── specs/           # Specifications
│   │   └── YYYY-MM-DD-feature/
│   │       ├── planning/requirements.md
│   │       ├── spec.md
│   │       ├── tasks.md
│   │       └── orchestration.yml
│   ├── product/         # Product planning
│   │   ├── mission.md
│   │   ├── roadmap.md
│   │   └── tech-stack.md
│   └── dev-logs/        # Debugging context
│       └── task-range/
│           ├── session-*.md
│           ├── patterns.md
│           └── summary.md
└── ... (your source code)
```

## Example Workflow

```bash
# 1. Create specification
/spec user-authentication
# → Creates: agent-os/specs/2025-11-14-user-authentication/
#   ├── planning/requirements.md  (requirements research)
#   └── spec.md                   (comprehensive specification)

# 2. Break into task groups
/tasks user-authentication
# → Creates: tasks.md with dependency graph
# Example task groups:
#   Task Group 1: Database Schema (no dependencies)
#   Task Group 2: Backend API (depends on 1)
#   Task Group 3: Frontend Components (depends on 2)
#   Task Group 4: Tests (depends on 2, 3)

# 3. Execute with parallel orchestration
/develop user-authentication           # All tasks
# OR incrementally:
/develop user-authentication 1         # Database only
/develop user-authentication 2-3       # Backend + Frontend
/develop user-authentication 4         # Tests only
# → Analyzes: agent-os/specs/*/user-authentication/tasks.md
# → Generates: orchestration.yml
# → Executes selected task range in parallel batches

# 4. Monitor progress
/status --detailed
# Overall Progress: [████████░░] 8/10 (80%)
# Active Agents:
#   ✓ backend-architect → API endpoints (85%)
#   ⟳ frontend-specialist → Login UI (60%)

# 5. Review and commit
/review
/commit --cleanup --review --push
```

## Command Reference

### Planning Commands
- `/product [name]` - Initialize product planning, mission, roadmap, tech stack
- `/spec [name]` - Create specification with requirements research phase
- `/tasks [spec]` - Break spec into task groups with dependencies

### Execution Commands
- `/develop [spec] [range]` - Orchestrate parallel agent execution with verification loops
  - Range examples: `1` (single group), `2-5` (groups 2-5), `1.3-1.7` (tasks 3-7 in group 1)
- `/status [opts]` - Real-time workflow monitoring (`--detailed`, `--refresh`, `--batch N`, `--agent NAME`)

### Quality Commands
- `/review [path]` - Profile-aware code review with tech stack specific guidelines
- `/commit [opts]` - Fast commit workflow (`--cleanup`, `--review`, `--push`)

### Dev Log Commands (Optional)
- `/log init [range]` - Initialize dev log for task range
- `/log read [range]` - View previous debugging attempts
- `/log patterns [range]` - See failed/successful patterns
- `/log summary [range]` - High-level status

## Best Practices

1. **Always start with `/spec`** - Never implement features without specification
2. **Use `/tasks` for parallelization** - Let DAG analysis identify concurrent work
3. **Monitor with `/status`** - Track multi-agent workflows in real-time
4. **Review before commit** - Run `/review` on important changes
5. **Leverage dev logs** - Check patterns before debugging to avoid repetition

## Learn More

- **Full Documentation**: `~/.claude/plugins/agent-os/README.md`
- **Agent Definitions**: `~/.claude/plugins/agent-os/agents/`
- **Skills**: `~/.claude/plugins/agent-os/skills/`
- **Changelog**: `~/.claude/plugins/agent-os/CHANGELOG.md`

---

**Note:** This section was automatically added by Agent OS installer. Your personal CLAUDE.md instructions (if any) are preserved below.

---

