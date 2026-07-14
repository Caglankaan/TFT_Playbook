# TFT Playbook

A personal in-game overlay assistant for **Teamfight Tactics** that helps you decide **which composition to commit to** based on your own resources — your board, bench, units and items — instead of blindly forcing the current meta comp.

> Status: early development / personal project.

## What it does

Before a match you save a handful of comps you actually like to play (usually 5–6). During the game, TFT Playbook reads **your own** game state — board, bench, units, star levels, equipped items and the current stage (e.g. `3-2`). When you ask *"What should I play?"*, it:

- Tells you **which of your saved comps you are closest to** right now.
- Suggests **how to assign the items you already hold** (e.g. put this item on this carry).
- Tells you **which components to wait for** to complete a build (e.g. two Tears + one Rod).
- Flags **dead items** or items that can be **flexed** onto another carry.

It's an information-only overlay: it shows advice on screen and nothing more.

## How it works

- **Live game state** is consumed through **Overwolf's Game Events Provider (GEP)** — no memory reading, no scraping.
- The recommendation logic (comp matching, item assignment, component planning) runs locally on top of that state and the user's saved comp definitions.
- If the Riot API is used, it is limited to the **TFT `match-v1`** and **`summoner`** endpoints to display the player's **own** post-game match history and account info.

## Compliance

TFT Playbook is designed to comply with Riot's third-party developer policies:

- It reads **only the player's own game state** and static, pre-game composition/item data.
- It does **not** track or read opponents' champions, boards, or plays during gameplay.
- It does **not** predict opponents' actions.
- It does **not** display win rates for Legends or Legend-based Augments.
- It sends **no inputs** to the game and provides **no mechanical automation** — it is an information-only overlay.

## Roadmap

- [ ] Saved comp editor (define your personal comp pool)
- [ ] Live board / bench / item reading via Overwolf GEP
- [ ] "What should I play?" recommendation engine
- [ ] Item assignment & component-planning suggestions
- [ ] Overlay UI

## Disclaimer

TFT Playbook isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
