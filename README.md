# Card Clash – the referee for your real football cards

A home app for playing Panini Adrenalyn-style football card battles **with your real cards on the table**.
The app guides each round step by step, decides who scores from the numbers you type, and keeps the score.
English and Spanish. Everything is in one file: `index.html`.

## How to run it

1. Unzip this folder anywhere (for example `Documents\Card Clash`).
2. Double-click `index.html`. It opens in your browser (Chrome, Edge or Firefox). No install needed.
   Without internet only the fonts change.
3. For a phone, use the online link or put the file on a free site (Netlify Drop, GitHub Pages).

Player names, settings and the match in progress are saved in the browser you use.

## Setup screen

- **Player names** (default Dad / Son).
- **Rounds:** 11 (official), 7 (quick) or No limit (end when you tap End match).
- **Match type:** Friendly (cards go back to their owner) or Championship (round winner keeps the loser's card).

## Official rules used

- **Team:** 14 cards each: 11 starters + 3 subs. Exactly 1 goalkeeper, max 5 players in defense, midfield or attack.
  Pick a formation (4-4-2, 4-3-3, 3-5-2…) and lay the cards face down.
- **Coin toss** decides who starts.
- **A round (the app shows each step):**
  1. Subs can come in (3 per player, the app counts them).
  2. The starting player picks a card in secret and chooses Attack, Defense or Control.
  3. The other player then picks **any** card (any position) and must use the matching value:
     Attack ↔ Defense, Control ↔ Control.
  4. Both flip.
  5. Type the two numbers. The higher number scores a goal **and starts the next round**.
     Tie → compare the Total (bottom of the card). Still tied → no goal, same player starts again.
- **Goalkeeper foul:** once per match per player, the second player (before flipping) can concede a penalty.
  Lay the shooter's strike icon over the goalkeeper's save icon: ball outside the save area = goal.
- **End:** after 11 rounds, most goals wins. Draw → penalty shootout (5 takers each, then sudden death).

Not used: Club crest / Stadium cards (+5), because the FIFA 2026 set doesn't have them.

House decisions (not in the rule sheet): after a penalty, a goal means the shooter starts next;
a save means the goalkeeper's side starts.

## Ideas for later

- Option "Take turns starting" instead of "winner starts" (house rule).
- Option "Only defenders and goalkeeper can defend" (simpler for kids).

## Where to edit things in index.html

Open the file in a text editor (VS Code is ideal) and search for:

| To change… | Search for |
|---|---|
| Any text in English / Spanish | `const T={` – the `en:` and `es:` sections hold every sentence |
| Rules page text | `rulesH:` (one for each language) |
| Colours | `:root{` at the top (`--gold`, `--red`, `--blue`, grass `--g1/--g2`) |
| Round screens and steps | `function renderPlay` |
| What each button does | `function act(` |
| Who wins a round | `const win=vs>vo` |
| Rounds options | `[11,7,0]` |
| Goal / save animation | `function cele(` and the `.cel` styles |

Tip: keep a copy of the working file before editing, so you can go back if something breaks.
