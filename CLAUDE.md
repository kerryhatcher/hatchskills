# hatchskills

Agent Skills repository following the [Agent Skills specification](https://agentskills.io/specification).

## Structure

- `skills/` - Each subdirectory is a skill with a `SKILL.md` file
- `template/` - Reference template for creating new skills

## Skill format

Every skill must have a `SKILL.md` with YAML frontmatter containing `name` and `description`.
The `name` field must match the parent directory name (lowercase, hyphens only).

## Adding a new skill

1. Create a directory under `skills/` matching the skill name
2. Add a `SKILL.md` with frontmatter and instructions
3. Optionally add `scripts/`, `references/`, or `assets/` directories
4. Update the skills table in `README.md`
