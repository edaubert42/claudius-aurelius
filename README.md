# claudius-aurelius

Stoic discipline for [Claude Code](https://claude.com/claude-code): say less, prove more, stay humble, own your mistakes.

> *"If anyone can refute me, show me I'm making a mistake, I'll gladly change. It's the truth I'm after."*
> Marcus Aurelius, *Meditations* VI.21

| Stoic virtue | Skill | What it does |
|---|---|---|
| Speak plainly | [`/no-blabla`](skills/no-blabla/SKILL.md) | Cuts every text on a branch (PR description, comments, commit, ticket) to its shortest honest form |
| Don't fool yourself | [`/no-tauto`](skills/no-tauto/SKILL.md) | Finds tests that pass whatever the code does, and fixes them |
| Stay humble | [`/newbie`](skills/newbie/SKILL.md) | Explains a concept from zero, in your language, with ASCII drawings |
| Correct yourself | [`/errare-humanum-est`](skills/errare-humanum-est/SKILL.md) | Fixes every mistake of the session at its source, so it cannot happen again |

## Install

In Claude Code:

```
/plugin install claudius-aurelius --marketplace edaubert42/claudius-aurelius
```

Older Claude Code: `/plugin marketplace add edaubert42/claudius-aurelius`, then `/plugin install claudius-aurelius@claudius-aurelius`.

Or as plain skills, one symlink each, so a `git pull` updates them:

```bash
git clone https://github.com/edaubert42/claudius-aurelius.git
for s in claudius-aurelius/skills/*/; do ln -s "$PWD/$s" ~/.claude/skills/; done
```
