# START HERE: How to Begin Building *Unmapped* (iOS + Android)
*A step-by-step plan from today to a playable Level 1 on real phones.*

---

## 0. The Big Picture

Don't start with art, store pages or five levels. Start by proving that the **core idea is fun on a phone**:

> **"Choosing your own road, with no map, carrying something that matters, is exciting, even on a small screen."**

Prove that cheaply first, then build it in 3D.

```
 WEEK 0        WEEKS 1–6                       WEEKS 7–22                       WEEK 23
 ───────       ─────────────────────────       ─────────────────────────────    ─────────
 SETUP    ──►  PHASE 0: PAPER + TEXT       ──► PHASE 1: LEVEL 1 ON PHONES   ──► THE GATE
 tools,        prototype (story, paths,        (Unity greybox running on an     Is it fun
 Git           store, endings)                 iPhone + an Android phone)       on a phone?
               + learn Unity on the side
```

These timings assume **~15–20 hours a week**. Full-time, halve them. With only ~8 hours a week, double them.

---

## 1. Your Machine, Right Now

| | Your Mac | Verdict |
|---|---|---|
| Model | MacBook Air (fanless) | ✅ Fine for the whole mobile project. Long builds and light bakes slow down as it warms; see the tips below. |
| Chip | Apple M5 (10-core CPU, 8-core GPU) | ✅ Great for Unity mobile development |
| RAM | 16 GB | ✅ Enough for the **whole** mobile project |
| Free disk | 334 GB | ✅ Plenty (Unity + Xcode + Android tools ≈ 60–80 GB) |
| Git | Installed | ✅ |
| Homebrew | Installed | ✅ |
| Git LFS | **Missing** | Install on Day 1 |
| Xcode (full app) | **Missing** (only command-line tools) | Install on Day 1. **Required to build for iPhone.** |
| Inky (Ink editor) | **Missing** | Install on Day 1 |
| Unity Hub + Unity 6 | **Missing** | Install on Day 1 |

**Good news:** for a mobile game **you don't need to buy a PC at all**. iPhone games can *only* be built on a Mac, and yours is strong enough.

### Keeping a fanless MacBook Air fast with Unity
- Close Chrome tabs and other heavy apps; open Xcode only when building for iPhone.
- Check Activity Monitor → Memory: if Memory Pressure is often yellow or red, close apps.
- Plug in and keep the laptop on a hard surface during long sessions.
- Unity: *Project Settings → Editor → Enter Play Mode Options*, turn off domain reload for near-instant Play.
- Android test builds: use the **Mono** scripting backend while developing, **IL2CPP** only for release.
- Use the free **Unity Remote 5** app to test touch controls without a full build.
- Bake lighting at low quality during greybox; run final bakes overnight.
- Keep 50 GB+ free; clear Unity's `Library` folder and Xcode's build cache now and then.
- *Later (optional):* a Mac with fans and 24–32 GB RAM speeds up late-production builds and bakes. Not needed to start.

