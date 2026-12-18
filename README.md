# skills

[Claude Code](https://claude.com/claude-code) skills, one per folder.

| Skill | What it does |
|---|---|
| [repo-to-xmas-card](repo-to-xmas-card/) | Turns any git repository into a Christmas card for your team: real stats, a tree drawn from your product, a rhyming poem with your in-joke. |

## Install a skill

Clone once, then link the skills you want into `~/.claude/skills/`:

```bash
git clone https://github.com/heerens/skills ~/skills
ln -s ~/skills/repo-to-xmas-card ~/.claude/skills/repo-to-xmas-card
```

Or copy a single folder instead of linking it. Start a new Claude Code session so the skill is picked up; `git pull` in the clone updates linked skills.

## License

MIT
