# Level 4 — EMBER

| | |
|---|---|
| **Cargo** | The Shrine Lantern: a green flame that must reach the mountain beacon |
| **Setting** | The Kaldera Range: fictional Himalayan/Alpine-inspired mountains on the winter solstice, in a blizzard |
| **Start → Destination** | Hollowmere village shrine (valley) → The Watchfire tower on Grey Tooth Ridge |
| **Time** | 4:00 PM → midnight (the longest night of the year) |
| **Theme** | **Faith**: *What do you keep burning for others?* |
| **First-run playtime** | 75–100 minutes |
| **Store data** | [store.json](store.json) |

---

## Logline

Five herders are lost above the pass in an early blizzard. The only thing that can guide them home is a green fire on the ridge, and the only green flame left is in your lantern.

---

## Why a *Green* Flame? (the grounded logic)

For generations, Hollowmere's herders have been taught one rule: **"In a storm, follow only the green fire."** Ordinary fires on the mountain (hunters', smugglers', other villages') have led herders off cliffs before.

The shrine's oil is mixed with **copper salts**, which burn green. Only that oil, lit on the Watchfire, tells the herders *this is home*.

- If your flame goes out, you can relight it **as long as you still have shrine oil**. The colour is in the oil, not the spark.
- **Run out of shrine oil** and you can only light an ordinary fire, and some herders won't trust it.
- *(The Abbess believes the flame must never go out. Whether that matters is up to the player.)*

---

## Setting & Atmosphere

- **Hollowmere:** a stone-and-timber village in a high valley, prayer flags, a shrine with a fire that's been tended for 300 years.
- **The climb:** the Pilgrim Stairs (1,000 carved steps), frozen Lake Shel, the Avalanche Gully, the old mine road, high summer pastures, Grey Tooth Ridge with its stone **Watchfire tower**.
- **Weather:** snow building to a **blizzard by 5:30 PM**; wind is the flame's enemy; a lull at 9 PM (the "Eye").
- **Palette:** blue-white, charcoal, deep night blue, and **one green flame**.
- **Audio landmarks:** the shrine's deep horn (behind you), wind howling through Windgate, ice cracking on Lake Shel, herders' bells (faint, ahead), wolves.
- **North Star:** **Grey Tooth**, a black fang of rock that appears whenever the snow thins. The Watchfire sits on its shoulder.

---

## Prologue (cinematic, ~3 min)

> **IRIS (V.O.):** *There's a kind of cargo you can't hold in your hands. You can only keep it from going out.*

1. Dusk in Hollowmere. Snow falls sideways. Bells ring for herders who haven't come home.
2. The shrine: **Abbess Seren**, old and stern, stands before the ancient fire. *"Keeper Bram died in autumn. There is no one to light the Watchfire."*
3. A herder's mother: *"Five of them. My son. Up there."*
4. The Abbess fills a brass lantern with green oil and lights it from the shrine fire. The flame turns green.
5. She holds it out to the protagonist. *"It must not go out."* A beat. *"Or so my teacher told me."*
6. At the inn, by the fire, an old traveler with a satchel slides a yellowed envelope across the table. *"It's going up the mountain with you."* A faded Relay badge is pinned to her satchel strap.
7. > **IRIS (V.O.):** *The longest night of the year. A small light. A big dark. Let's see who wins.*

---

## The Store

### Core items (every Kit)
| Item | Purpose |
|---|---|
| **The Shrine Lantern** *(cargo)* | Brass and glass, green flame |
| **Shrine Oil** | Fuel for ~3 in-game hours of burning |
| **Six Matches** | For relighting |
| **Keeper Bram's Notebook** *(clue)* | Sketches and warnings: *"The Stairs are safe until Windgate. Never cross Shel after dark. The Gully speaks before it falls."* A Relay chalk mark inside the cover. |
| **Relay Envelope** | Still traveling |
| **Courier's Journal** | Universal |

