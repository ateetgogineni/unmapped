# UNMAPPED: Technical Plan (Mobile: iOS + Android)
*Engine, languages, architecture, tools and roadmap*

**Target:** a premium-quality 3D story game for **iPhone and Android phones** (tablets supported), built mobile-first. A PC, Switch or console version can follow later from the same project.

---

## 1. Do We Need a Game Engine?

**Yes.** An engine handles 3D rendering, touch input, physics, audio, animation and the iOS and Android build process. Without one you'd spend years on plumbing before any of *Unmapped* existed.

---

## 2. Engine Comparison for a *Mobile* Story Game

What *Unmapped* needs on phones: third-person movement in compact open regions, weather and water that run smoothly on mid-range phones, touch controls, small download size, cinematic story scenes, branching dialogue, and quick testing on real devices.

| Need | **Unity 6** | **Unreal Engine 5** | **Godot 4** |
|---|---|---|---|
| Mobile performance on mid-range phones | ★★★★★ URP renderer was built to scale down | ★★★ Possible, but heavy; its signature Lumen/Nanite features don't run on phones | ★★★ Improving; less proven in 3D on phones |
| App download size | ★★★★★ Small base build | ★★ Large base build | ★★★★★ Very small |
| iOS + Android build tooling | ★★★★★ Mature, the most-used mobile engine | ★★★ Works, more setup | ★★★ Works, fewer guides |
| Touch controls out of the box | ★★★★★ Starter Assets include a virtual joystick | ★★★ Template touch controls | ★★★ Build your own |
| Weather and water on phones | ★★★★ Shader Graph + particles | ★★★ Mobile renderer, limited | ★★★ Custom shaders |
| Cinematic story scenes | ★★★★ Timeline + Cinemachine | ★★★★★ Sequencer (desktop-grade) | ★★ Basic |
| Branching dialogue (Ink) | ★★★★★ **Official plugin from inkle**, the makers of Ink | ★★★ Community plugin | ★★★ Community plugin |
| Language | **C#** (beginner-friendly, huge community) | C++ / Blueprints | GDScript / C# |
| Developing on your Mac (M5, 16 GB) | ★★★★★ Excellent; enough for full production | ★★★ OK for learning, struggles at scale | ★★★★★ Excellent |
| Later port to PC / Switch / consoles | ★★★★★ Easy | ★★★★ Good | ★★★ Possible |
| Cost | Free (Personal) under a revenue/funding cap, then a paid Pro seat | Free until $1M gross, then 5% royalty | Free, open source |

*Engine pricing and terms change; check each engine's website before committing.*

---

## 3. Recommendation

### ✅ **Unity 6 (LTS) + C# + Universal Render Pipeline (URP) + Ink**

1. **It's the most-used engine for mobile games.** Builds, performance tools, touch input and store submission are all well trodden, with answers online for every problem.
2. **Small downloads and smooth frame rates** on the mid-range phones most players own.
3. **Ink's official Unity plugin** is made by inkle themselves, so the story pipeline is rock solid.
4. **Your Mac is all you need.** An M5 with 16 GB is enough for the *entire* project, and iOS builds *require* a Mac anyway. **No PC purchase needed.**
5. **Starter Assets – Third Person** (free, from Unity) includes a third-person character *and* mobile touch controls, so you're walking around on your phone in your first week.
6. **Easy ports later** to PC (Steam) and Nintendo Switch, a second wave of income.

### ❌ Not recommended for this project
- **Unreal Engine 5:** amazing on PC and consoles, but its best features don't run on phones, builds are big, and it's heavy on a 16 GB Mac.
- **Godot 4:** lovely for 2D and small 3D games, but riskier for a weather-heavy 3D mobile game today.

---

## 4. Language Plan

| Layer | Language / tool | Used for |
|---|---|---|
| All gameplay code | **C#** | Store and satchel, character generation, cargo, paths, clock, save, Relay |
| Story and dialogue | **Ink** (written in *Inky*) | Narration, dialogue, branching, endings, the Relay Letter. Runs in-game via inkle's Unity plugin. |
| Game data | **JSON → ScriptableObjects** | Store items and Kits (the `Store/` folder) |
| Shaders | **Shader Graph** (visual) | Flood water, wet-ink pages, fog, flame, rain on screen |
| Cutscenes | **Timeline + Cinemachine** | Prologues, arrivals, endings |
| Greyboxing | **ProBuilder** (built into Unity) | Building levels from simple shapes |

**Learning order:** Unity editor basics → C# basics → Ink → the exercises in START_HERE §4.

---

## 5. Mobile Technical Targets

### Devices
| Tier | Example devices | Target |
|---|---|---|
| **Minimum** | iPhone 12; Android phones with 4 GB RAM from ~2021 | 30 fps, reduced effects |
| **Recommended** | iPhone 14+; mid-range Android from 2023+ | 30 fps stable (60 optional), full weather |
| **High** | Recent flagships, iPads | 60 fps, higher resolution and draw distance |