### Phones to test on
| Device | Why | When |
|---|---|---|
| **An iPhone** (yours, or a family member's) | Test iOS builds. A free Apple ID lets you install your own builds for 7 days at a time. | Week 7 |
| **A cheap-to-mid Android phone** (~$150–250, 4 GB RAM) | Most of the world plays on phones like this. If it runs well here, it runs well everywhere. | Week 7 |

---

## 2. Your First 7 Days

### Day 1: Install everything
- [ ] Install Git LFS (needed for big game files later):
  ```bash
  brew install git-lfs
  ```
  ```bash
  git lfs install
  ```
- [ ] **Xcode** from the Mac App Store (large; start it first).
- [ ] **Unity Hub** from *unity.com* (free Unity account). In Unity Hub, install the **latest Unity 6 LTS** with these modules ticked:
  - ✅ **iOS Build Support**
  - ✅ **Android Build Support** (plus **OpenJDK** and **Android SDK & NDK Tools**)
- [ ] **Visual Studio Code** with the **Unity** extension, for writing C#.
- [ ] **Inky**, the free Ink story editor, from inkle's website: *inklestudios.com/ink*.
- [ ] Put the `Unmapped` folder under version control:
  ```bash
  cd ~/Desktop/Projects/Unmapped && git init && git add . && git commit -m "Unmapped: design docs"
  ```
  Then create a **private** repository on GitHub and push it.

### Day 2: Learn Ink basics (2–3 hours)
- [ ] Read the first sections of inkle's **"Writing with Ink"** guide (linked from the Inky site): knots, choices, diverts, variables.
- [ ] Open Inky, paste the **starter script in §7** below, and press play. You now have a playable first scene of Level 1.
- [ ] Play it on your phone screen size: does the text feel right in short, thumb-sized chunks?

### Day 3: Draw Level 1 on paper
- [ ] On a big sheet (A3), draw the path map from [Level 1's theme](Store/Level_01_Monsoon_Run/theme.md): start, destination, the 5 paths, crossings, 2 dead ends, the secret.
- [ ] Mark the **North Star** (the radio mast) and every **landmark**. On a phone, landmarks must be **big and bold**, so circle the ones that would still read on a small screen.
- [ ] Divide the level into **3–4 chapters** and mark where each Waystation (autosave) sits.

### Day 4: Make the Store as cards
- [ ] Turn every item in [Level 1's store.json](Store/Level_01_Monsoon_Run/store.json) into an index card: name, tags, uses.
- [ ] Make 3 Kit piles (Kavya / Raju / Selvi) and a "world pickups" pile.
- [ ] Use coins or tokens for **ice**, a d6 or tokens for **vials**, and a phone timer for the **clock**.

### Day 5: Tabletop playtest
- [ ] One friend plays the **courier**. You play **the world**: describe only what they can *see and hear*. Never show them the map.
- [ ] **Mobile twist:** stop the game every ~20 minutes, as if their bus arrived. When you restart, give a one-line "Previously…" recap as Iris. Does the recap get them back in quickly?
- [ ] **Watch and write down:** Where did they hesitate? Did they enjoy being unsure? Did their Kit change how they thought? Did a dead end feel rewarding?
- [ ] Play again with a different Kit. Did it feel different?

### Day 6: Your first hour in Unity
- [ ] Start Unity's free **"Unity Essentials"** pathway on *learn.unity.com*.
- [ ] Create a project from the **Universal 3D (URP)** template and import Unity's free **Starter Assets – Third Person** package. Press Play and walk around.

### Day 7: Review
- [ ] Write the **5 most important things** you learned from the tabletop test.
- [ ] Update `Store/Level_01_Monsoon_Run/theme.md` with what you're changing.
- [ ] Commit to Git.

---

## 3. Phase 0: Paper and Text Prototype (Weeks 1–6)

**Goal:** the whole game exists as **playable text** before any 3D work. The Ink scripts aren't thrown away; the real game uses them through inkle's Unity plugin.

### Folder to create
```
Unmapped/
└── Prototype/
    ├── ink/
    │   ├── main.ink               ← includes all levels; holds Relay variables
    │   ├── level01_monsoon_run.ink
    │   ├── level02_neon_ledger.ink
    │   ├── level03_cartographer.ink
    │   ├── level04_ember.ink
    │   └── level05_last_light.ink
    └── playtests/
        └── notes_YYYY-MM-DD.md    ← one file per playtest session
```

### Week by week
| Week | Build | Done when… |
|---|---|---|
| **1** | Tabletop test of Level 1 (Days 3–5 above), twice | You've watched 2+ people play and have notes |
| **2** | **Level 1 in Ink**: prologue, Pack Reveal (3 Kits), all 5 paths as knots, clock and cooler as variables, Velu's choice | You can reach Nadikarai by at least 3 different routes |
| **3** | Level 1: dead ends with Echoes, the secret Ferry Rope, all 4 endings, Relay handoff, **chapter breaks** | Every ending is reachable; playtested with 3 people |
| **4** | **Levels 2 and 3 in Ink** (rougher: main paths, key choices, endings) | Each level is playable start to finish |
| **5** | **Levels 4 and 5 in Ink**; Level 5 reads the tokens and lines chosen earlier | The final letter shows the player's own 4 lines |
| **6** | Full playthrough with 3–5 people, then revise | You've fixed the top 10 problems and "locked" the story spine |

**Tip:** Inky can export to a web page, so testers can play the text prototype **on their own phones** in a browser. That's real mobile feedback from day one.

### What to measure in every playtest
| Question | Good sign |
|---|---|
| Did they get lost **and enjoy it**? | They talk about landmarks ("let's go back to the water tower") |
| Did the Kits feel different? | They want to replay with another Kit |
| Were dead ends worth it? | They mention an Echo afterwards without being asked |
| Did the cargo create tension? | They react out loud when the cooler warms up |
| Do chapters fit real life? | They stop at a chapter end, not in the middle |
| Would they pay to continue after Level 1? | They ask "what's in the letter?" |

### Phase 0 exit checklist
- [ ] All 5 levels playable in Ink, start to finish
- [ ] At least 8 different people have played Level 1 (some on their phones)
- [ ] At least 3 people have played all 5 levels
- [ ] The end of Level 1 makes people want the rest (this is where the unlock will sit)
- [ ] `theme.md` and `store.json` files updated to match what you learned

---

## 4. Learn Unity in Parallel (Weeks 1–6, ~4–6 h/week)

Learn by building **tiny pieces of Unmapped**. Each exercise is a small scene. **Build to your phone as early as exercise 1**, because finding setup problems early saves weeks later.

| # | Exercise | Unity skills you learn | Becomes… |
|---|---|---|---|
| 1 | Walk the Starter Assets character around, **then build it to your iPhone and an Android phone** with on-screen joystick | Editor, scenes, Build Settings, Xcode build, Android build | The courier, on a phone |
| 2 | Pick up a box and carry it in both hands | GameObjects, colliders, parenting to a hand bone | The cooler |
| 3 | A "temperature" number that rises every few seconds and shows on screen | C# scripts, variables, `Update`, UI text | Cargo condition |
| 4 | A gate that opens **only** if your satchel contains "Rope" | `List<T>`, ScriptableObjects, triggers | Conditional paths |
| 5 | Water that rises at a set time and blocks a street | Coroutines, animation, Shader Graph basics | Dynamic paths |
| 6 | Load `store.json` into ScriptableObjects | Unity's Newtonsoft JSON package, editor scripts | The Store |
| 7 | Hold a big on-screen "Protect" button: move slower, temperature rises slower, phone vibrates on a bump | UI buttons (pointer down/up), Input System, vibration | The Protect verb |
| 8 | Show an Ink scene on screen with tappable choice buttons | inkle's **Ink Unity Integration** | All dialogue |
| 9 | Draw on a texture with your finger | Touch input, render textures | The journal |
| 10 | A 20-second cutscene of rain over a rooftop | Timeline, Cinemachine, Particle System | The prologue |

**Free learning sources:**
- **Unity Learn** (*learn.unity.com*): "Unity Essentials", then "Junior Programmer" (teaches C#)
- **Unity's official YouTube channel**: URP, Shader Graph, Cinemachine, mobile optimization
- **inkle's "Writing with Ink"** guide and the **Ink Unity Integration** docs on GitHub

---

## 5. Phase 1: Level 1 on Phones (Weeks 7–22)

**Goal:** a playable **greybox** of Monsoon Run (simple grey shapes, no final art) **running on a real iPhone and a real Android phone**, with every system working.

### Setup (start of week 7)
- New Unity project **`UnmappedGame`** (Universal 3D / URP template), using the folder layout in [TECH_PLAN.md §8](TECH_PLAN.md).
- Git LFS tracking for large files (models, textures, audio), plus a standard Unity `.gitignore`.
- Packages: Starter Assets – Third Person, Input System, Cinemachine, ProBuilder, AI Navigation, Ink Unity Integration.
- Quality settings: 30 fps target, a "Low" profile for the cheap Android phone.

### Eight two-week sprints
| Sprint | Weeks | Build | Done when… |
|---|---|---|---|
| **1** | 7–8 | Courier movement with **touch controls**: walk, run, climb low walls, **wade**. **Builds running on both phones.** | You can move through a flooded test street on both phones |
| **2** | 9–10 | **Satchel** (8 slots, drag items with a finger), items imported from `store.json`, **Kit selection screen** | Picking a Kit gives you the right items |
| **3** | 11–12 | **Cooler cargo**: temperature, 6 vials, shock cracks, ice refill, **Protect button**, **haptics**, glowing thermometer strip | You can *feel* a vial crack through the phone |
| **4** | 13–14 | **Greybox Ambara** in ProBuilder: hospital, market, highway, railway, river, relief camp, Temple Hill, far bank, Nadikarai; the radio mast. **First performance check on the cheap Android.** | Every path is walkable at 30 fps on the cheap Android |
| **5** | 15–16 | **Soft clock** + **dynamic paths** (market floods at 5 PM, army boat leaves at 8 PM) + **Detours** + **chapters with autosave** (including when the app is backgrounded) | Close the app mid-chapter, reopen it, and you're right where you were |
| **6** | 17–18 | **Ink integration** (Leela, Rathore, Velu, the priest, directions as dialogue) + **journal**: auto-sketch + finger drawing + Iris's "Previously…" recap | Talking to NPCs runs your Phase 0 Ink scripts |
| **7** | 19–20 | Rides (scooter, coracle), rope bridge, ferry rope, **all 4 endings**, Relay handoff + a placeholder "Continue the journey" unlock screen | Every ending can be reached on a phone |
| **8** | 21–22 | Performance and battery pass, bug fixing, **playtest on phones with 5–8 new people** | Testers finish the level without you explaining anything |

**Rule for Phase 1:** if something isn't needed to answer *"Is finding your own way fun on a phone?"*, it waits.

---

## 6. The Gate (Week 23): Decide What Comes Next

| Question | If YES | If NO |
|---|---|---|
| Is finding your own way fun **on a phone**? | Continue | Fix navigation: bigger landmarks, camera framing, Gentle Guide |
| Do the touch controls feel comfortable? | Continue | Rework the layout, add assists |
| Steady 30 fps on the cheap Android, no overheating in 20 min? | Continue | Optimize before adding anything |
| Do the 3 Kits feel like different people? | Continue | Strengthen Kit-specific routes and dialogue |
| Did 70% of testers reach Nadikarai before 11 PM? | Continue | Tune the clock, add landmarks |
| Did testers want to know what happens next? | Continue | Strengthen Level 1's ending hook |

**If the answers are mostly yes:**
1. **Join the stores:** Apple Developer Program ($99/year) for TestFlight, Google Play Console ($25 once) for testing tracks. Apply for Apple's **Small Business Program** (15% fee instead of 30%).
2. **Bring Level 1 to final quality:** art, audio, voice, story scenes.
3. **Build an audience:** a devlog (short vertical clips of the flood rising, finger-drawn journals, the flame in the blizzard) on TikTok, YouTube Shorts and Instagram. Open **Google Play pre-registration** and **App Store pre-orders** as soon as you have good screenshots.
4. **Soft launch** Level 1 (free) in a few countries to test retention and the unlock rate before the worldwide launch.
5. **Pitch** the Level 1 build to subscription catalogs (Apple Arcade, Google Play Pass, Netflix Games) and publishers. Recruit your first partner (a **3D artist** if you code, a **Unity developer** if you design and write).

---

## 7. Starter Ink Script (paste into Inky on Day 2)

A tiny but real start of Level 1: the prologue, the Pack Reveal, the first junction, and Velu's choice. Expand it during Phase 0. Short lines read well on phones.

```ink
// level01_monsoon_run.ink — Unmapped, Level 1 text prototype
VAR kit = ""
VAR vials = 6
VAR temp = 4          // cooler temperature in °C (safe is 8 or below)
VAR minutes = 0       // minutes since 3:00 PM
VAR has_rope = false

-> prologue

=== prologue ===
Rain hammers the tin roofs of Ambara. Brown water creeps up the hospital steps.
The generator coughs and dies.
"Six vials," Nurse Leela whispers. "That's all we have. And Meena is across the river."
* [Lift the cooler] -> pack_reveal

=== pack_reveal ===
Leela hands you a bag. You open it. Who are you?
* [Kavya, the Pharmacist's Apprentice]
    ~ kit = "apprentice"
    Your hospital ID swings on its lanyard.
    -> hospital_steps
* [Raju, the Delivery Rider]
    ~ kit = "rider"
    Your scooter is parked by the gate, coughing in the rain.
    -> hospital_steps
* [Selvi, the Boatman's Daughter]
    ~ kit = "boatman"
    ~ has_rope = true
    Your father's coracle is tied to the railing. A coil of rope sits on your shoulder.
    -> hospital_steps

=== hospital_steps ===
{minutes >= 120: The market below is already roof-deep.}
Far to the east, through the rain, a red-and-white radio mast blinks. Nadikarai.
Cooler: {temp}°C. Vials: {vials}. Time: {minutes} minutes past 3 PM.
+ [Take the highway. Everyone says it's dry.] -> highway
+ [Follow Leela's note: east, past the temple tank.] -> temple_tank
+ {kit == "boatman"} [Push the coracle into the river.] -> river
+ [Climb the hill road to the relief camp.] -> relief_camp

=== highway ===
~ pass_time(40)
The embankment is jammed with stranded lorries. At the end, the bridge is simply gone.
{has_rope: You could climb the broken span with your rope.|Without rope, there's no way across.}
// TODO: rope climb, Anwar's brother, lorry driver barter
-> END

=== temple_tank ===
~ pass_time(30)
The temple tank has become a lake. Beyond it, the old railway embankment rises above the water.
// TODO: railway trestle, the Joseph family, Temple Hill dead end
-> END

=== river ===
~ pass_time(20)
The current grabs the coracle and spins it. You dig the paddle in and the far bank lurches closer.
// TODO: debris, whirlpool, vial-crack chance
-> END

=== relief_camp ===
~ pass_time(30)
The school on the hill is packed with families. On a bench, Old Velu's ankle has swollen black.
"Two vials," the camp doctor begs. "Please. He won't last the night."
* [Give him two vials]
    ~ vials -= 2
    You have {vials} left. Exactly enough, if nothing goes wrong.
    -> END
* [Hold on to them]
    You can't meet the doctor's eyes as you turn away.
    -> END

=== function pass_time(m) ===
~ minutes += m
~ temp += m / 25
```

---

## 8. Cost to Start

| Item | Cost | When |
|---|---|---|
| Unity 6 (Personal), Inky, Ink, Xcode, VS Code, Blender, Git | **Free** | Now |
| GitHub private repo | Free (Git LFS storage is limited; upgrade or use Unity Version Control later) | Now |
| A cheap-to-mid Android test phone | ~$150–250 | Week 7 |
| **Phase 0 + Phase 1 total** | **~$150–250** (just the Android phone) | |
| Apple Developer Program | $99 / year | After the Gate (TestFlight, App Store) |
| Google Play Console | $25 once | After the Gate |
| Later: art, music, voice actors | Plan once the team and scope are set | After the Gate |

---

## 9. Don't Do These Yet

- ❌ Make final art, buy asset packs, or record voice
- ❌ Add in-app purchases, analytics or any ad SDK (and never ads in the story)
- ❌ Build Levels 2–5 in 3D
- ❌ Polish menus, settings or the store page
- ❌ Test only in the Unity editor. **Real phones, every week.**
- ❌ Aim for open-world scale. One small, dense region is the target.

## ✅ Do These Every Week
- Build to **both** phones and play for 20 minutes
- Commit to Git
- Playtest with at least one person who hasn't played before
- Write playtest notes in `Prototype/playtests/`
- Update the design docs when something changes. They're your source of truth.
