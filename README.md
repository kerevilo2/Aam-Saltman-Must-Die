# Aam Saltman Must Die

*a game i am making with claude cuz i am bored*

**Nine bosses, one founder, and you aim every shot yourself.**

Aam Saltman sold the world the future on a monthly plan. To reach him you have
to shoot your way through his company's products, from The CAPTCHA to The GPU
Cluster.

Between waves you pick upgrades like Series A and Crunch Time, or take one of
his deals: more power now, paid for later. He remembers every deal you sign.

On desktop, the fight breaks out of the game window. You, the enemies and the
boss each get your own window spread across your monitor, and bullets cross the
gaps where you can't see them. When Aam finally shows up, he shatters your
window across the screen.

Then there's everything else: three difficulties, challenge modes, a daily run
everyone plays the same, a secret boss, 40 achievements and skins. You'll also
run into a cookie banner that refuses to be rejected, fake rate limits in the
middle of a fight, and an AI that writes a confident, wrong summary of every
death. Want to quit? Prove you're human first.

And if you're brave enough to turn it on, Aam's RAM attack will take your PC's
real memory.

**Free on Windows and in the browser.**

*Satire. Aam Saltman, GHAT CPT and their products are made up.*

## Two ways to play

- **Multi-window** (desktop app, default): one see-through overlay covers your
  monitor. You, every enemy group and the boss each get their own window
  (`human.exe`, `spambot.exe ×3`, `aam_saltman.exe`). The arena keeps going
  between the windows: bullets fly through the gaps, where you can't see them.
  When Aam Saltman arrives, your window cracks, shatters into shards across the
  desktop, his window slams in, and yours rebuilds.
- **Classic**: the whole game in one 960×640 window (also what the browser
  version uses). Aam's entrance shatters the game window instead.

Switch with the **mode button on the title screen** (next to Difficulty) or in
**Settings → Display**. Settings also has **Monitor**, **Clear desktop on run**
(minimizes other windows when a run starts, Windows only) and **updates**.

## Daily Standup and rerolls

- **Daily** (next to Start run): one seeded run per day, with the same waves and
  card offers for everyone. Your best score of the day is saved.
- **Reroll** on the card pick screen redraws the three cards for tokens (50, then
  double each time in a run).
- Later bosses have more health segments (4 for bosses 7-9, 5 for Aam Saltman),
  each extra one breaking with its own twist.

## Settings

- **Graphics**: Auto (default), High or Low. Auto starts on Low on PCs with 4
  or fewer CPU cores and switches to Low if the game keeps running slowly. Low
  turns off glows, scan lines, stars and bullet trails, cuts particles and
  renders at 1× resolution.
- **Accessibility**: colour-blind bullet palette (Okabe-Ito), bullet outlines,
  reduced motion (no shake, glitches or window shatter), large text,
  crosshair size and colour, and game speed 100 / 85 / 70 % (slower runs earn half tokens).
- **Controls**: rebind move, dash, pulse and pause. Arrow keys always move too.
  You can also replay the first-run tutorial from here.

New players get a short interactive tutorial on their first run (Enter skips it).

## Satire extras

A cookie banner greets you on every launch (good luck rejecting it), the boot
screen has AI-generated tips, the HUD tracks Aam Corp's valuation (it only goes
up), GHAT CPT throttles you with fake rate-limit pop-ups, summarises each lost run
with total confidence, and the Stats page counts the water and power your runs
used. Quitting asks you to prove you are human, and in the desktop app Alt+F4
summons a much harder, timed CAPTCHA (one wrong answer resets it). Force-closing
the game during a run (End task) brings that CAPTCHA back on the next launch.
None of it changes difficulty.

Desktop only, off by default: **Settings → Real RAM attack** (two confirmations)
makes Aam Saltman's RAM attack take nearly all of your PC's physical RAM (all
but 1.5 GB), pushing other programs out to the page file. Every new RAM attack restarts a
60-second hold, so he keeps it for the rest of the fight and gives it back the
moment the fight ends (win, death or quit). It runs in a separate helper process, never fills a
fixed-size page file, and turns off with one click.

## Screen ratio

**Settings → Screen ratio** is **Auto** by default: it detects your monitor's
shape and sizes the arena to match (16:9 screens get a wider arena, 4:3 a taller
one). You can also set 3:2, 16:10, 16:9, 4:3 or 21:9 by hand. Menus keep their
size and stay centered.

## Download

[Releases → latest](../../releases/latest)

- `AamSaltmanMustDie-Setup-vX.Y.Z-win-x64.exe` — installer. Updates itself
  automatically from GitHub Releases (never mid-run: use **Restart & update** on
  the title screen or in Settings).
- `AamSaltmanMustDie-vX.Y.Z-win-x64.zip` — portable. Extract and run
  `Aam Saltman Must Die.exe`. Does not self-update.

The app is unsigned, so Windows SmartScreen may warn on first launch: click
**More info → Run anyway**.

You can also open `index.html` in a browser to play Classic mode.

## Controls

| Input | Action |
|---|---|
| WASD / arrows | Move |
| Mouse | Aim · hold left click to fire |
| Space / Shift | Dash |
| Q / E / right-click | Pulse (when charged) |
| 1 / 2 / 3 | Pick a card · or move left/right and press Enter, Space or Dash · right-click a card to banish it · down + Enter or the Skip button declines all three for +500 score |
| Esc / P | Pause (M quits to menu from pause) |
| F | Fullscreen (Classic) |

Gamepad and touch are supported too.

## Develop

Needs Node 22+.

```bash
npm install
npm start               # run the desktop app
npm test                # headless game tests
npm run test:electron   # drives the real app, saves screenshots to tests/shots/
npm run build:win       # dist/: installer, portable zip, latest.yml, blockmap
```

The whole game is `index.html` (one self-contained file). `electron/` is the
desktop shell: `main.js` (window, IPC), `preload.js` (the only bridge the page
gets, exposed as `window.AAM`), `displays.js` (monitor choice) and `updater.js`
(GitHub Releases updates for the installed build).

### Credits

Icons: [Lucide](https://lucide.dev) (ISC License, portions MIT from Feather).

### Releasing

Bump `version` in `package.json` and push to `main`. GitHub Actions
(`.github/workflows/build.yml`) runs the tests, builds Windows and publishes a
`vX.Y.Z` release with the installer, its `.blockmap`, `latest.yml` and the
portable zip. Those files together are the auto-update feed, so publish them
together and don't rename the installer.
