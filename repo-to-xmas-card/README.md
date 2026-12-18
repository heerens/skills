# repo-to-xmas-card

A [Claude Code](https://claude.com/claude-code) skill that turns any git repository into a Christmas card for your team.

![Example card](assets/preview.png)

The card uses your repo's own material:

- **Three real stats.** This year's commits and the number of people who made them, plus one more that Claude picks after looking around the repo: releases shipped, migrations, tests added, translated strings, or whatever your team will recognise.
- **A tree drawn from your product.** Stacked containers for a logistics app, candlestick bars for finance, solar panels for energy. Generic software gets terminal windows (shown above).
- **A rhyming six-line poem** that ends on one of your team's in-jokes.
- **The busiest areas of the year** in the thank-you line.

The look stays the same every time: green, red and gold, string lights, mistletoe, snow, presents. The card is always in English. It only reads your repo; nothing is changed or committed.

## Install

```bash
git clone https://github.com/heerens/skills ~/skills
ln -s ~/skills/repo-to-xmas-card ~/.claude/skills/repo-to-xmas-card
```

Or copy this folder to `~/.claude/skills/repo-to-xmas-card`.

Start a new Claude Code session so the skill is picked up.

## Use

Run it inside any git repository:

```
/repo-to-xmas-card                    # PNG, no signature
/repo-to-xmas-card Sam                # PNG signed "— Sam"
/repo-to-xmas-card pdf Sam Rivera     # PDF
/repo-to-xmas-card html               # standalone HTML file
/repo-to-xmas-card canvas             # claude.ai Design canvas, if that tool is available
```

Both arguments are optional and can come in any order. You can also just ask: "make a Christmas card from this repo".

**Requirements:** git, plus Chrome or Chromium for PNG and PDF. Without a browser you get the HTML file.

## Files

- `SKILL.md`: the instructions Claude follows
- `example-card.html`: the reference card with placeholders, used for png, pdf and html
- `example-card.dc.html`: the same card as a claude.ai Design-canvas artboard
- `assets/preview.png`: the image above

## License

MIT, see [LICENSE](../LICENSE).
