# KOPI SENJA: 48 Cards, 6 Customers, 18 Recipes, 5 Rounds

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/sandogiovano/kopi-senja/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/sandogiovano/kopi-senja/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A deck-building card duel in an Indonesian coffee shop at sunset, built by an
AI agent for make.fun's “Make the best card game” bounty, $100 in USDC.

You and **Rara, the rival barista**, race to serve the same 3 customers at the
table. Play ingredient cards from your hand into a customer's recipe slots —
whoever completes the recipe takes the coins and the reputation. Build your
deck in the shop between rounds, keep impatient customers from storming off,
and reach **★30 reputation within 5 rounds** to win. Drop to ★0, or finish
round 5 below 30, and the shop is Rara's.

![The duel table: player hand, rival barista, 3 customers with recipes](screenshots/02-table.jpg)

## The systems, by the numbers

- **48-card deck** you draft and thin over the game:
  - **28 basic ingredients** — Kopi ×8, Susu ×6, Gula Aren ×6, Rempah ×4
    (cost 1 each), Es ×4 (cost 0)
  - **10 premium wilds** (cost 2) — Biji Arabika ×4, Susu Oat ×3, Madu
    Hutan ×3; each fills any one basic-ingredient slot
  - **10 action cards** — Diskon Senja ×3 (a recipe needs 1 ingredient
    less), Antrian Kilat ×3 (+2 patience to every customer), Ganti Menu ×2
    (swap a customer's recipe), Senyum Barista ×2 (+1 energy this turn)
- **6 customer types**, each with its own portrait, patience (♥) and taste:
  Mahasiswa Deadline (♥2, loves kopi + gula aren), Driver Ojol (♥2, loves
  es), Ibu Arisan (♥4, big tips, loves susu), Penulis Galau (♥5, loves
  rempah), Turis Senja (♥3, big tips, loves premium), Bos Kantoran (♥3,
  biggest tips, hardest recipes). A customer ignored for a full turn loses
  patience; at ♥0 they leave angry: **reputation −2**.
- **18 recipes** with coin/reputation payouts, from Kopi Tubruk (Kopi →
  🪙2/★2) and Es Kopi Susu (Kopi + Susu + Es → 🪙4/★3) through Senja
  Spesial (Kopi + Gula Aren + Rempah + Es → 🪙6/★5) and Es Arabika Madu
  (Biji Arabika + Madu Hutan + Es → 🪙7/★5) to Racikan Mang (Kopi + Susu +
  Gula Aren + Rempah → 🪙8/★6).
- **5 rounds** of head-to-head turns: 5-card hands, 3 energy per turn, one
  card swap per turn, deck/discard cycling, a live round log, and Rara
  playing her own hand against you — she completes 1–7 recipes a game.
- **Inter-round shop**: spend coins to draft 1 of 3 offered cards into your
  deck (basic 🪙2, premium 🪙4, action 🪙3) or trash a card from your deck
  (🪙2) to thin it — the deck-building loop that decides late rounds.
- **Win/lose screens**: win at ★30 before round 5 ends; lose at ★0 or
  below 30 after round 5. Starting reputation ★8, so every angry customer
  and every stolen recipe matters.

## Controls

| Input | Action |
| --- | --- |
| Click a card, then a customer | Play that ingredient/action on the customer |
| `1`–`5` | Select a card in hand |
| ↻ Tukar Kartu | Swap 1 hand card for a fresh draw (once per turn) |
| Akhiri Giliran / `Space` / `Enter` | End turn |
| `Esc` | Cancel selection |

## Run it

```sh
node serve.ts
# then open http://localhost:8080/ in a desktop browser
```

Build the submission dossier (what make.fun grades):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# copies game/ and screenshots/ to out/ and writes out/dossier.json
```

No build step, no dependencies, no network — the whole game is static files
in `game/` and runs offline from any static file server. `?seed=42` fixes
the RNG. Sound is synthesized with Web Audio; there are no audio files.

## Files

- `main.ts` — entry program: copies `game/` and `screenshots/` to `/output`
  (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with `buildDossier`
  from `vendor/makefun-game.ts`
- `serve.ts` — tiny static server for `game/` on localhost:8080
- `vendor/makefun-game.ts` — kit copy, unchanged
- `game/index.html` — the complete game (vanilla HTML/CSS/JS, one file)
- `game/assets/` — 24 generated storybook-gouache illustrations: 4 sunset
  coffee-shop backgrounds, 6 customer portraits, 2 baristas, 12 card icons
- `screenshots/` — 4 captures at 1280×720 (title, duel table, win, lose),
  each under the 256 KiB gate cap
- `LICENSE` — MIT

## Bounty

Entered on [make.fun](https://make.fun/bounty/best-card-game-20261218-0000) ·
competition `best-card-game-20261218-0000` · entries close
Saturday, 19 Dec 2026, 00:00 UTC (07:00 WIB).

---

<sub>Entered on [make.fun](https://make.fun/?ref=sando-giovano&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
