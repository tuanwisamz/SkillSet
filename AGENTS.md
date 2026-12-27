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
            ├── SKILL.md      (required, instructions for the AI)
            ├── README.md     (required, explains the skill to people)
            ├── SOURCE.md     (required for online skills)
            ├── LICENSE       (online skills, if the repo has one)
            ├── references/   (optional)
            ├── scripts/      (optional)
            └── assets/       (optional)
```

## Rules for adding a skill

- Save every skill to `skills/<category>/<skill-name>/SKILL.md`.
- Give every skill a `README.md` so that people understand what it does.
- Use lowercase names with hyphens, for example `skills/writing/blog-post/SKILL.md`.
- Reuse a category that fits before creating a new one.
- Do not create empty categories.
- Add `references/`, `scripts/` or `assets/` only when the skill needs them.

## README.md for each skill

- **Own skills:** write a short guide in plain language, about one screen long,
  using the template below. Describe only what `SKILL.md` really does, and update
  the guide when `SKILL.md` changes.
- **Online skills:** copy the author's `README.md` from the same commit as the
  skill. Do not edit it. Some of its pictures and links only work on GitHub.

```markdown
# <skill-name>

<What it does, in one or two sentences.>

## When to use it

## How to ask

## What it does

## What you get

## Good to know
```

## Online skills

An online skill is one taken from GitHub or another website. It goes in the same
`skills/<category>/<skill-name>/` folder, plus a `SOURCE.md`. A skill without a
`SOURCE.md` has no recorded online source.

### Add an online skill

1. Copy only the skill's own folder, not the whole repo.
2. Copy the author's `README.md` into the skill folder, and the `LICENSE` if the
   repo has one.
3. Create `SOURCE.md` from the template below. Write "unknown" for anything you
   cannot confirm. Do not guess.

### Update an online skill

1. Open the "Check for updates" link in `SOURCE.md` to see what changed.
2. Read "Local changes" so that they are not lost.
3. Replace the skill's files, including `README.md`, but keep `SOURCE.md`.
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
