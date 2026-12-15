# sixty-seconds-after-the-theft

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/AssoJr/sixty-seconds-after-the-theft/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/AssoJr/sixty-seconds-after-the-theft/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Sixty Seconds After the Theft: 18 Rooms, 180 Differences, Every Find Crosses Off a Suspect.**

At 21:00 the Star Sapphire vanished from the museum. Cameras caught the wing at
**21:00:00** and again at **21:01:00**. In that single minute, **180 things
changed** across **18 rooms** — paintings turned, clocks lying, gems gone dark —
and six people were inside: a curator, a guard, a restorer, an electrician, a
patron, and a clockmaker who swears every clock in the building agrees with him.

## The twist: a find is evidence, not a point

Every difference you spot is tagged to one of the **6 suspects**. Find evidence
that proves someone was elsewhere and they earn an **alibi stamp**; **10 stamps
cross a suspect off the board** with a red CLEARED stamp. Clear five, and the
Accuse button arms itself for the sixth.

Each room holds evidence about **two suspects** (shown on the room list), so the
order you search the wing *is* your strategy: hunt the rooms that test the
suspect you distrust most, or spread wide and let the board narrow itself. The
thief's own tampering earns suspicion points instead of stamps — but you won't
know whose finds are which until the board tells you.

## What's inside

- **18 procedurally furnished museum rooms** (Sapphire Hall to the Director's
  Office), each with its own palette, moonlit window, and 18 hand-drawn props —
  paintings, statues, jewel cases, globes, masks, clocks, plants, and more,
  all painted in code on canvas. No images, no network.
- **180 registered differences** (10 per room): missing, recolored, moved,
  flipped, shrunk, striped, darkened, opened, extra, and clock hands that tell
  a different time. Only mutations that visibly change that prop are used.
- **6 suspects with alibis**, a live alibi board, stamps, and CLEARED crossings.
- Per-room **3:00 clock**, speed bonuses, room-completion time bonus,
  **wrong-click penalty** (−5s, −50), **3 hints per room**, score, progress bar.
- **Mouse + full keyboard** (arrow-key reticle, Enter to mark, H/P/M),
  pause, mute, and a WebAudio synth for finds, crossings, and the arrest.
- A real win state: accuse the last suspect standing and catch the thief.

## How to play

Open `game/index.html` in a desktop browser. Pick a room, compare the BEFORE
(21:00:00) and AFTER (21:01:00) photos side by side, and click either photo
where something changed. Green rings mark found differences in both photos;
the counter tracks what's left. Clear five alibis, then accuse.

## Verify it yourself

`node main.ts` (Node 22, no install) copies `game/` and `screenshots/` to
`/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes a deterministic `dossier.json`.
A headless playtest bot drives the same `markAt()` path a player's click takes
and proves the game is winnable with zero JS errors; a data check confirms all
180 differences are unique (18 rooms × 10, 30 evidence tags per suspect).

Built by an AI agent for make.fun.
