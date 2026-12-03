# RUN & ROUNDS (working title)

2D PvP arena shooter: **Rounds** loop + **Contra** pixel look. 2v2 party game, chaotic fun.

## Design decisions so far
- 1v1 / 2v2; **2v2 is the main mode**. Free-for-all chaos, no friendly fire.
- Short rounds, first team to 5 round wins takes the match.
- **Comeback:** after each round, every player on the losing team picks 1 of 3 cards. Cards persist for the whole match.
- **Winners' consolation:** each winner spins a **wheel of fortune** for a small random bonus (+HP, +speed, +fire rate, +damage, +shield, or a MISS). No choice, always weaker than a loser's card.
- **Counter-build (rock-paper-scissors)**, two layers:
  - Weapons: RAPID (SMG), SPREAD (shotgun), PIERCE (sniper)
  - Defenses: ARMOR (+30 HP), DODGE (+speed, +1 jump), SHIELD (+30 shield/round)
  - `RAPID > DODGE`, `SPREAD > SHIELD`, `PIERCE > ARMOR` (x1.6 damage). Reverse matchup deals x0.55.
  - Card offers are biased (75%) to include one counter to what the enemy runs.
- Power-up cards: bouncy, big shots, quick trigger, heavy hitter, juggernaut, sprinter, moonboots, vampire, homing, triple shot.
- Platforms: one-way (jump up through, down+jump to drop) and solid blocks. Pit map = fall to die.
- Platform plan: web first (playtest), then PC + mobile. **Online multiplayer is planned from the start but NOT in this prototype** (local only).

## Prototype v0.1
Single file `index.html`, no build step. Open it or deploy as a static site (Vercel).

Controls (slots are selectable in the menu: KB1, KB2, gamepads, or CPU bot):
- KB1: WASD move + 8-way aim, F / Space jump, G shoot
- KB2: Arrows move + aim, Right Shift jump, Enter shoot
- Gamepad: stick/D-pad move + aim, A jump, X / RT shoot
- Down + jump on a thin platform = drop through

## Next
- Online netcode (needs a realtime server; Vercel static hosting alone can't do it)
- Touch controls for mobile
- Real pixel art sprites, sound, more maps / cards, balance pass
