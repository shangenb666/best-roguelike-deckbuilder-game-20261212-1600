# best-roguelike-deckbuilder-game-20261212-1600

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) [![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/shangenb666/best-roguelike-deckbuilder-game-20261212-1600/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) [![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/shangenb666/best-roguelike-deckbuilder-game-20261212-1600/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

## Emberfall Deck — a roguelike deckbuilder

Climb nine floors of branching rooms as the Ember Knight. Every battle is a
turn-based card fight: **3 Energy**, **draw 5**, a visible **deck** with
draw / discard / exhaust piles, and enemies whose **intents** (⚔ attack with
exact damage, ⛨ block, ✦ buff, ☠ hex) are telegraphed above their heads so
every turn is a planning puzzle. The **map** always ends at the Ashen King —
kill him to win the run, fall and the ash takes you.

### What's inside

- **31 distinct cards** across starter / common / uncommon / rare, every one
  upgradeable (`+` versions with stronger numbers): multi-hit, AoE, poison,
  burn, vulnerable, weak, strength/dexterity/thorns powers, energy tricks,
  exhaust synergies, execute, poison-multiplying Catalyst, self-harm
  Offering, 0-cost Kindling, AoE-weak Ash Veil, triple-hit Ember Frenzy,
  Brand of Cinders, and the rare heal-and-draw Phoenix Rekindle…
- **10 enemy types** (Ash Cultist, Cinder Slime, Ember Imp, Soot Hound, Gate
  Warden, Hex Witch, Crag Brute, Smoke Wraith, Pyre Revenant) plus **The
  Ashen King** boss, each with its own telegraphed move cycle, HP bar and
  status badges. The Revenant mixes attacks, hexes, block and buffs.
- **Branching node map**: 8 floors of battle / elite / rest / shop / event
  rooms with dashed routes, reachable rooms glowing, boss on top.
- **Ascension difficulty**: pick A0 Ember, A1 Ashen (foes +15% HP, less
  starting gold) or A2 Inferno (foes +30% HP and +1 Strength, 65 Max HP,
  +25% gold) on the title screen, or cycle with `A`.
- **Drafting**: after each victory pick **1 of 3** cards (or skip to stay
  lean); elites also drop one of **10 relics** (Ember Heart, Whetstone, War
  Lantern, Blood Vial, Coin Purse, Swift Boots, Thorn Mail, Golden Idol,
  Cinder Crown, Ashen Hourglass).
- **Shop** (buy cards/relics, pay to remove a card), **campfire** (heal 30%
  or upgrade a card), and **4 events** with real trade-offs — including the
  Pyre Revenant's cold pyre, which trades a starter card for Brand of Cinders.
- **Statuses**: Block, Vulnerable (+50% taken), Weak (−25% dealt, both
  directions), Poison and Burn ticking down each enemy phase, Strength,
  Dexterity and Thorns.
- **Run history & stats**: finished runs are remembered (localStorage, last
  8) and shown on the title and end screens with kills, deck size, relics,
  ascension tier; the end screen also totals cards played, damage dealt and
  taken, biggest hit and turns. The deck view (`D`) shows live run stats.
- **Controls**: mouse (click a card, click a foe) and keyboard
  (`1`–`9` play, `←`/`→` + `Enter` aim, `E` end turn, `D` deck view,
  `A` cycle ascension on the title screen).
- **Presentation**: gradient ember scenes, card frames with cost gems and
  rarity borders, HP bars, intent bubbles, floating damage numbers, and
  procedural WebAudio sound effects — zero audio/image/font files.

### Play / build

The game is one static file, `game/index.html`, with no build step and no
network requests — open it in desktop Chrome, or serve it:

```sh
node serve.ts        # http://localhost:8080  (--port N to change)
```

Hand-in (copies `game/` + `screenshots/` to `/output`, writes `dossier.json`
via the vendored make.fun library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Deterministic screenshot staging is built in: `?shot=title|combat|map|reward&seed=N`.

### Layout

| Path | What |
| --- | --- |
| `game/index.html` | The whole game (inline CSS + JS, offline) |
| `main.ts` | Copies game + screenshots to `/output`, writes the dossier |
| `serve.ts` | Tiny static preview server for `game/` (GET/HEAD, `--port`) |
| `vendor/makefun-game.ts` | Kit library, unchanged |
| `screenshots/` | 4 real renders: combat (hand/energy/intents), map, reward draft, title |
| `LICENSE` | MIT |

### Dossier

- Genre: roguelike deckbuilder (Slay-the-Spire-shaped, original cards/foes/art)
- Run structure: 8 branching floors + boss floor; permadeath; seeded RNG;
  3 ascension tiers; persistent run history
- Systems: energy/hand/piles, intents, 7 statuses, drafting, relics, shop,
  rest/upgrade, events, win/lose screens with run stats
- Tech: single-file HTML/CSS/JS, WebAudio SFX, localStorage run history,
  no dependencies, no network
- Screenshots: real headless-Chromium renders of `?shot=` scenes, unedited

### Design notes

Emberfall Deck is built around one promise: every enemy turn is
readable before it happens. Intents are never hidden and never lie —
an attack intent shows the exact number that will hit your block,
a buff intent shows the strength it will gain, and a hex intent
shows the status it will apply. That turns each combat turn into a
small planning puzzle: spend energy on damage, on block, or on
setup, knowing precisely what each choice costs.

The card pool is deliberately small enough to learn in one run.
31 cards means a draft choice is a real decision, not a lottery:
every card you add dilutes the starters you still carry, and the
shop's card-removal service exists because a lean 14-card deck
beats a bloated 24-card one against the Ashen King. Upgrades are
numbers, not new rules, so a campfire choice stays legible —
heal now, or make one known card stronger forever.

Thorns is the newest system and the clearest example of the
design rule that every status must change a decision. Brand of
Cinders and the Cinder Crown do not just deal damage back; they
make multi-hit enemies — the Soot Hound, the Pyre Revenant —
punish themselves for their own intent pattern, so a defensive
deck can win by being attacked. Weak and Vulnerable work the
same way: they are priced in exact percentages so the player can
do the arithmetic the intent bubble invites.

Ascension tiers exist because a roguelike run should be losable
on purpose. A0 teaches the loop, A1 (Ashen) taxes your gold and
thickens every enemy, and A2 (Inferno) starts you at 65 HP
against stronger foes for a richer payout. The tier is chosen on
the title screen and shown in the top bar all run, so a screenshot
always says which game was being played.

Run history closes the loop. The last eight finished runs —
tier, floor reached, cards drafted, biggest hit — persist in
localStorage and show on the title and end screens, because the
genre's real progression is the player's memory of what killed
them last time. Permadeath stays; the record of it stays too.
