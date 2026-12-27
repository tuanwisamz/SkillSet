# AGENTS.md

This folder stores AI skills, grouped by category.

## Folder structure

```
SkillSet/
├── README.md
├── AGENTS.md
└── skills/
    └── <category>/
        └── <skill-name>/
            ├── SKILL.md      (required)
            ├── references/   (optional)
            ├── scripts/      (optional)
            └── assets/       (optional)
```

## Rules for adding a skill

- Save every skill to `skills/<category>/<skill-name>/SKILL.md`.
- Use lowercase names with hyphens, for example `skills/writing/blog-post/SKILL.md`.
- Reuse a category that fits before creating a new one.
- Do not create empty categories.
- Add `references/`, `scripts/` or `assets/` only when the skill needs them.
