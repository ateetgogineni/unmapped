# UNMAPPED
### Game Design Document — v0.1 (Concept)
*Every road tells a story. None of them are marked.*

| | |
|---|---|
| **Genre** | Story-driven third-person adventure · open-region exploration · delivery |
| **Perspective** | Third-person, landscape; chase camera in vehicles |
| **Players** | Single-player |
| **Length** | 5 levels in 3–4 chapters each (15–25 min per chapter) · ~6–8 h first playthrough · 15+ h for all kits and endings |
| **Platforms** | **iOS + Android (phones and tablets)**, mobile-first → PC (Steam) and Nintendo Switch later |
| **Engine** | Unity 6 (reasoning in [TECH_PLAN.md](TECH_PLAN.md)) |
| **Business model** | Free download with Level 1 → one-time unlock for the full journey. No ads, no energy timers, no loot boxes. (§17) |
| **Rating target** | App Store 12+ / Google Play Teen (peril, loss, mild threat; no graphic violence) |
| **Status** | Concept, 2026-10-11 |

---

## 1. The Pitch

You know **where** you have to go. You don't know **how**.

Every level of *Unmapped* is a delivery: medicine to a flooded village, evidence to a printing press, an old man to a home that no longer exists, a flame to a mountain beacon, and finally a letter to a lighthouse. A short story opens each level. Then you open your bag (**the Store**), and what's inside decides who you are.

After that there is no minimap, no waypoint and no glowing line on the road. You have landmarks, strangers, weather, your own wits, and five possible roads. Some of them never arrive.

It looks and moves like a modern open-world game, with vehicles, open regions and a living world, **in your pocket**. The difference is that every system serves one thing: **the story of the journey.** Each chapter fits a bus ride, a lunch break or a night in bed.

---

## 2. Thinking Newly: What Makes It Different

| Usual open-world game | Unmapped |
|---|---|
| A waypoint tells you where to go | You know the destination; you find the route yourself |
| The character is fixed and the inventory is loot | **Your starting bag generates your character** |
| A wrong turn is wasted time | A wrong turn gives an **Echo**: a story fragment, an item, a secret |
| Failing means game over and a reload | Failing means a **Detour**: the story bends and carries on |
| Objective items never change | **The cargo is alive**: it melts, smudges, forgets, flickers, doubts |
| A huge map with lots of filler | Five hand-built "pocket regions" (0.5–1.5 km²), dense with meaning |
| Combat solves problems | Routes, items, words and courage solve problems |
| Levels stand alone | One letter travels through **all five** levels and is read at the end |
| Mobile story games are mostly 2D or on rails | A real 3D, free-roaming journey built **for the phone**: draw your own map with your finger, feel the cargo through haptics, steady the flame by holding the phone level |

**It is not GTA.** There's no crime sandbox, no rampage, and guns are not the main verb. What we borrow from that genre is the *feel*: a grounded world, vehicles, freedom of movement, a city or wilderness that feels lived in. What we add is *purpose*. Every road is a choice, and every choice is a sentence in a story.

---

## 3. Design Pillars

| # | Pillar | Means | Doesn't mean |
|---|---|---|---|
| 1 | **No Map, Only Memory** | Navigation is a skill and part of the story: landmarks, directions from strangers, sun and stars, sound, a journal that sketches only what you've seen | Being lost and frustrated for an hour (see Gentle Guide, §13) |
| 2 | **The Pack Is the Person** | The Store generates your protagonist: identity, strengths, voice, the paths that come naturally to you | Stat-grinding or loot tables |
| 3 | **Every Road Is a Story** | Each path has its own characters, trials and tone; dead ends pay out in story | Empty corridors between cutscenes |
| 4 | **The Cargo Is Alive** | Every delivery has its own condition that changes on the road; its state on arrival writes the ending | A generic health bar on a box |
| 5 | **Detours, Not Deaths** | Falling, getting caught or getting swept away costs time, items or cargo, and then the story continues | Consequence-free play. Detours hurt, they just don't stop you. |

