# The Store
*How the starting satchel works, how it generates the character, and how the data is laid out.*

---

## 1. What the Store Is

The **Store** is the bag a courier starts each level with. It is the seed of the level: **the Store decides who you are, what you can do, and which paths are natural for you.**

```
          ┌──────────────── THE STORE ────────────────┐
          │                                           │
          │  CORE ITEMS (fixed)     +   KIT (pick 1/3) │
          │  • the cargo                • 4–6 items   │
          │  • the clue                 • a ride      │
          │  • the Relay Envelope       • cash        │
          │  • the Courier's Journal                  │
          └───────────────┬───────────────────────────┘
                          ▼
                CHARACTER GENERATOR
       identity (from Kit) + traits (from tags) + known route
                          ▼
                 YOUR PROTAGONIST
                          ▼
                    THE JOURNEY
                          ▼
   RELAY TOKEN (one item passed on) + LETTER LINE → Level 5's Store
```

---

## 2. Store Parts

| Part | Description |
|---|---|
| **Core items** | Same for every Kit. Story-critical. Usually: the cargo, a vague clue, the Relay Envelope. |
| **Universal item** | **The Courier's Journal** is in every Store, every level. It sketches what you've seen and records directions you hear. |
| **Kit** | Pick 1 of 3. Each Kit is a different person with 4–6 items, a ride (sometimes), cash and a personal stake. |
| **World pickups** | Items you can find, earn or trade for during the level. |
| **Relay Token options** | Items you may pass on at the end. Which ones you qualify for depends on how the level went. |
| **Relay Letter lines** | Lines you may add to Iris's letter. Options depend on your ending. |

---

## 3. Satchel Rules

- **8 slots.** Most items take 1 slot; bulky items take 2.
- **Rides** (vehicles, animals) and **companions** take 0 slots.
- **The cargo** is carried separately, in your hands, on your back, or beside you.
- **Charges:** some items run out (ice, matches, battery, oil, doses).
- **Barter value:** every item can be traded. Story-critical items can't.
- **Gaining or losing items recalculates your traits** on the spot (see §5).

---

## 4. Item Types

| Type | Meaning | Examples |
|---|---|---|
| `cargo` | What you must deliver | Cooler box, Ledger, Shrine Lantern |
| `clue` | Vague directions to the destination | Nurse's note, burnt matchbook, postcard |
| `tool` | Reusable item | Rope, ice axe, lockpicks, compass |
| `consumable` | Runs out | Ice, energy gel, matches, heart pills |
| `ride` | Vehicle or animal | Scooter, coracle, mule, yak |
| `key` | Opens doors, people or places | Hospital ID, police badge, gang bracelet |
| `memento` | Emotional; affects companions, Resolve and dialogue | Family photo, harmonica, child's drawing |
| `relay` | Relay system item | Relay Envelope, Relay Tokens |
| `barter` | Mostly for trading | Cash, dried fish, cheese |

---

## 5. Character Generation: Tags → Traits

Every item carries **tags**. The game counts tags across everything in your satchel (core + Kit + pickups).

| Count of one tag | Rank | Effect |
|---|---|---|
| 1 | **Basic** | You can use items with that tag |
| 2 | **Familiar** | Minor perk |
| 3+ | **Expert** | Major perk + unique dialogue options |

A strong item may list the same tag **twice**; it counts double (e.g. a waterproof bag is `["PROTECT", "PROTECT"]`).

### Tag Table

| Tag | Familiar (2) | Expert (3+) |
|---|---|---|
| `MEDICAL` | See exact cargo/patient condition | Stabilize NPCs; medic dialogue |
| `SPEED` | +10% ride speed and stamina | +20%; vehicle-vault moves |
| `WATER` | Swim while holding cargo up | Read currents (safe water lines appear in the journal) |
| `CLIMB` | Climb with cargo strapped on | Expert routes (ice, sheer faces, rooftops) |
| `STEALTH` | Quieter, harder to spot | Vanish into crowds; Heat drops faster |
| `SOCIAL` | Better barter; NPCs give honest directions more often | Low-stakes persuasion always works; unique lines |
| `AUTHORITY` | Pass minor checkpoints | Officials offer help |
| `TECH` | Repair simple machines | Repair complex machines; bypass cameras |
| `SURVIVAL` | Heat/cold/thirst drain −25% | Forage; read weather before it turns |
| `LIGHT` | Wider light radius | Reveals hidden marks and signs |
| `SIGNAL` | Call distant NPCs | Hear directional replies |
| `WARMTH` | Cold drain −25% | Cold drain −50%; can warm others |
| `NAVIGATION` | Journal sketches more accurately | True-north sense; spot landmarks farther away |
| `LORE` | Legends reveal Waystations | Hints toward the secret path |
| `FAMILY` | Companion Trust / Resolve +10 at start | Unique emotional scenes |
| `ANIMAL` | Animals warn you of danger | Animals find paths for you |
| `PROTECT` | Cargo damage −25% | Cargo damage −50% |
| `BARTER` | (no perk) | (no perk); high trade value |

