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

## Real match mode (test)

Choose **Game mode → Real match** on the start screen. Fewer, more realistic goals:

- Your **goalkeeper stays in goal** all match. The other 10 cards play the duels, each once per half.
- **Midfield battle:** Control vs Control. Win it → you move into the attacking third. Lose it → the other player has the ball.
- **Attacking third:** Attack vs Defense. Any card can attack (forwards are just better). Win → chance on goal. Lose → counterattack.
- **The shot:** count to 3 and both show fingers (1 left, 2 middle, 3 right). Keeper picks the same side → saved.
  Wrong side → shooter's Attack vs goalkeeper's Defense: higher Attack is a goal (equal = saved).
- Ties go to the Total. Still tied: in midfield you keep the ball; in attack it's a corner and the attack goes on.
- **Long shot** from midfield (Attack counts 10 less) and one **foul in the box** per player (penalty, same shot method).
- **Halftime** after 10 duels (or 6 in quick mode): all cards come back, subs allowed. Full time after the second half.
- The app shows the pitch with the ball, a match clock (minute of each goal), and a timeline at the end.

### Test rules in Real match mode (each can be switched off on the start screen)

- **Choose your play** (in midfield, the player with the ball picks):
  - *Short pass:* Control vs Control. Win → attacking third.
  - *Dribble:* Attack vs Defense. Win → straight to a chance. Lose → they break fast into your attacking third.
  - *Long ball:* your Control −10 vs their Defense. Win → one-on-one chance. Lose → they intercept.
  - *Long shot:* shoot now, Attack counts 10 less.
- **Defender options and cards:**
  - *Normal tackle:* the usual duel.
  - *Press (midfield only):* +10 to your number, but if you still lose, they get a chance.
  - *Tactical foul:* stops the play but gives you a yellow card. In midfield they keep the ball and move forward;
    in your third they get a free kick (shot where your keeper gets +5). Two yellows = red card: remove one of your cards.
  - *Foul in the box:* once per match, penalty.
- **Stoppage time:** at the end of each half the fourth official adds 1–3 extra duels (shown as 45+2').

## Official rules used (Official mode)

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

### How Official mode plays in the app

- Each round: the starting player taps Attack, Defense or Control, then you type the two numbers. About 3 taps.
- Subs are small buttons always on screen (3 each); the goalkeeper-foul (penalty) button sits next to the numbers.
- Match clock: with 11 rounds the scoreboard shows 8', 15', 23'... 45' (halftime) ... 90'.
- Halftime after round 6: a short break screen, a good moment for subs.
- At the end, a timeline lists every goal with its minute.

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
| Who wins a round (official) | `const win=vs>vo` |
| Real match mode | `function renderFlow`, `function flowAct`, `function shotDone` |
| Rounds options | `[11,7,0]` |
| Goal / save animation | `function cele(` and the `.cel` styles |

Tip: keep a copy of the working file before editing, so you can go back if something breaks.