---

## 4. Player Fantasy

> *"Everybody said it couldn't be done. I'm the one who got it through, my way."*

---

## 5. Level Structure: The Seven Beats

Every level follows the same rhythm, so players learn it once and then enjoy the variations.

| Beat | What happens | Length |
|---|---|---|
| **1. Prologue** | Cinematic narrated by **Iris**, the mysterious Postmistress. Sets the stakes. | 2–4 min |
| **2. Pack Reveal** | You open the bag. Core items are fixed; you pick **1 of 3 Kits**. Each item triggers a short memory flash that builds your protagonist. *(This is character generation.)* | 1–2 min |
| **3. The Brief** | The destination plus one vague clue (a note, a matchbook, a postcard). No map. | 30 s |
| **4. The Journey** | The open region: 5 main paths, crossings between them, trials, Echoes and a soft clock. Split into **3–4 chapters**, each ending at a Waystation (autosave). | 45–90 min |
| **5. Arrival** | Cargo condition + choices decide the outcome. | 2–3 min |
| **6. Epilogue** | Consequences, including the people you helped or passed by. | 1–2 min |
| **7. Relay Handoff** | You write one line on the traveling letter and pass on a **Relay Token**, an item that will appear in Level 5's Store. | 1 min |

---

## 6. Core Loops

```
SECONDS   move · look · listen · read the land
             │
MINUTES   reach a junction or landmark → gather clues (talk, scout, journal)
          → CHOOSE a path → face a TRIAL
          → solve it with Item / Talk / Skill / Route / Sacrifice
          → cargo condition changes → Echo? Detour? Crossing? → repeat
             │
LEVEL     Store → Character → Journey → Ending → Relay Token + Letter line
             │
GAME      Tokens and lines from Levels 1–4 → generate Level 5's Store and the final letter
```

---

## 7. Systems

### 7.1 The Store (the starting satchel)

The Store is the bag you begin each level with. It is the game's most important system, because **the Store generates the character and decides which paths are natural for them.**

- **Core items:** fixed for the level and story-critical (the cargo, the clue, the Relay Envelope).
- **Kit:** you pick 1 of 3. Each Kit is a different protagonist with different items, a different backstory, a different voice and different native routes.
- **Satchel limit:** 8 slots. Rides (vehicles, animals) and the cargo don't use slots. You can pick up, trade and lose items along the way.
- **Every item has more than one use.** A rope can cross a broken bridge, tie a boat, pull someone out of the water or be traded for ice.

Full rules, the tag system and the data format are in [Store/README.md](Store/README.md).

### 7.2 Character Generation ("The Pack Is the Person")

1. **The Kit decides identity**: name, age, look, voice, backstory, personal stake.
2. **Item tags decide traits.** Every item carries tags (MEDICAL, WATER, STEALTH, SOCIAL…). Holding 2 items with the same tag makes you *Familiar*; 3 or more makes you an *Expert*, which unlocks perks and unique dialogue.
3. **Known route:** each Kit pre-sketches one path or landmark in the journal, because this person already knows it.
4. **NPC reactions:** some characters respond to who you are. A soldier respects a hospital ID; a gang lets a kid with their bracelet pass.
5. **Living traits:** traits are recalculated as items are gained, traded or lost. Trade away your rope and you stop being the person who can cross that bridge.

### 7.3 The Cargo Is Alive

Each level's delivery has its own condition rules. How the cargo arrives writes the ending.

| Level | Cargo | Condition | What hurts it | What helps it |
|---|---|---|---|---|
| 1 | 6 vials of antivenom | Temperature + intact vials | Sun, heat, time, hard knocks | Ice, shade, padding, a wet-cloth trick |
| 2 | A handwritten ledger | Readable pages + Heat (how hunted you are) | Rain, floods, cameras, patrols | Waterproofing, crowds, going underground |
| 3 | Ezra, 81, a cartographer with dementia | Clarity + Trust + Body | Heat, thirst, stress, lies | Familiar places, music, rest, patience |
| 4 | A lantern with a green shrine flame | Flame strength + oil + matches | Wind, snow, falls, delays | Shelter, shrines, cupping the flame |
| 5 | The Relay Letter | Resolve: Iris's courage | Doubt, painful memories | Echoes, kindness, the couriers' tokens |

