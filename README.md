# UNMAPPED
*Every road tells a story. None of them are marked.*

A story-driven, third-person open-region adventure **for iPhone and Android**. In every level you must **deliver something that matters from Point A to Point B**, with **no map and no waypoint**, using only what's in your starting bag: **the Store**. The Store decides who your character is. There are five possible roads, and some of them never arrive.

It looks and moves like a modern open-world game, but it isn't a crime sandbox. It's five human stories linked by one letter that passes through every courier's hands.

---

## What's in This Folder

```
Unmapped/
├── README.md                      ← you are here
├── START_HERE.md                  ← step-by-step plan: first 7 days → Level 1 prototype
├── GAME_DESIGN_DOCUMENT.md        ← the full design: pillars, systems, narrative, art, audio
├── TECH_PLAN.md                   ← engine and language choice, architecture, tools, roadmap
├── Mockups/                       ← concept mockups of the home screen and gameplay (PNG + SVG)
└── Store/
    ├── README.md                  ← how the Store works, tags → character generation, data format
    ├── Level_01_Monsoon_Run/      ← antivenom through a monsoon flood
    │   ├── theme.md
    │   └── store.json
    ├── Level_02_Neon_Ledger/      ← a ledger of bribes through a neon city at night
    │   ├── theme.md
    │   └── store.json
    ├── Level_03_The_Cartographer/ ← an old mapmaker with dementia, home through the desert
    │   ├── theme.md
    │   └── store.json
    ├── Level_04_Ember/            ← a green flame up a mountain in a blizzard
    │   ├── theme.md
    │   └── store.json
    └── Level_05_Last_Light/       ← the letter itself, through fog to a lighthouse (finale)
        ├── theme.md
        └── store.json
```

- **`theme.md`**: the level's story, setting, prologue, the 3 Kits, cargo rules, path map, every path, dead ends, Echoes, the time-based changes, characters, moral choices, endings, and the Relay handoff.
- **`store.json`**: the level's Store as engine-ready data (core items, 3 Kits with full item lists, pickups, Relay Tokens, letter lines, endings).

---

## The Five Levels

| # | Level | You deliver | Through | Theme |
|---|---|---|---|---|
| 1 | **Monsoon Run** | 6 vials of antivenom | A flooded monsoon river delta | Duty |
| 2 | **Neon Ledger** | Proof of a deadly cover-up | A rain-soaked megacity at night | Integrity |
| 3 | **The Cartographer** | Ezra, 81, a mapmaker with dementia | High-desert canyons, to a home that's gone | Memory |
| 4 | **Ember** | A green flame | A mountain blizzard on the longest night | Faith |
| 5 | **Last Light** | The letter itself | Fog, tides and a dark lighthouse | Forgiveness |

---

## The Ideas That Make It New

1. **No Map, Only Memory:** landmarks, strangers' directions (which can be wrong or lies), sun, stars, sound, and a journal that sketches only what you've seen.
2. **The Pack Is the Person:** pick 1 of 3 Kits per level, and the items generate your protagonist, their skills, their voice and their natural routes.
3. **Every Road Is a Story:** dead ends always pay out an **Echo** (a story, an item or a secret path).
4. **The Cargo Is Alive:** medicine warms, ink smudges, memory fades, flame flickers, courage doubts.
5. **Detours, Not Deaths:** no game over. Mistakes cost time, items or cargo, and the story bends.
6. **The Relay Letter:** each courier adds a line and passes on an item. **Level 5's Store is built from your choices in Levels 1–4**, and the final letter is read aloud in the voices of the couriers you played.

---

## Platform, Engine and Language (short version)

- **Platforms:** iOS + Android first (phones and tablets, landscape). PC (Steam) and Nintendo Switch later from the same project.
- **Engine: Unity 6** with the mobile-friendly URP renderer. **C#** for code, **Ink** (inkle's official Unity plugin) for story and dialogue, **JSON** for the Store data.
- **Your Mac (M5, 16 GB) is enough for the whole project.** iOS builds need a Mac anyway, so no PC is needed.
- **Business model:** free download with Level 1 → one-time unlock for the full journey. No ads, no energy timers.
- **Start with a text prototype:** write all five levels as playable Ink stories first (6 weeks), then build Level 1 as a greybox running on real phones.

The full reasoning is in [TECH_PLAN.md](TECH_PLAN.md).

---

## Where to Start

1. **[START_HERE.md](START_HERE.md): what to do this week, and every step to a playable Level 1**
2. [GAME_DESIGN_DOCUMENT.md](GAME_DESIGN_DOCUMENT.md): the whole vision
3. [Store/README.md](Store/README.md): the core system
4. [Level 1: Monsoon Run](Store/Level_01_Monsoon_Run/theme.md): the first level
5. [TECH_PLAN.md](TECH_PLAN.md): how to build it