### What the Generator Outputs

```json
{
  "protagonist": "Selvi, 16, the Boatman's Daughter",
  "voice_set": "VO_L1_SELVI",
  "look": "CHR_L1_Selvi",
  "ranks": { "WATER": "Expert", "SURVIVAL": "Familiar", "PROTECT": "Basic", "CLIMB": "Basic", "LIGHT": "Basic" },
  "dominant_trait": "WATER",
  "known_route": "P4_RIVER",
  "npc_reactions": { "ANWAR_FISHERMAN": "respects", "CAPT_RATHORE": "dismissive" }
}
```

- **Identity** (name, look, voice, backstory) comes from the **Kit**.
- **Dominant trait** (highest tag count) flavors dialogue: an Expert SOCIAL courier talks their way through; an Expert STEALTH courier gets sneak options.
- **Known route** is pre-sketched in the journal.
- **NPC reactions** are authored per Kit.

### Draw Mode (post-game)
The satchel is filled with 5 random items from the level's whole item pool (all Kits + pickups). The protagonist becomes the Kit whose items you hold the most of; ties go to the Kit with the higher total tag count.

---

## 6. Level 5 Is Different

Level 5's protagonist is always **Iris**. Her Store has:
- her own fixed core items, and
- **4 Relay Tokens**, one from each earlier level, chosen by the player at each level's end.

If someone starts Level 5 from chapter select without a save, default tokens are used (listed in Level 5's `store.json`).

---

## 7. `store.json` Format

Each level folder has a `theme.md` (story, world, paths, endings) and a `store.json` (the Store data, ready to import into the engine).

```jsonc
{
  "level": 1,                       // level number
  "level_id": "L1_MONSOON_RUN",     // unique ID
  "title": "Monsoon Run",
  "theme": "Duty",
  "satchel": { "slots": 8 },
  "cargo": {                        // condition model for this level's cargo
    "id": "...", "name": "...",
    "condition": { ... },           // level-specific numbers
    "decay": [ ... ],               // what hurts it
    "restore": [ ... ]              // what helps it
  },
  "paths": { "P1_ID": "Display name", ... },  // path IDs referenced by items
  "core_items": [ Item, ... ],
  "kits": [
    {
      "kit_id": "...",
      "name": "...",
      "protagonist": { "name", "age", "background", "personal_stake", "look", "voice_tone" },
      "known_route": "P4_RIVER",
      "cash": 120,
      "npc_reactions": { "NPC_ID": "respects | neutral | dismissive | hostile" },
      "items": [ Item, ... ]
    }
  ],
  "world_pickups": [ Item, ... ],
  "relay_token_options": [ { "item": Item, "condition": "...", "level5_use": "..." } ],
  "relay_letter_lines": [ { "text": "...", "condition": "..." } ]
}
```

### Item

```jsonc
{
  "id": "L1_K3_CORACLE",            // L<level>_<CORE|K1|K2|K3|PU|TOKEN>_<NAME>
  "name": "Father's Coracle",
  "type": "ride",                   // see §4
  "tags": ["WATER"],                // see §5
  "slots": 0,                       // 0–2
  "charges": null,                  // number, or null for unlimited
  "description": "Short in-world description.",
  "uses": ["What it can do", "..."],
  "opens": ["P4_RIVER"],            // path IDs this item helps open (optional)
  "barter_value": 0                 // 0 = can't be traded
}
```

---

## 8. Level Stores at a Glance

| Level | Cargo | Kit 1 | Kit 2 | Kit 3 |
|---|---|---|---|---|
| [1 Monsoon Run](Level_01_Monsoon_Run/) | Antivenom cooler | Kavya, Pharmacist's Apprentice | Raju, Delivery Rider | Selvi, Boatman's Daughter |
| [2 Neon Ledger](Level_02_Neon_Ledger/) | The Ledger | Juno, Bike Messenger | Marcus, Suspended Detective | Mei, Stacks Kid |
| [3 The Cartographer](Level_03_The_Cartographer/) | Ezra Quill | Dela, Night Nurse | Theo, Grandson | Rafa, River Guide |
| [4 Ember](Level_04_Ember/) | Shrine Lantern | Nima, Shrine Novice | Dawa, Herder's Sister | Mila, Stranded Climber |
| [5 Last Light](Level_05_Last_Light/) | The Relay Letter | Iris + 4 Relay Tokens | — | — |