*Re-check the minimum devices a year before launch.*

### Budgets (per frame, recommended tier)
| Budget | Target |
|---|---|
| Frame rate | 30 fps locked (smooth and battery-friendly), 60 fps option on high tier |
| Draw calls | ≤ 150–200 |
| Triangles on screen | ≤ 300–500k |
| Memory | ≤ 1.5 GB on minimum devices |
| Initial download | **≤ 200 MB** (Level 1 included); Levels 2–5 download in-app |
| Battery / heat | A 20-minute session shouldn't make the phone hot. Test it. |

### Performance tricks that suit this game
- **The weather is a performance feature.** Rain (L1), night (L2), blizzard (L4) and sea fog (L5) all hide distant detail, so less needs drawing.
- **Baked lighting + light probes** instead of real-time lighting.
- **LODs and impostors** for distant landmarks (the desert in L3 needs these most).
- **Shader-based water** (animated surface + depth fog) instead of simulated water.
- **Small crowds** in Level 2, with silhouettes and light behind windows to suggest a dense city.
- **Particle System** (not VFX Graph) for rain, snow and sparks: safest across Android GPUs.

---

## 6. Architecture (Unity)

```
GameManager (persists across scenes)
 ├── RelayService         relay tokens, letter lines, endings, Echoes across levels
 ├── StoreService         loads a level's Store data; Kit choice → protagonist
 │     └── CharacterGenerator   tag tally → traits/perks, picks model + voice set
 ├── NarrativeService     Ink runtime (inkle plugin); syncs game ↔ Ink variables
 ├── SaveService          autosave at Waystations AND when the app goes to background
 └── PlatformService      haptics, gyroscope, notifications, cloud save, purchases

Per level (scene objects)
 ├── PathGraph            path nodes, crossings, open/closed/discovered state
 ├── WorldClock           time of day, weather states, scheduled path changes
 ├── EchoTracker          dead-end discoveries and rewards
 └── WakeTracker          consequence flags read by NPCs and the epilogue

On the courier (MonoBehaviours)
 ├── Satchel              8 slots, use / barter / gain / lose → re-run traits
 ├── Cargo (base class)   condition model + Protect verb + haptic feedback
 │     ├── ColdChainCargo   L1 temperature, vials
 │     ├── LedgerCargo      L2 pages (+ Heat)
 │     ├── CompanionCargo   L3 Ezra: Clarity / Trust / Body (NavMesh follower AI)
 │     ├── FlameCargo       L4 flame, oil, matches (+ Warmth)
 │     └── LetterCargo      L5 Resolve (+ Breath; drives fog density)
 ├── Journal              auto-sketch (fog-of-war texture) + FINGER DRAWING layer + photos
 └── TouchControls        virtual joystick, camera drag, context buttons
```

### Unity packages
| Package | Use |
|---|---|
| **Universal Render Pipeline (URP)** | Mobile-friendly rendering |
| **Input System** | Touch, gyroscope, Bluetooth gamepads |
| **Cinemachine** | Third-person camera, cutscene cameras |
| **Timeline** | Cutscenes |
| **ProBuilder** | Greyboxing |
| **AI Navigation (NavMesh)** | Ezra, NPCs, animals |
| **Addressables** | Download Levels 2–5 after install; keeps the first download small |
| **Shader Graph** | Water, fog, flame, wet paper |
| **Starter Assets – Third Person** | Character controller + mobile touch UI to start from |
| **Ink Unity Integration** (inkle) | The story engine |

---

## 7. Data Pipeline

```
Store/Level_XX/store.json ──(Unity editor import script)──► StoreData_LXX (ScriptableObject)
                                                        └─► KitData_*     (ScriptableObjects)

Prototype/ink/*.ink ──(inkle plugin auto-compiles)──► *.json ──► played by NarrativeService

Designers edit JSON + Ink → Unity re-imports automatically → press Play. No code changes needed.
```

---

## 8. Future Project Folder Layout

```
UnmappedGame/                     ← Unity project (create at the start of Phase 1)
├── Assets/
│   ├── _Game/
│   │   ├── Scripts/
│   │   │   ├── Core/        GameManager, services
│   │   │   ├── Store/       Satchel, items, character generator
│   │   │   ├── Cargo/       Cargo base + 5 cargo types
│   │   │   ├── Paths/       PathGraph, crossings, landmarks
│   │   │   ├── Narrative/   Ink bridge, Echoes, Wake
│   │   │   ├── Relay/       Relay tokens, letter, save
│   │   │   ├── World/       Clock, weather, tide, flood
│   │   │   └── Mobile/      Touch controls, haptics, gyro, purchases
│   │   ├── Data/Stores/     ← imported from ../Unmapped/Store/*.json
│   │   ├── Ink/             ← .ink story files
│   │   ├── Art/  Audio/  UI/  VFX/  Prefabs/
│   │   └── Scenes/
│   │       ├── Boot.unity  MainMenu.unity
│   │       ├── L01_MonsoonRun.unity
│   │       ├── L02_NeonLedger.unity
│   │       ├── L03_Cartographer.unity
│   │       ├── L04_Ember.unity
│   │       └── L05_LastLight.unity
│   └── AddressableAssetsData/
├── Packages/
└── ProjectSettings/
```

