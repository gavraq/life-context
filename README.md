# Life Context (UFC)

Universal File Context system for Gavin's Personal AI Infrastructure. Provides complete system awareness to all AI agents.

## Overview

The Life Context repository contains the UFC (Universal File Context) system - a curated set of markdown files that give AI agents complete understanding of:
- Personal identity, values, and challenges
- Current goals and GTD horizons
- Active projects and initiatives
- Available tools and integrations
- Agent definitions and capabilities

## Structure

```
.claude/
├── context/                    # Always-loaded context (full system awareness)
│   ├── profile/               # Personal identity and goals
│   │   ├── core-identity.md   # Values, background, challenges
│   │   └── goals-objectives.md # GTD horizons, priorities
│   ├── active-projects/       # All current initiatives
│   │   ├── ai-coding-projects.md
│   │   ├── job-search.md
│   │   ├── finances-context.md
│   │   ├── health-context.md
│   │   ├── cv-website-development.md
│   │   ├── location-tracking-context.md
│   │   ├── daily-journal-context.md
│   │   └── gtd-task-management.md
│   └── tools/                 # Complete tools + agents portfolio
│       ├── CLAUDE.md          # Sub-agent portfolio
│       ├── gmail-mcp-context.md
│       ├── freeagent-api-context.md
│       ├── linkedin-api-context.md
│       ├── parkrun-api-context.md
│       └── location-integration-context.md
├── agents/                     # Full agent definitions (conditional loading)
│   ├── personal-consultant.md
│   ├── email-management-agent.md
│   ├── freeagent-invoice-agent.md
│   ├── job-search-agent.md
│   ├── health-agent.md
│   ├── location-agent.md
│   ├── interactive-cv-website-agent.md
│   ├── knowledge-manager-agent.md
│   └── daily-brief-agent.md
└── commands/                   # Simple repeatable tasks
    ├── daily-brief.md
    └── daily-note.md
```

## Usage

### On Mac (Development)

The life-context repository is the source of truth:

```bash
cd ~/projects/life/life-context

# Make changes to UFC context
vim .claude/context/profile/goals-objectives.md

# Commit changes
git add .
git commit -m "Update: [description]"
git push origin main
```

### On Pi (Agent Server)

The life-context is synced from Mac → Pi via Git:

```bash
# On Pi: Clone repository
cd ~/
git clone https://github.com/gavraq/life-context.git

# Set up automated sync (every 15 minutes)
crontab -e
# Add: */15 * * * * cd ~/life-context && git pull origin main

# Docker mount configuration
# In claude-agent-server/docker-compose.yml:
volumes:
  - /home/pi/life-context/.claude/context:/ufc:ro
  - /home/pi/life-context/.claude:/claude-config:ro
```

### Agent Integration

Agents load UFC context on startup:

```typescript
// In claude-agent-server: src/ufc-loader.ts
export function loadUFCContext(): UFCContext {
  const context: UFCContext = {
    profile: {
      coreIdentity: readFile('/ufc/profile/core-identity.md'),
      goalsObjectives: readFile('/ufc/profile/goals-objectives.md')
    },
    activeProjects: loadDirectory('/ufc/active-projects/'),
    tools: loadDirectory('/ufc/tools/')
  };
  return context;
}
```

## Context Loading Protocol

### Always Load (Full System Awareness)
Load ALL of `.claude/context/` for complete understanding:
- Profile context (core identity, goals)
- Active projects (all 8 initiatives)
- Tools context (complete portfolio)

Total size: ~2 MB, loads in <1 second

### Conditional Load (Detailed Implementation)
Only load when specific queries require it:
- Agent definitions (`.claude/agents/`)
- Command implementations (`.claude/commands/`)

## Sync Strategy

### Git Sync (Mac → Pi)

**Mac (Push):**
- Manual: `git push` after changes
- Automated: Cron job every 30 minutes (optional)

**Pi (Pull):**
- Automated: Cron job every 15 minutes
- Manual: SSH to Pi and `git pull`

**Why Git Sync:**
- Small files (~2 MB total)
- Infrequent changes (few times per day)
- Version control for context changes
- Fast sync (<5 seconds)

## Context Efficiency

The UFC system provides **70% context efficiency**:
- Summary files in `context/` always loaded (~2 MB)
- Detailed implementation files conditionally loaded (as needed)
- Prevents redundant context loading
- Maintains complete system intelligence

## Repository

- **GitHub**: https://github.com/gavraq/life-context
- **Part of**: Personal AI Infrastructure
- **Related Repos**:
  - claude-agent-server (consumes this context)
  - health-service (referenced in context)

## Maintenance

### Adding New Context

1. Add summary to `.claude/context/` (always loaded)
2. Add detailed docs to project repo (conditional)
3. Update CLAUDE.md if agent-related
4. Commit and push

### Updating Goals

```bash
# Update goals
vim .claude/context/profile/goals-objectives.md

# Commit
git add .
git commit -m "Update: Q4 2025 goals"
git push

# Pi will auto-sync within 15 minutes
```

### Adding New Projects

```bash
# Add project summary
vim .claude/context/active-projects/new-project.md

# Commit
git add .
git commit -m "Add: New project context"
git push
```

## Documentation

- UFC protocol: See [.claude/context/](/.claude/context/)
- Agent standards: See [.claude/agents/](/.claude/agents/)
- Commands: See [.claude/commands/](/.claude/commands/)

---

**Version**: 1.0
**Last Updated**: 2025-10-30
**Status**: Production Ready