**The universal "Protect" verb:** one big on-screen button (hold it with your right thumb) whose meaning changes with the cargo. You shade the cooler, tuck the ledger under your coat, steady Ezra's arm, cup the flame, or let Iris steady her breathing. It's a small, physical act of care that defines the game. **Haptics** make you feel the cargo: vials clink, the flame gutters, Iris's heartbeat thuds.

### 7.4 Wayfinding Without a Map

| Tool | How it works |
|---|---|
| **North Star landmark** | Every destination has one huge, distinctive landmark visible from high ground: a radio mast, a neon sign, a lake, a ridge, a lighthouse. You always know *where*. |
| **Local landmarks** | Each path has 2–3 unique landmarks (a water tower, a broken billboard, a ghost gas station), so players can describe routes in their own words. |
| **Directions as dialogue** | NPCs give directions in plain language: "Past the temple tank, left at the drowned bus." Each source is **Honest**, **Mistaken**, **Lying** or **Outdated**. Trust, bribes and kit traits change the odds. |
| **The Courier's Journal** | Swipe up to raise it (the world keeps moving). It auto-sketches only places you've actually seen, in the protagonist's own drawing style, plus handwritten notes of directions you've heard. **On a phone you can draw on it with your finger**: your own arrows, crosses and notes sit on top of the sketch. Wrong directions stay written down until you cross them out. |
| **Landmark photos** | Tap the camera button to snap a landmark; the photo is pinned into the journal page where you took it. |
| **Environmental language** | Worn footpaths, power lines leading to towns, water running downhill, smoke, birds, tire tracks, chalk marks. |
| **Sound** | Temple bells, train horns, loudspeakers, a harmonica, a foghorn. Every level has audio landmarks. |
| **Sky** | Sun position by day, stars by night (Level 3 teaches star navigation). |
| **Your own marks** | Items such as chalk, spray paint, cairns or prayer flags let you mark paths you've tried. |

### 7.5 Paths: The Path Graph

Every level is built as a graph of paths, with **crossings** where players can switch between them.

| Path type | Definition | Per level |
|---|---|---|
| **True path** | Reaches the destination | 2–3 |
| **Conditional path** | Needs an item, trait, person or time window | 1–2 |
| **Dynamic path** | Opens or closes as the clock and weather change | 1–2 (often overlaps with others) |
| **Dead end** | Never arrives, but always pays out an **Echo** | 2 |
| **Secret path** | Only revealed by knowledge from an Echo or a companion | 1 |

**Design rule: branch and bottleneck.** Paths fan out widely, then pass through 1–2 shared "crossings" before the destination. That keeps the number of story branches manageable while the player still feels free.

### 7.6 Trials

| Family | Examples | Solved by |
|---|---|---|
| **Nature** | Floods, flash floods, blizzards, fog, tides, heat | Route choice, timing, survival items |
| **People** | Checkpoints, gangs, looters, a stubborn ferryman, a sheriff | Talk, authority items, barter, stealth, help them |
| **Body** | Climbing, swimming, running, driving, cold, thirst | Traversal skill, gear, rides |
| **Mind** | Reading the land, misleading directions, decoding clues | Observation, journal, Echo knowledge |
| **Heart** | Moral choices: share the medicine, sell the truth, tell the old man the truth | Your conscience. No "right" answer is marked. |

Every trial has **at least two solutions**, and at least one of them uses a Store item.

### 7.7 Echoes (dead ends that pay)

Walk a path that doesn't arrive and you'll always find an **Echo**: a scene, a memory, a character, a piece of the bigger story.