---

## 9. Tools

| Purpose | Tool | Cost |
|---|---|---|
| Engine | **Unity Hub + Unity 6 LTS**, with **iOS Build Support** and **Android Build Support** modules (the Android SDK, NDK and Java come with it) | Free (Personal) |
| iOS builds | **Xcode** (Mac App Store) | Free |
| Code editor | **Visual Studio Code** (with the Unity extension) or **Rider** | Free / free non-commercial |
| Story writing | **Inky** | Free |
| 3D modeling (later) | **Blender** | Free |
| Textures (later) | Hand-painted in Blender / Krita, or Substance 3D Painter | Free / paid |
| Audio | Unity audio to start; **FMOD** later for adaptive music | Free / free indie tier |
| Version control | **Git + Git LFS** (GitHub private repo), or **Unity Version Control** | Free tiers |
| Testing on iPhone | Your iPhone + free Apple ID (short-term installs); **Apple Developer Program** for TestFlight and the App Store | $99 / year (when you need it) |
| Testing on Android | One mid-range Android phone; **Google Play Console** for testing tracks and release | $25 once (when you need it) |
| Performance | Unity Profiler, Xcode Instruments, Android GPU Inspector | Free |
| Tasks | Notion, Trello or HacknPlan | Free tiers |

---

## 10. Roadmap

> The detailed, week-by-week version of Phases 0 and 1 (including your first 7 days) is in **[START_HERE.md](START_HERE.md)**.

| Phase | What | Length (part-time ~15–20 h/week) |
|---|---|---|
| **0. Paper + text prototype** | All 5 levels playable in Ink; tabletop test of Level 1; learn Unity on the side | 6 weeks |
| **1. Level 1 vertical slice on phones** | Greybox Monsoon Run running on a real iPhone and Android phone, every core system working | 16 weeks |
| **Gate** | Is finding your own way fun *on a phone*? | Week 23 |
| **2. Level 1 to final quality** | Art, audio, story scenes, performance; **ship Level 1 as the free start of the app** (soft launch in a few countries) | 4–6 months |
| **3. Levels 2–5** | One level every 3–4 months, each released as a content update | 12–16 months |
| **4. Ports** | PC (Steam) and Nintendo Switch from the same project | 3–6 months |

### Release shape: free to start, one-time unlock
1. **Free download** including the prologue and Level 1.
2. **One in-app purchase** unlocks the rest of the journey. No ads, no energy timers, no loot boxes.
3. Levels 2–5 arrive as **downloads inside the app** (Addressables), which keeps the first install small.
4. Alternatively, pitch the Level 1 build to **subscription catalogs** (Apple Arcade, Google Play Pass, Netflix Games), which sometimes fund premium story games.

---

## 11. Team

| Role | Responsibility |
|---|---|
| Game Director / Writer | Vision, story, Ink, the letter |
| Unity Developer (C#) | Core systems, touch controls, performance, store builds |
| Level Designer | Path graphs, landmarks, trials, chapter pacing |
| 3D Artist (stylized, mobile) | Environments and props within mobile budgets |
| Character Artist / Animator | Stylized characters, facial blendshapes, animation |
| Audio Designer / Composer | Audio landmarks, the Relay Song, haptic design |
| QA | Device testing across iPhone and Android tiers |

**Solo path:** Phase 0 + Phase 1 are realistic for one person. Use Starter Assets, ProBuilder and stylized asset packs, and ship Level 1 first.

---

## 12. Technical Risks

| Risk | Mitigation |
|---|---|
| Too slow or too hot on mid-range Android | Test on a **low-end Android from week 1 of Phase 1**; quality tiers; 30 fps lock; weather hides distance |
| Download too big | Level 1 only in the install; later levels via Addressables (On-Demand Resources on iOS, Play Asset Delivery on Android) |
| Touch controls feel clumsy | Start from Starter Assets; context buttons; generous aim/interaction assist; playtest only on phones |
| Players get interrupted constantly | Autosave on every Waystation **and** whenever the app goes to the background; chapter recaps on resume |
| **Players play muted** (very common on mobile) | Sound is used for navigation, so show **visual sound captions by default when the phone is muted** |
| Journal auto-sketch on mobile | A simple fog-of-war grid painted into a texture; the finger-drawing layer is a second texture |
| Branching narrative bugs | All story logic in Ink with automated playthrough tests |
| Save across 5 levels and devices | One small versioned save file (tokens, lines, endings, Echo IDs); optional iCloud / Google Play cloud save |
