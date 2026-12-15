# claude-skills

My [Claude Code](https://claude.com/claude-code) skills.

```
skills/
├── errare-humanum-est/   fix every session mistake at its source, log it in a ledger
├── newbie/               explain a concept from zero, in your language, with ASCII drawings
├── no-blabla/            cut every text on a branch to its shortest honest form
└── no-tauto/             find tests that pass whatever the code does
```

## Install

```bash
git clone https://github.com/edaubert42/claude-skills.git
ln -s "$PWD/claude-skills/skills/newbie" ~/.claude/skills/newbie
```

One symlink per skill, so a `git pull` updates them.