### Choose a Kit → who you become

| Kit | Protagonist | Strengths (tags) | Native route | Personal stake |
|---|---|---|---|---|
| **The Shrine Novice** | **Nima**, 15, youngest novice at the shrine | LORE · LIGHT · WARMTH | The Pilgrim Stairs | The Abbess chose *her*, and she's terrified of failing |
| **The Herder's Sister** | **Dawa**, 19, with **Old Moss the yak** | ANIMAL · SURVIVAL · SIGNAL · FAMILY | The Herders' Trail | Her brother **Tenzin** is one of the five |
| **The Stranded Climber** | **Mila Kessler**, 34, an outsider mountaineer snowed in at the inn | CLIMB · TECH · LIGHT | The Avalanche Gully | She left her climbing partner on a mountain once. Not again. |

---

## The Cargo: The Flame

| Rule | Value |
|---|---|
| **Flame** | 0–100. At 0 it goes out. |
| **Oil** | ~3 in-game hours of burn (a gauge in the glass reservoir). Nima carries extra. |
| **Matches** | 6. Relighting needs **1 match + some oil**. (Mila's storm lighter relights forever.) |
| Wind | Flame −5 to −30 per gust depending on exposure |
| Snow | Slow constant loss outside shelter |
| Falls | Big loss; a hard fall can put it out |
| **Protect verb** | Cup the lantern inside your coat: blocks most wind; you move slowly and can't climb |
| Shelter | Spirit shrines, caves, huts, standing in Old Moss's lee all restore Flame |
| Diegetic UI | The flame's size in the glass, the oil level, the glow on the snow around you |

### Player Warmth (body)
- Drops in the cold and wind, faster when wet (Lake Shel).
- At 0 → **Detour**: you collapse and wake in a hermit's cave or a herder's shelter. Time is lost, and the flame may be out.
- Restore it at shelters, by fire, with warm clothes, or with barley tea.

---

## Path Map

```
                        ┌───────────────────────────────┐
                        │  HOLLOWMERE SHRINE (valley)   │ START
                        └───────────────┬───────────────┘
     ┌───────────────────┬──────────────┼───────────────┬───────────────────┐
     ▼                   ▼              ▼               ▼                   ▼
(P1) PILGRIM STAIRS  (P2) LAKE SHEL  (P4) OLD MINE   (P5) HERDERS'      (D1) ROPE BRIDGE
 1,000 steps          frozen lake     ROAD &          TRAIL               ✗ snapped
 spirit shrines       read the ice    HERMIT'S CAVE   high pastures       Echo: "The Keeper's
     │                fog; cracks     (no wind!)      find herders         Last Climb"
     ▼                   │              │             directly              │
  WINDGATE               │              │               │                   │ reveals
  time the gusts         ▼              │               ▼                   ▼
     │             (D2) GLOWING         │           RIDGE HUT          (S1) KEEPER'S
     │             ICE CAVE ✗           │           solar panel         CHAIN
     │             oil cache +          │           (sat. messenger)    iron chain up
     │             Echo: "The           │               │               Grey Tooth's
     │             Painted Wall"        │               │               back face
     │                                  │               │                   │
     │      (P3) AVALANCHE GULLY ───────┼───────────────┤                   │
     │      fastest; ice axe; silence!  │               │                   │
     ▼                  ▼               ▼               ▼                   ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                     GREY TOOTH SHOULDER (final ascent)                   │
  └─────────────────────────────────┬────────────────────────────────────────┘
                                    ▼
                     ┌───────────────────────────┐
                     │   THE WATCHFIRE TOWER     │ DESTINATION
                     └───────────────────────────┘
```

---

## The Paths

### P1 — The Pilgrim Stairs *(true path, slow, sheltered)*
- **What it is:** 1,000 stone steps carved by pilgrims, with small **spirit shrines** every hundred steps (shelter, Flame and Warmth restore, checkpoints).
- **Trials:** **wolves** on the lower terraces after 7 PM (Dawa's sling, Nima's bell, firelight, or patience); **Windgate**, a notch in the ridge where gusts hit like walls. **Watch and listen for the rhythm** and cross between gusts, with the lantern cupped.
- **Outcome:** the most reliable route. Nima (LORE) knows which shrines still have shelter.

### P2 — Lake Shel *(true path, fast, risky, time-dependent)*
- **What it is:** a shortcut straight across a frozen high lake.
- **Trials:** **reading the ice.** White, snowy ice is thick; dark, clear ice is thin; listen for cracks. Fog hides the far shore. **After 6 PM** the ice is almost impossible to read in the dark (Bram's warning). Old Moss refuses thin ice, which works as a hint.
- **If you fall in:** Warmth crashes, the flame almost certainly goes out, Detour.
- **Outcome:** saves almost an hour if you cross before dark.

### P3 — The Avalanche Gully *(conditional, fastest, deadliest)*
- **What it is:** a steep ice couloir straight up toward the ridge.
- **Requires:** ice axe and crampons (Mila), or the Keeper's Chain shortcut from above.
- **Trials:** **silence.** Loud noise (ringing the shrine bell, shouting, the flare) can trigger an avalanche. **"The Gully speaks before it falls"**: creaks and hisses warn you to shelter behind rock. Max risk at 8 PM.
- **Outcome:** extremely fast. One mistake means an avalanche Detour (dug out by herders, an hour lost, flame out).

### P4 — The Old Mine Road & the Hermit's Cave *(true path, sheltered)*
- **What it is:** an abandoned mine tunnel straight through the mountain. **No wind inside**, the safest place for the flame.
- **The "Snow Walker":** villagers whisper about a beast in the mountain. It's **Old Uri**, a hermit in yak furs who hasn't spoken to anyone in years.
- **Uri's trade:** for cheese, company or a story, he refills your oil with ordinary lamp oil **and** gives you **copper crystals** that turn any oil green. A grounded little "craft" moment that saves runs where the shrine oil ran out.
- **Outcome:** comes out at the base of Grey Tooth's shoulder.

### P5 — The Herders' Trail *(conditional; rescue route)*
- **What it is:** the summer pasture trail where the herders were last seen.
- **Trials:** deep snow (Old Moss breaks trail); finding herders by **calling** (Dawa's bone whistle gets answers, so you hear which direction); a freezing herder who needs warmth **now**.
- **The choice:** every herder you rescue directly is saved **regardless of the beacon**, but it costs time, warmth and oil (sharing fire).
- **Outcome:** reaches the **Ridge Hut** (solar panel: charge Mila's satellite messenger) and then the shoulder.

### D1 — The Rope Bridge *(dead end → Echo → secret)*
- The bridge over Kaldera Gorge has snapped.
- **Echo: "The Keeper's Last Climb."** Bram's frozen backpack hangs from the broken ropes. Inside is his final note: he died last autumn trying to fix this bridge. He sketched an **iron chain** bolted into the back of Grey Tooth, the keepers' secret route.

### D2 — The Glowing Ice Cave *(dead end; reward)*
- A cave of blue ice off Lake Shel's shore. Beautiful, silent, no way through.
- **Echo: "The Painted Wall."** Ancient herders' paintings of a green fire on a mountain. The tradition is older than the shrine.
- **Reward:** an old keeper's **oil cache** (refill your shrine oil).

### S1 — The Keeper's Chain *(secret path)*
- Unlocked by the Rope Bridge Echo. An old iron chain bolted up the back face of Grey Tooth.
- A short, brutal climb straight to the Watchfire. You must climb with the lantern strapped on (no Protect), so time it with the 9 PM lull.

---

## The Soft Clock

| Time | What changes |
|---|---|
| 4:00 PM | Start. Light snow. |
| 5:30 PM | **Blizzard peaks**: visibility about 15 meters. |
| 6:00 PM | **Dark.** Lake Shel's ice becomes very hard to read. |
| 7:00 PM | **Wolves** come down to the Stairs' lower terraces. |
| 8:00 PM | **Avalanche risk peaks** in the Gully. |
| 9:00 PM | **The Eye**: wind drops for 30 minutes. A window for Windgate, the Chain and the ridge. |
| 10:00 PM | **Herders begin to freeze.** From now on, each hour without a beacon puts another herder at risk. |
| 12:00 AM | **Solstice midnight.** Soft deadline. |

---

## Characters

| Name | Role |
|---|---|
| **Abbess Seren** | Head of the shrine; stern, quietly doubtful |
| **Keeper Bram** *(memory)* | The last Watchfire keeper; his notebook guides you |
| **Old Uri** | Hermit of the mine; the "Snow Walker" |
| **Tenzin** | Dawa's brother; one of the five lost herders |
| **The five herders** | Tenzin, old Pasang, the twins Sonam and Lhakpa, and Ama Dolkar |
| **Old Moss** | Dawa's yak. Breaks snow, senses thin ice, refuses the Gully. |
| **The traveler at the inn** | Iris |

---

## Moral Choices

1. **The freezing herder:** stop and share your fire (oil) and warmth, or press on to light the beacon that might save everyone.
2. **Tradition vs. practicality:** out of shrine oil and copper? Light an **ordinary** fire. Some will follow it, some won't.
3. **The truth about the flame:** if it went out and you relit it, do you tell the Abbess? (Her answer is one of the game's quiet best scenes.)
4. **Old Moss:** leave the yak behind when he refuses the Gully.

---

## Endings

| Ending | Conditions | Outcome |
|---|---|---|
| **Green Fire** *(best)* | Watchfire lit **green** by midnight | All five herders follow the green light home. The village sings on the longest night. |
| **Some Came Home** | Lit after midnight, or lit with an ordinary fire | Three return. The others are found at dawn, alive if you charged the satellite messenger and called a helicopter, missing if not. |
| **The Long Dark** | Watchfire never lit | Only the herders you rescued yourself make it home. You sit with the Abbess at dawn, and she doesn't blame you. |
| **The New Keeper** *(secret)* | Green Fire + found both Echoes + chose to stay | You become the new keeper of the Watchfire. |

---

## Relay Handoff

An old red postbox bolted to the Watchfire tower, its door frozen shut until the fire warms it.

### Relay Token
| Token | Condition | Use in Level 5 |
|---|---|---|
| **The Shrine Lantern** | Green Fire or New Keeper | The strongest light in fog. **Signal Maren from the causeway** with the old lamp code, and she lights the lighthouse in reply. The beam becomes a landmark. |
| **Herder's Bone Whistle** | Played as Dawa, or a rescued herder gave it to you | Whistle into the fog: **Maren's dog Skipper barks back.** Sound navigation to the isle. |
| **Ice Axe** | Played as Mila, or found at the Ridge Hut | Climb the broken cliff-railway section; free the jammed cable car brake |

### Letter line
- *"My hands were cold. I kept the flame warm anyway."* (any ending)
- *"The dark is only as big as the light you refuse to carry."* (Green Fire)
- *"I couldn't save everyone. I went back for who I could."* (Some Came Home / The Long Dark)
- *"A light is a promise that someone is still watching."* (New Keeper)

---

## Design Notes: What Level 4 Teaches

- **A fragile cargo** that reacts every second: wind, cover, posture.
- **Survival layering:** your Warmth and the flame's life pull against each other.
- **Silence as a mechanic** (the Gully).
- **Tradition vs. truth:** the green comes from the oil, not from magic, and the game respects both readings.
- **Rescue vs. mission:** save the person in front of you, or the many you can't see.
- **Tuning target:** about 40% of first runs reach Green Fire. This is the hardest level before the finale.
