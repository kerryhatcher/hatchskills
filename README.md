# hatchskills

A collection of [Agent Skills](https://agentskills.io/) for coding agents.

## Install

```bash
npx skills add kwhatcher/hatchskills
```

### Install specific skills

```bash
npx skills add kwhatcher/hatchskills --skill skill-name
```

### Install globally (available in all projects)

```bash
npx skills add kwhatcher/hatchskills -g
```

### Install to a specific agent

```bash
npx skills add kwhatcher/hatchskills -a claude-code
```

## Skills

| Skill | Description |
| ----- | ----------- |
| [social-post-review](skills/social-post-review/) | Multi-agent review team for social media posts. Dispatches parallel specialist agents for fact-checking, legal compliance, voice/tone, AI-detection avoidance, and strategic messaging. |
| [social-post-create](skills/social-post-create/) | Create social media post series from topics and source material. Researches sources, plans the series arc, writes posts matching campaign voice, and self-reviews before delivery. |

## Creating a new skill

Each skill lives in its own directory under `skills/`:

```
skills/
└── my-skill/
    ├── SKILL.md          # Required: metadata + instructions
    ├── scripts/          # Optional: executable code
    ├── references/       # Optional: documentation
    └── assets/           # Optional: templates, resources
```

The `SKILL.md` file requires YAML frontmatter with `name` and `description`:

```markdown
---
name: my-skill
description: What this skill does and when to use it.
---

# My Skill

Instructions for the agent...
```

See the [Agent Skills specification](https://agentskills.io/specification) for the full format.

## License

MIT