- Echoes can give **items** (a float, a lamp, a key), **knowledge** (a secret path) or **story** (backstory for the final letter).
- Echoes are collected in the journal's back pages.
- Some endings and the secret ending of Level 5 need specific Echoes.

### 7.8 Time & Weather: The Soft Clock

Each level runs on an in-game clock (roughly 1 in-game hour = 10–12 real minutes).

- **Paths change with time:** water rises, the last army boat leaves, the blackout opens a gap in surveillance, the tide uncovers the causeway.
- **The deadline is soft.** Missing it doesn't end the level; it changes the ending.
- The clock is **diegetic**: a wristwatch, a church bell, the sun's angle, the press's printing time.

### 7.9 The Wake (consequences)

The world remembers what you did on the way.

- Help the stranded family and they show up in the epilogue. Steal ice from the black-marketeer and you'll find his shop looted later.
- Coming back through an area shows the results of your earlier choices.
- The epilogue montage pays off 3–5 of these threads.

### 7.10 Detours, Not Deaths

When something goes wrong (you fall, get caught, get swept away by the river, freeze), the screen fades and you **wake up somewhere else** with a cost:

- **Time** (the clock jumps forward)
- **An item** (confiscated, lost in the water)
- **Cargo condition** (a cracked vial, a soaked page)
- **A new situation** (washed up on a riverbank you didn't know, or locked in a security office you now have to escape)

Detours are hand-written story scenes, not respawns. The only way to "lose" a level is to quit it. Checkpoints are saved at **Waystations** (shelters, safe spots) **and automatically whenever the app is closed or interrupted** (a call, a notification, a locked screen).

### 7.11 Barter & Talk

- **Barter:** every item has a barter value. NPCs want specific things (a fisherman wants rope, a hermit wants cheese).
- **Talk:** dialogue runs on branching scripts (Ink, see the Tech Plan). Trait checks unlock options; there are no dice rolls, only "you know this" or "you don't."
- **Directions economy:** good directions cost something: time, money, a favor, honesty.

### 7.12 Traversal & Rides

On foot you can walk, run, climb, vault, crouch, swim and wade. Rides change per level:

| Level | Rides |
|---|---|
| 1 Monsoon Run | Scooter, coracle (round river boat), fisherman's motorboat, army boat |
| 2 Neon Ledger | Fixed-gear bike, elevated train, old sedan, canal water-taxi |
| 3 The Cartographer | Pickup truck, dirt bike, Biscuit the mule |
| 4 Ember | Old Moss the yak; crossing on foot over ice |
| 5 Last Light | Ferry, cable car; Iris mostly walks (age is a mechanic) |

### 7.13 The Relay Letter (the thread through all five levels)

- In every level, the **Relay Envelope** is a core item: an old sealed letter with red wax.
- At the end of Levels 1–4, the courier **adds one handwritten line** (a postscript), chosen from 2–4 options that depend on how their journey went.
- They also pass on one **Relay Token**: an item from their journey (a child's drawing, a press pass, a compass, a bone whistle).
- **Level 5's Store is built from those four tokens.** Each token has a real use in Level 5, so every player's final level plays differently.
- In the finale the whole letter is read aloud: Iris's words, then the four postscripts in the voices of the couriers you played.

### 7.14 Built for the Phone (mobile-native features)

| Feature | How it works | Why it matters |
|---|---|---|
| **Draw your own map** | Finger-draw arrows, crosses and notes on the journal, on top of the auto-sketch | "No map" becomes "*make* your map". Every player's journal is unique, and great for sharing screenshots. |
| **Feel the cargo (haptics)** | Vials clink (L1), pages tear (L2), Ezra stumbles (L3), the flame gutters (L4), Iris's heartbeat (L5) | You notice the cargo without looking at any meter |
| **Steady it with your hands (gyroscope, optional)** | While Protecting, hold the phone level to keep the lantern flame steady or the cooler still. Tilt too far and it flickers or clinks. | The phone in your hands *becomes* the cargo. Can be turned off. |
| **Landmark photos** | Snap a landmark; it's pinned in the journal where you took it | A natural phone habit turned into navigation |
| **"Previously…" by Iris** | Return after a break and Iris narrates a 10-second recap of where you are and what you carry | Mobile play gets interrupted; the narrator turns that into part of the story |
| **Chapters** | Each level splits into 3–4 chapters of 15–25 minutes, ending at Waystations | Fits real-life play sessions |
| **Letters between levels (opt-in notifications)** | When a new level downloads, a short in-world note: *"A letter is waiting at the red postbox."* | Brings players back without spammy alerts |
| **Muted-play support** | If the phone is muted, visual sound captions turn on automatically | Sound is used for navigation, and many people play muted |

---

## 8. Narrative

### 8.1 The World and the Relay

The world is grounded and present-day, a patchwork of fictional regions inspired by real ones.

**The Relay** is an old, loose network of couriers who deliver what official systems can't: through floods, blackouts, deserts, storms and silence. It has no headquarters, only faded red postboxes, chalk marks, and people who say *yes* when it matters. Today it has dwindled to almost nothing.

### 8.2 Iris Calloway, the Postmistress

Iris narrates every prologue. She is 74, the last Postmistress of the Relay. In every level, **an old woman with a satchel** appears for a moment: on a hospital bench, at a noodle stall, at a desert bus stop, by an inn's fireplace. Players slowly realize it's Iris, following her own letter.

### 8.3 The Letter

Twenty years ago Iris's husband Tom drowned off the fishing town of Kittering while she was away on a Relay run. Their daughter **Maren** never forgave her: *"You delivered for everyone but us."* Iris left, and wrote a letter she never sent.

Now, ill and out of time, she sends it **the long way**, through four strangers, asking each to add one line, because she has never found the right words herself. In Level 5 you play as Iris and carry it the last mile to the lighthouse where Maren lives.

### 8.4 Thematic Arc

| Level | Cargo | Theme | The question it asks |
|---|---|---|---|
| 1 Monsoon Run | Medicine | **Duty** | What do we owe strangers? |
| 2 Neon Ledger | The truth | **Integrity** | What is the truth worth to you? |
| 3 The Cartographer | A person | **Memory** | Where is home when the map is wrong? |
| 4 Ember | A flame | **Faith** | What do you keep burning for others? |
| 5 Last Light | A letter | **Forgiveness** | Can you deliver yourself? |

### 8.5 Foreshadowing Beats (the Iris thread)

- **L1:** Nurse Leela: *"A woman left this envelope this morning. Said it goes with whoever goes next."*
- **L2:** The accountant: *"An old lady gave me this. Said you'd know what to do."*
- **L3:** If Ezra's Clarity is high at the campfire, he recognizes the handwriting: *"Iris… she still won't send it herself."* He was once the Relay's mapmaker.
- **L4:** Keeper Bram's notebook has a Relay chalk mark inside the cover.
- **L5:** The reveal. You are Iris.

### 8.6 Tone

Grounded, warm and bittersweet. Small human moments, humor in the characters, real danger without cynicism. Hope is earned, not given. Difficult subjects (illness, loss, corruption, dementia) are handled with care, and no child or companion death is ever shown on screen.

**Touchstones:** the road-trip variety of *Road 96*, the meaning of delivery in *Death Stranding*, the intimacy of *Firewatch*, knowledge-as-progress from *Outer Wilds*. On mobile: the atmosphere and emotion of *Sky: Children of the Light* and the premium, ad-free feel of *Monument Valley*.

---

## 9. The Five Levels

| # | Level | Cargo | Setting | Time | Kits (pick 1) | Folder |
|---|---|---|---|---|---|---|
| 1 | **Monsoon Run** | 6 vials of antivenom | Flooded monsoon river delta | 3 PM → 11 PM | Pharmacist's Apprentice · Delivery Rider · Boatman's Daughter | [Level_01](Store/Level_01_Monsoon_Run/theme.md) |
| 2 | **Neon Ledger** | A handwritten ledger of bribes | Rain-soaked neon megacity at night | 11:40 PM → 5 AM | Bike Messenger · Suspended Detective · Stacks Kid | [Level_02](Store/Level_02_Neon_Ledger/theme.md) |
| 3 | **The Cartographer** | Ezra, an old mapmaker with dementia | High-desert canyonlands and a reservoir | 2 days, 1 night | Night Nurse · Grandson · River Guide | [Level_03](Store/Level_03_The_Cartographer/theme.md) |
| 4 | **Ember** | A lantern carrying a green shrine flame | Snowbound mountain pass on solstice night | 4 PM → midnight | Shrine Novice · Herder's Sister · Stranded Climber | [Level_04](Store/Level_04_Ember/theme.md) |
| 5 | **Last Light** | The Relay Letter | Fog coast, tidal causeway, lighthouse | 6 PM → 7 AM | Iris (Store built from your 4 Relay Tokens) | [Level_05](Store/Level_05_Last_Light/theme.md) |

**Difficulty curve:** L1 teaches the language (landmarks, Store, cargo, time). L2 adds pursuit (Heat). L3 adds a companion who is also the map. L4 adds survival and a fragile cargo. L5 remixes everything with a frail protagonist and a Store you built yourself.

---

## 10. Camera, Controls & HUD

### 10.1 Camera
- **Landscape orientation.** Third-person camera that auto-frames landmarks in open spaces, so players drag the camera less.
- Chase camera in vehicles.
- "Look closer": pinch to zoom on signs, faces and the land.

### 10.2 Touch Controls (default layout)

```
┌──────────────────────────────────────────────────────────────────┐
│ [🎒 Satchel]                                   [📷]  [📖 Journal] │
│                                                                  │
│                      (game view: drag to look)                   │
│                                                                  │
│                                                     [ Interact ] │
│   ( joystick )                               [Jump] [ PROTECT ] │
│   appears where your                                (hold, big) │
│   left thumb lands                                    [Crouch]  │
└──────────────────────────────────────────────────────────────────┘
```

| Action | Touch |
|---|---|
| Move | Floating virtual joystick (left thumb, anywhere on the left half) |
| Sprint | Push the joystick to the edge |
| Look | Drag on the right half of the screen |
| Jump · Climb · Vault | **Jump** button (auto-climbs low walls when moving toward them) |
| Interact · Talk | **Interact** button appears only when something is in reach (or tap the person/object directly) |
| **Protect cargo** | **Hold the big Protect button** (optional: also hold the phone level, with the gyroscope) |
| Crouch · Sneak | **Crouch** button (toggle) |
| Raise journal | Swipe up from the bottom edge, or tap 📖. Draw on it with one finger; pinch to zoom. |
| Open satchel | Tap 🎒. Drag items to use, give or combine. |
| Landmark photo | Tap 📷 |
| Rides | Joystick steers; on-screen accelerate/brake (optional tilt steering) |
| Quick-use item | Up to 2 quick slots next to Protect |

- **Controllers:** Bluetooth gamepads (Xbox, PlayStation, MFi) are fully supported on iOS and Android, and are the default layout for PC/Switch later.
- **Layout editor:** players can move and resize every button, and switch to a left-handed layout.

### 10.3 HUD: almost nothing on screen
- **No minimap, no quest markers, no objective text, no health bar.** Only the few touch buttons, which fade when you're not using them.
- **Diegetic indicators only:** the cooler's stick-on thermometer glows blue, amber or red; ledger pages visibly wrinkle; Ezra's posture and voice show his Clarity; the lantern flame shrinks; fog thickens with Iris's doubt. **Haptics** back up each one.
- **Satchel screen:** a top-down view into a real bag. You pick items up with your finger, turn them over, and read the notes on them.
- **Journal:** raised in-hand while the world keeps moving.

---

## 11. Art Direction

**"Painterly realism with a color script."** Grounded, believable places built from simplified shapes and hand-painted textures, lit with baked light, with each level owning a bold, limited palette so screenshots are recognizable at a glance, even as a tiny app-store thumbnail. This style looks beautiful on phones, stays within mobile performance budgets, and ages better than chasing photorealism.

**Weather is part of the art and the performance plan:** rain, night, blizzard and fog give each level its mood *and* hide distance, so phones draw less.

| Level | Palette | Signature image |
|---|---|---|
| 1 | Monsoon green, mud brown, saffron, tarp blue | A courier on a rooftop, cooler on the shoulder, flooded market below |
| 2 | Neon magenta and cyan, wet black, sodium orange | A bike's light streaking under a dripping elevated train |
| 3 | Ochre, rust, sage, a turquoise lake | A church spire breaking the surface of a desert lake at sunset |
| 4 | Blue-white, charcoal, one green flame | A tiny green light climbing a black mountain in a blizzard |
| 5 | Slate grey, sea green, peat brown, lighthouse amber | An old woman on a causeway in fog, a dark lighthouse ahead |

**Characters:** stylized but expressive faces (big readable eyes and brows, facial blendshapes) that carry emotion on a small screen. Story is carried by close-ups.

**App icon and store screenshots:** the five signature images above are designed to work as store screenshots from day one.

---

## 12. Audio Direction

- **Sound is navigation.** Every level has 3–5 audio landmarks, and the mix makes them directional and readable.
- **The Relay Theme:** a simple 5-note motif. Each level adds its own instrument:
  - L1 bamboo flute and rain percussion · L2 analog synth and muted trumpet · L3 harmonica and slide guitar · L4 low horns, frame drum and choir · L5 fiddle and cello
  - In the Level 5 finale **every instrument plays together**: the full "Relay Song".
- **Voice:** Iris narrates the prologues. Each Kit protagonist has their own voice and their own lines.
- **Silence is a tool.** When the cargo is in danger, music drops out and you hear only the vials clinking, the flame guttering, Ezra breathing.
- **"Best with headphones"** appears on the title screen: directional audio landmarks shine with headphones. Phone speakers still work, and muted play gets visual captions (§7.14).
- **Haptics are part of the sound design.** Every key cargo sound has a matching vibration pattern.

---

## 13. Accessibility & Difficulty

| Option | Effect |
|---|---|
| **Gentle Guide** (opt-in) | Subtle help when you're stuck: birds fly toward true paths, a lamp flickers at the right junction, NPCs repeat directions, and after a long stall the journal adds a small arrow toward the North Star landmark |
| **Courier** (default) | The intended experience |
| **Unmapped mode** | Hardcore: the journal keeps notes but sketches nothing |
| Cargo decay slider | Slower or faster condition changes |
| Detour severity | Lighter or heavier costs for mistakes |
| **Sound-to-visual captions** | Directional captions for every audio landmark, important because sound is used for navigation. **On automatically when the phone is muted.** |
| Colorblind-safe states | Cargo states use shape and pattern as well as color |
| **Touch layout** | Move and resize every button; left-handed layout; bigger buttons; hold-or-toggle for Protect and Crouch |
| **Motion features** | Gyroscope steadying on/off; haptics strength (or off); tilt steering on/off |
| Other | Controller support, subtitles with speaker names, text size, motion-sickness settings, camera shake off, auto-camera framing on/off |

---

## 14. Replayability

- **3 Kits per level** means 3 protagonists, 3 native route sets and different dialogue: 15 protagonists across the game.
- **4 endings per level**, plus a secret ending in Level 5.
- **Echo collection:** find every dead end's story.
- **Relay variations:** different tokens and lines produce a different Level 5 and a different final letter.
- **Draw Mode** (unlocked after finishing): a random 5-item satchel drawn from the level's whole item pool. Your protagonist is the Kit whose items you hold most of.
- **Unmapped mode** for experts; chapter select for hunting endings.

---

## 15. Scope per Level (production target)

| Element | Target |
|---|---|
| Playable region | 0.5–1.5 km², handcrafted and dense (sized for phones) |
| Chapters | 3–4 per level, 15–25 minutes each, ending at Waystations |
| Download size | Level 1 in the install (whole app ≤ 200 MB); each later level ~150–300 MB, downloaded in-app |
| Paths | 5 main + 2 dead ends + 1 secret |
| Named NPCs | 10–15 |
| Trials | 12–20 |
| Echoes | 3–5 |
| Endings | 4 |
| Cinematics | Prologue, arrival, 1–2 mid-level scenes |
| Voice-over | 40–60 minutes per Kit set |

---

## 16. Design Risks & Answers

| Risk | Answer |
|---|---|
| Players get lost and quit | A North Star landmark in every level; landmark grammar; Gentle Guide; playtest heatmaps of where people stall. Target: 70% of first-time players reach the destination before the soft deadline. |
| Branching story explodes | Branch and bottleneck; endings computed from a few variables (cargo condition plus 2–3 flags). |
| "GTA scope" trap | Five pocket regions instead of one giant city. Density over size. |
| Dead ends feel like wasted time | Every dead end pays out (Echo, item or secret). Never a blank wall. |
| Three Kits triple the work | Kits share 80% of content; they differ in items, native routes, ~25% of dialogue and the prologue's last shot. |
| Getting lost is more frustrating on a small screen | Bigger, bolder landmarks; auto-framing camera; finger-drawn journal; Gentle Guide on by default for the first chapter |
| Mobile players expect free games | Level 1 is free and complete; the unlock is one honest price (§17) |
| Short, interrupted sessions break immersion | Chapters, autosave on interruption, Iris's "Previously…" recaps |

---

## 17. Business Model (Mobile)

| Element | Plan |
|---|---|
| **Download** | **Free.** Includes the prologue and all of Level 1 (Monsoon Run), with all 3 Kits and all 4 endings. |
| **Unlock** | **One in-app purchase (~$6.99–9.99)** unlocks Levels 2–5 and the finale. A "Full Journey" price, no tiers. |
| **Never** | No ads, no energy timers, no loot boxes, no pay-to-skip. They would break the story and the trust. |
| **Optional extras (later)** | Soundtrack and a digital "Courier's Journal" artbook as small, separate purchases |
| **Alternative** | Pitch the Level 1 build to subscription catalogs (Apple Arcade, Google Play Pass, Netflix Games), which sometimes fund premium story games up front |
| **Second wave** | PC (Steam) and Nintendo Switch versions from the same Unity project |

**Store fees:** Apple and Google both take **15%** on a developer's first $1M of yearly revenue (Apple through its Small Business Program, which you apply for), then 30%. Apple Developer Program: $99/year. Google Play Console: $25 one-time.

**Design rules that come from this model:**
- Level 1 must be the **best possible first impression**, with its ending pointing straight at the mystery of the letter and the woman with the satchel.
- The unlock prompt appears **once**, at the Relay Handoff at the end of Level 1, as part of the story ("The letter travels on…"), never mid-level.

---

## 18. Glossary

| Term | Meaning |
|---|---|
| **Store** | The starting satchel for a level: core items plus your chosen Kit |
| **Kit** | One of 3 item sets per level; picking it decides your protagonist |
| **Core items** | Fixed, story-critical items present for every Kit |
| **Cargo** | What you must deliver; it has a living condition |
| **Protect** | The universal care verb; it changes with the cargo |
| **Path / Crossing** | A route through the level / a point where routes meet |
| **Echo** | A story reward found at a dead end |
| **Detour** | What happens instead of death: a story scene with a cost |
| **Waystation** | Shelter and checkpoint |
| **Soft Clock** | In-game time that changes paths and endings but never ends the level |
| **The Wake** | Consequences left behind you in the world |
| **The Relay** | The old courier network that links all five stories |
| **Relay Token** | An item passed from each level into Level 5's Store |
| **Relay Letter** | Iris's letter; each courier adds one line |
