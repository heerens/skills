---
name: repo-to-xmas-card
description: Turn the current git repository into a Christmas greeting card for the team — real stats from the git log, the product's domain drawn as the Christmas tree, a funny poem with the team's in-joke. Use on "/repo-to-xmas-card", "make a xmas card from this repo", "Weihnachtskarte fürs Team", "holiday picture for my team based on the repo".
argument-hint: "[name] [png|pdf|html|canvas]"
---

# Repo → Christmas card

A one-image greeting card (1200×800) whose picture, numbers and jokes all come from the repo. **Read-only on the repo**: never change, commit or push anything there — work only in the scratchpad (or a temp folder).

**Arguments:** `$ARGUMENTS` — both optional, in any order:
- **format**: a word `png`, `pdf`, `html` or `canvas` (also accepted as `format=<x>` or `--format <x>`). Default **`png`**.
- **name**: everything else is the signature, e.g. `/repo-to-xmas-card Sam` or `/repo-to-xmas-card pdf Sam Rivera`. Signed `— <name>`. **No name given → no signature line at all** (remove the element, no placeholder).

## 1. Explore the repo (read-only)

Get to know the repo the way a new teammate would, then choose. No fixed checklist: every repo has different things worth celebrating.

**Start with the basics** (git only, quick):
- the main branch (`git symbolic-ref refs/remotes/origin/HEAD`, else whichever of main/master/dev exists, else the current branch)
- the period: this calendar year; if that has very few commits (e.g. early January), the last 12 months
- commits in the period, and people: distinct author emails without bots. A count only, never names on the card
- what changed most: commit-message scopes or prefixes if the team uses them, else the busiest folders (`git log --name-only`)

**Then look around** for what makes this repo *this* repo: skim the README and any agent/contributor docs (CLAUDE.md, AGENTS.md, CONTRIBUTING.md), the top-level layout, the build and config files, the CI setup, the commit messages. Find:
- the product's name and what it does — the domain
- **one characterful third stat** the team will recognise and smile at. Whatever the repo actually has, for example: the latest database migration number, releases shipped, a version jump, tests added, languages or services in the monorepo, translated strings, API endpoints, a "fix" vs "feat" ratio, the oldest file still untouched. Pick one that is true, countable with a command, and specific to them — not a generic metric when a better one exists
- **one in-joke** for the poem's punchline: a ritual command, a guard line, a counter they watch, a recurring phrase in the commits or docs

Keep the exploration short — a handful of commands, not an audit.

Edge cases: not a git repo → say so and stop. A shallow clone (`git rev-parse --is-shallow-repository`) → say in the hand-over that the numbers are partial, never guess. A brand-new or tiny repo → use what is there ("1 commit, 1 brave person" is a fine stat). No README or a pure library → the language and stack are the domain. Real numbers only, never invented or rounded up.

The card is **always in English**, whatever the repo's language (1,234, not 1.234). Product name: README title, the package/manifest name, else the repo folder name.

## 2. Pick the motif

The domain becomes the tree. Examples:
- generic software (the examples): tiers of little terminal windows with code lines, a glowing gold star, a server box as the trunk
- energy: solar-panel rows, a wind turbine as the star · logistics: stacked containers, a crane as the star · finance: candlestick bars · health: pill blisters · games: a pixel tree · a library: its own logo or core type stacked into tiers

