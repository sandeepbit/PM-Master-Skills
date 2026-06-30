# PM Master Skills

A reorganized version of the [PM Skills Marketplace](https://github.com/phuryn/pm-skills) by Paweł Huryn,
grouped under master categories for easier browsing.

## Structure

```
PM Master Skills/
├── Product Strategy/        (12 skills)
├── Product Discovery/       (13 skills)
├── Execution/                (16 skills)
├── Market Research/          (7 skills)
├── Data Analytics/           (3 skills)
├── Go-to-Market/             (6 skills)
├── Marketing Growth/         (5 skills)
├── Toolkit/                  (4 skills)
└── AI Shipping/              (2 skills)
```

Each skill is a folder containing a `SKILL.md` file with the original instructions, unchanged.

## How to use this

### Option A — Claude Code / Codex (any AI assistant with skill support)
Copy the folder for each skill into your assistant's skills directory, e.g.:
```
cp -r "PM Master Skills/Product Strategy/swot-analysis" .claude/skills/
```

### Option B — Upload as a GitHub repo
1. Create a new repo on GitHub (e.g. `pm-master-skills`).
2. Drag and drop this whole folder onto the GitHub web upload page.
3. Commit.

Note: this restructured version does **not** include the `/slash-commands` or plugin
marketplace metadata from the original repo — only the raw skill content, organized
by category. If you want the commands and one-line plugin install too, use the
original repo directly: https://github.com/phuryn/pm-skills

## Credit
All skill content originates from the PM Skills Marketplace by Paweł Huryn
(The Product Compass Newsletter), MIT licensed.
