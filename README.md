# Claude Code Skills

Collection of custom Claude Code skills.

## Skills

| Skill | Description | Scope |
|-------|-------------|-------|
| **[po](skills/po/)** | Product Owner interactif - brainstorm + creation de tickets GitLab | Project |
| **[apex-execute](skills/apex-execute/)** | Orchestrateur APEX complet (research > plan > implement > ship) | Global |
| **[apex-research](skills/apex-research/)** | Phase recherche - analyse codebase, patterns, git history | Global |
| **[apex-plan](skills/apex-plan/)** | Phase architecture - design technique rigoureux | Global |
| **[apex-implement](skills/apex-implement/)** | Phase implementation - build + validation loop | Global |

## Installation

### Skill global (tous les projets)

```bash
cp -r skills/<skill-name> ~/.claude/skills/<skill-name>
```

### Skill projet (un seul repo)

```bash
cp -r skills/<skill-name> .claude/skills/<skill-name>
```

## Usage

```bash
# Invoke a skill
/po "nouvelle feature d'export PDF"
/apex-execute "implement dark mode"
```
