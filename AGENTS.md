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
            ├── SOURCE.md     (required for online skills)
            ├── LICENSE       (online skills, if the repo has one)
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

## Online skills

An online skill is one taken from GitHub or another website. It goes in the same
`skills/<category>/<skill-name>/` folder, plus a `SOURCE.md`. A skill without a
`SOURCE.md` has no recorded online source.

### Add an online skill

1. Copy only the skill's own folder, not the whole repo.
2. Copy the repo's `LICENSE` into the skill folder if it has one.
3. Create `SOURCE.md` from the template below. Write "unknown" for anything you
   cannot confirm. Do not guess.

### Update an online skill

1. Open the "Check for updates" link in `SOURCE.md` to see what changed.
2. Read "Local changes" so that they are not lost.
3. Replace the skill's files, but keep `SOURCE.md`.
4. Update the version, commit, date and link, then add a row to the update log.
   Never delete old rows.

### SOURCE.md template

```markdown
# Source

- Repo: https://github.com/<owner>/<repo>
- Path in repo: `<path/to/skill>`
- Branch: `<branch>`
- Author: <owner>
- License: <license>
- Version: <version>
- Commit: `<full commit hash>`
- Downloaded: <YYYY-MM-DD>
- Local changes: none

## Check for updates

https://github.com/<owner>/<repo>/compare/<short commit>...<branch>

## Update log

| Date         | Version   | Commit           | Notes          |
| ------------ | --------- | ---------------- | -------------- |
| <YYYY-MM-DD> | <version> | `<short commit>` | First download |
```