Then decorate it the same way every time:
- ornaments in red, gold and cream along the tiers; a white snow cap on top of every tier
- a pile of 4–5 presents (red, gold, cream, ribbons, bows) with snow on their lids
- twinkling string lights hanging in three swags across the top; a mistletoe sprig with a red bow in each top corner
- plenty of **static** snow (it's a picture to send): ~150 round flakes in several sizes scattered over the whole card plus ~20 six-armed crystal snowflakes at random angles — none animated
- the ground: an SVG of two layered rolling snow hills (pale blue `#CFE3EE` behind, white `#F4F9FC` in front, dipping lower under the text column), and a bumpy snow drift drawn **in front of** the presents (last element of the tree SVG) so their bottoms sink into the snow. No ellipse mounds — they show seams. Check by calculation that nothing floats above the ground.

## 3. Build it

Two finished reference cards sit next to this file, with `[PLACEHOLDER]` content: reuse their structure and swap in the repo's real values (replace every `[…]`; none may survive).
- `example-card.html` — standalone page, the source for `png`, `pdf` and `html`
- `example-card.dc.html` — the same card as a Design-canvas artboard, for `canvas`

**What to keep and what to redo:** the examples are the *generic software* variant. Keep only the frame: palette, fonts, layout, string lights, mistletoe, snow, ground, presents, the stat-tile and poem boxes. Everything else comes from this repo: **redraw the tree** for its domain (terminal windows are only the fallback when nothing more specific fits), **write a new poem** from scratch (don't reuse the example's lines), and fill in the repo's own name, stats, areas and in-joke. On a slow year (few commits) the card still works: celebrate what is there, never pad the numbers.

Write the card to the session's scratchpad (else a temp dir), never into the repo. By format:
- **`html`**: `xmas-card.html`, self-contained (fonts via the Google Fonts link, no scripts). Done.
- **`png`** (default): write `xmas-card.html`, then render it with headless Chrome/Chromium at 2× — `"<chrome>" --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=2 --window-size=1200,800 --virtual-time-budget=4000 --screenshot=<abs>/xmas-card.png file://<abs>/xmas-card.html` (`<chrome>`: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` on macOS, else `google-chrome`/`chromium` on PATH; or Playwright's screenshot). Keep the html next to it.
- **`pdf`**: as png but `--print-to-pdf=<abs>/xmas-card.pdf --no-pdf-header-footer` (the page carries `@page{size:1200px 800px;margin:0}`).
- **`canvas`**: needs a Design-canvas artifact tool (claude.ai artifacts: `guide` with intent `design`, then `create_from_type`); follow its instructions, one artboard `Main.dc.html`, 1200×800 fixed. Without that tool, say so and fall back to `png`.

For png/pdf, **look at the rendered image** (Read the PNG; for pdf render a png too) and fix what's off — text overlapping, something hidden behind the snow ground, presents floating — before handing over. No browser available: deliver the html and say the image couldn't be rendered.

Layout:
- background deep Christmas green `#0E3B2C`; accents red `#E63946`, gold `#F5C542`, cream `#FFF6D6`; tiles `#15553D`, dark boxes `#0A2A1F`, body text `#DCEFE2`. Classic Christmas colours, not the product's brand
- left: the tree as inline SVG (~500×700), `role="img"` + English `aria-label`
- right column, top to bottom: headline "Merry Christmas!" in Alfa Slab One ~70px, cream with "Christmas!" in red; one thank-you line (~22px) naming the busiest areas in plain words; three **compact** stat tiles (number ~24px Space Grotesk, label ~13px): commits, people, and the third stat you chose; the 6-line rhyming poem (see below) in a dark box (italic Inter ~17px), line 6 in gold mono; the signature (only when a name was given)
- two small pills on the snow, bottom right — placed after the ground SVG in the markup so the snow doesn't hide them: product name (red) and `Release <YYYY>` (gold) — no `·` separators anywhere
- fonts via one Google Fonts link: Alfa Slab One, Space Grotesk, Inter, JetBrains Mono
- motion only on the tree's star (a soft glow or spin) and the string lights' twinkle, both off under `prefers-reduced-motion`; no gradient washes, no emoji, text contrast ≥ 4.5:1 (large text ≥ 3:1)

### The poem — it must rhyme, every line

Six lines as three rhyming couplets, **AA BB CC**: line 1 rhymes with 2, 3 with 4, 5 with 6. About 8 syllables a line, a steady da-DUM beat, funny rather than sentimental. Lines 1–2 the domain, 3–4 a real stat, 5–6 the wind-down to the holidays, and **line 6 is the in-joke punchline** — the line most often broken, so build it first:
- the rhyme sits on the **last spoken word**. An identifier, version or command (`v2.0.0`, `git push`, `--force`) only ends line 6 if it reads aloud as a rhyme ("version eleven" / "heaven" works); otherwise put the token mid-line and end on a plain word
- write line 6 first, then line 5 to rhyme with it ("tree / me", "rest / test", "night / green CI's light")
- true rhymes only: matching stressed vowel *and* ending sound (shine/time is the loosest allowed; door/more, tree/me are right; "dev / release" is not a rhyme)

Before rendering, write the six end words out in your reasoning as pairs (`shine–time`, `door–more`, `tree–me`) and say each pair aloud; any pair that doesn't rhyme → rewrite that couplet. Don't hand over a card whose poem fails this check.

Generate the repetitive SVG (tiers, ornaments, lights, snowflakes, sparkles) with a small Python script rather than by hand, and check the right column's summed height fits in 800px.

## 4. Hand over

Short reply: the file's absolute path (send it to the user if a file-sending tool exists) or, for canvas, the link and "Share › Export → PNG"; what's on the card (motif, the three real numbers, the poem); then 4–5 alternative concepts in one line each (fake release notes, advent calendar of the year's highlights, merge-graph-as-tree, one present per busiest module, …). Build first; never ask before building.
