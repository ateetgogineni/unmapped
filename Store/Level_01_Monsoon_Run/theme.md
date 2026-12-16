# Level 1 — MONSOON RUN

| | |
|---|---|
| **Cargo** | 6 vials of liquid antivenom in a hospital cooler |
| **Setting** | The Vellora Delta (fictional, South Asian–inspired) during a monsoon flood |
| **Start → Destination** | Ambara District Hospital (west bank) → Nadikarai village (east, across the river) |
| **Time** | 3:00 PM → 11:00 PM (soft deadline) |
| **Theme** | **Duty**: *What do we owe people we've never met?* |
| **First-run playtime** | 60–90 minutes |
| **Store data** | [store.json](store.json) |

---

## Logline

The river has swallowed the roads. A nine-year-old girl in a cut-off village has been bitten by a viper. The hospital has six vials of antivenom, a cooler of melting ice, and you.

---

## Setting & Atmosphere

- **Ambara town:** half-submerged market streets, tin roofs, a temple tank, a colonial-era railway, coconut groves and mangroves along the river.
- **Weather:** heavy monsoon rain, lightning, power cuts at dusk. **The water rises over the evening**, and paths close as it does.
- **Palette:** saturated green, mud brown, saffron, tarp blue; at night, lightning white and torch yellow.
- **Audio landmarks:** the temple bell (Temple Hill), the relief camp loudspeaker (the hill school), the horn of the stranded goods train (the railway), frogs getting louder near the mangroves.
- **Visual landmarks:** the hospital water tower (start), the white temple tower (Temple Hill), the broken bridge, and the **North Star** of the level: Nadikarai's **red-and-white radio mast**, visible from any rooftop or embankment.

---

## Prologue (cinematic, ~3 min)

> **IRIS (V.O.):** *Every delivery begins with a story. This one begins with rain.*

1. Rain hammers Ambara's tin roofs. Brown water creeps up the hospital steps.
2. Inside, the generator coughs and dies. **Nurse Leela** opens the antivenom fridge by torchlight: six vials left.
3. The radio crackles from Nadikarai. It's **Paati Saroja**, the village healer: *"Meena… a viper… her leg is swelling. Please."*
4. **Dr. Fernandes:** *"No ambulance can cross. The bridge is gone."* Silence.
5. A pair of hands lifts the cooler: *"I'll go."* (Face hidden until the Pack Reveal.)
6. Leela packs ice and scribbles a note: *"East past the temple tank. The old railway might still be above water. Before midnight."* Then she hands over a yellowed envelope sealed with red wax: *"And this. A woman left it this morning. She said it goes with whoever goes next."* Out in the corridor, an old woman with a satchel watches from a bench.
7. > **IRIS (V.O.):** *No map could help them now. Water doesn't read maps.*

---

## The Store

### Core items (every Kit)
| Item | Purpose |
|---|---|
| **Hospital Cooler Box** *(cargo)* | 6 vials, ice packs, a stick-on thermometer strip |
| **Nurse Leela's Note** *(clue)* | Vague, partly smudged directions |
| **Relay Envelope** | The sealed letter that travels through every level |
| **Courier's Journal** | Universal: sketches what you see |

### Choose a Kit → who you become

| Kit | Protagonist | Strengths (tags) | Native route | Personal stake |
|---|---|---|---|---|
| **The Pharmacist's Apprentice** | **Kavya**, 19, pharmacy student who works nights at the hospital | MEDICAL · AUTHORITY · PROTECT | Relief Camp Road (her Hospital ID gets her onto the army boat) | She packed the vials and blames herself that there are only six |
| **The Delivery Rider** | **Raju**, 24, food-delivery rider who knows every alley | SPEED · SOCIAL · BARTER | Drowned Market alleys (by scooter) | Meena's older brother is his co-worker |
| **The Boatman's Daughter** | **Selvi**, 16, grew up on the river | WATER · SURVIVAL · PROTECT | The River (by coracle) | Her father is stranded at the broken bridge |

The full item lists are in [store.json](store.json).

---

## The Cargo: Cold Chain

| Rule | Value |
|---|---|
| Vials | **6**. A full course for Meena needs **4 viable vials** |
| Starting temperature | 4 °C |
| Safe | ≤ 8 °C |
| Warm | 8–12 °C: each vial counts as **half** a dose |
| Spoiled | > 12 °C: vial is useless |
| Ice melt | +1 °C every ~25 real minutes; **×2** in direct sun or near fire; **×0.5** wrapped in a wet cloth (an old trick a tea-stall owner teaches you) |
| Ice refills | Fish-market ice stall, Ice-Wala Banerjee's generator fridge (expensive), the army camp |
| Shock | Hard falls, crashes and rough water can crack a vial. Padding (towel, fishing net, poncho) lowers the risk |
| Protect verb | Hold to shield the cooler from sun and bumps; slows you down |
| Diegetic UI | Thermometer strip glows blue → amber → red; you hear vials clink on impact |

---

## Path Map

```
                         ┌──────────────────────────────┐
                         │  AMBARA DISTRICT HOSPITAL    │ START (west bank)
                         └──────────────┬───────────────┘
      ┌──────────────┬──────────────────┼──────────────────┬──────────────────┐
      ▼              ▼                  ▼                  ▼                  ▼
 (P1) HIGHWAY   (P3) DROWNED       (P5) RELIEF        (P4) THE RIVER     (D1) TEMPLE HILL
  EMBANKMENT      MARKET            CAMP ROAD          coracle / boat      ✗ dead end
      │         (rooftops after       │                     │              Echo: "The Priest
      ▼           5 PM)               ▼                     │               Who Stayed"
  COLLAPSED          │            HILL SCHOOL               │                    │
   BRIDGE            ▼            army boat (8 PM only)     │          reveals ▼ secret
  ✗ no rope      TEMPLE TANK ──────┐  │                     │       (S1) FERRY ROPE
  ✓ rope climb       │             │  │                     │        hand-ferry line
      │              ▼             │  │                     │        across the river
      │      (P2) OLD RAILWAY ◄────┘  │                     │              │
      │       trestle over river      │                     │              │
      ▼              ▼                ▼                     ▼              ▼
  ┌─────────────────────────────────────────────────────────────────────────────┐
  │                      FAR BANK (east): COCONUT GROVES                        │
  └─────────────────────────────┬───────────────────────────────────────────────┘
                                │            (D2) MANGROVE CUT ✗ loops back
                                ▼
                     ┌──────────────────────┐
                     │  NADIKARAI VILLAGE   │ DESTINATION (radio mast)
                     └──────────────────────┘
```

---

## The Paths

### P1 — The Highway Embankment *(conditional)*
- **What it is:** the raised national highway, the only dry road out of town, jammed with stranded trucks and families sheltering under tarps.
- **How you find it:** it's obvious; everyone points you to it. *"Take the highway, it's dry!"*
- **Trials:** a lorry driver offers a ride for cash or barter; a shoving crowd at the jam; it ends at the **collapsed bridge**.
- **At the bridge:** Selvi's father (or **Anwar the fisherman's** brother in other Kits) is stranded on a broken span. With **rope** you can climb across the gap (risky for the vials) **and** rescue him, after which Anwar takes you the rest of the way by motorboat, the fastest finish in the level.
- **Without rope:** dead end for you. Echo: the bridge crowd's stories, and the rumor that "the old ferry rope at the temple still holds."
- **Lesson:** the obvious road is everyone's road.

### P2 — The Old Railway Line *(true path, slow and steady)*
- **What it is:** a raised colonial-era railway running east over a long trestle bridge. A goods train sits stranded on it.
- **How you find it:** Leela's note; the train's horn; walking along the temple tank.
- **Trials:** snakes driven up onto the gravel; a missing section of trestle (balance over the rails); the **Joseph family** trapped in a flooded carriage (help them onto the roof: −20 min, but they give you a **towel** and a **tyre inner tube**). After 9 PM the trestle partly floods and you have to wade.
- **Outcome:** reaches the far bank reliably. The longest route, so ice management matters.

### P3 — The Drowned Market *(dynamic hub)*
- **What it is:** Ambara's old market, knee-deep at first and roof-deep later. Washing lines, people on rooftops, floating crates.
- **Trials:** after **5 PM** the ground floor is impassable and you go **rooftops only**; after **6:30 PM** the power fails and **looters** appear who think the cooler holds cash. **Ice-Wala Banerjee** sells ice from his generator fridge at triple price (pay, barter or steal; stealing gets his shop looted later).
- **Outcome:** a crossroads. It leads to the temple tank (→ Railway) or the ghat (→ River). Raju's scooter can ride the alleys before 5 PM.

### P4 — The River *(true path, fast and risky)*
- **What it is:** straight across the swollen Vellora by coracle or boat.
- **How you get on it:** Selvi's coracle; or persuade **Anwar** (he'll take you after you rescue his brother at the bridge, or for a large payment); or the army boat from P5.
- **Trials:** strong current (it gets stronger after 7 PM); floating debris; a whirlpool by the bridge pillars; darkness after dusk. Rough water risks cracking vials.
- **Outcome:** the fastest route. Selvi (Expert WATER) sees safe water lines in her journal.

### P5 — The Relief Camp Road *(true path via the army boat; moral crossroads)*
- **What it is:** up the hill road to the high school, now a relief camp. **Captain Rathore** runs one army rescue boat across the river, leaving **at 8 PM only**.
- **Trials:** a crowd and a queue; Rathore only lets on medical staff (**Kavya's Hospital ID** works, or bluff with SOCIAL, or barter). Others who lie and get caught are **held for 30 minutes** (Detour).
- **The moral moment:** **Old Velu**, a farmer, was bitten by a snake two hours ago. The camp doctor begs for **2 vials**. Give them and you'll have exactly 4, with no margin for a single crack or a warm cooler.
- **Outcome:** the boat drops you near the far bank. Safe, but you must be there by 8 PM.

### D1 — Temple Hill *(dead end → Echo → secret)*
- The note's "shortcut over Temple Hill" is underwater past the temple steps.
- **Echo: "The Priest Who Stayed."** The old temple priest refused to leave. He shares tea and tells you about Meena's family. He gives you a **brass temple lamp** and reveals the **old hand-ferry rope** still strung across the river at the temple's riverside steps.

### D2 — The Mangrove Cut *(dead end; false shortcut)*
- On the far bank, a tempting path through the mangroves that **loops back** in the fog. Frogs get louder, lights disappear.
- **Echo: "The Children's Raft."** A raft of village kids' toys and a school slate with *"Meena"* chalked on it. It tells you you're close, and how to read the village's direction from the radio mast.

### S1 — The Ferry Rope *(secret path)*
- Unlocked by the D1 Echo. A thick hand-ferry rope across the river at the temple's riverside steps.
- Use a **float** (tyre inner tube, coracle, or the empty kerosene drum at the temple) and pull yourself across hand over hand. **Protect** keeps the cooler dry.
- Fast and quiet, and the only way across after 9 PM that doesn't need a boat.

---

## The Soft Clock

| Time | What changes |
|---|---|
| 3:00 PM | Start. Market streets knee-deep. Light rain. |
| 5:00 PM | **Water +1:** market ground floors impassable, rooftops only. The highway jam gets worse. |
| 6:30 PM | Dusk. **Power fails.** Looters in the market. |
| 7:00 PM | **River current strengthens.** Mangrove fog rises. |
| 8:00 PM | **Army boat leaves** the relief camp (one trip). |
| 9:00 PM | Railway trestle partly floods; wading needed. |
| 11:00 PM | **Soft deadline.** Meena's condition becomes critical. |

---

## Characters

| Name | Role |
|---|---|
| **Nurse Leela** | Packs the cooler; gives the note and the envelope |
| **Dr. Fernandes** | Hospital doctor; sets the stakes |
| **Paati Saroja** | Nadikarai's healer, keeping Meena alive |
| **Meena**, 9 | The girl bitten by a viper |
| **Anwar** | Fisherman with a motorboat; his brother is stuck at the bridge |
| **Ice-Wala Banerjee** | Black-marketeer selling ice from a generator fridge |
| **Captain Rathore** | Army officer at the relief camp; strict, fair |
| **Old Velu** | Farmer bitten by a snake at the camp |
| **The Joseph family** | Stranded in the goods train |
| **The Temple Priest** | Stayed behind; gives the Echo and the secret |
| **The woman with the satchel** | Glimpsed at the hospital (Iris) |

---

## Moral Choices

1. **Velu's vials:** give 2 vials to save a stranger now, and gamble Meena's margin.
2. **The Joseph family:** spend 20 minutes helping, or walk past.
3. **Ice-Wala:** pay, barter or steal.
4. **Anwar's brother:** risk the vials climbing the broken bridge to save him.
5. **Lie to Rathore:** claim to be hospital staff without proof.

---

## Endings

A **viable vial** = intact and ≤ 12 °C. Warm vials (8–12 °C) count as half a dose.

| Ending | Conditions | Outcome |
|---|---|---|
| **Two Lives** *(best)* | Velu saved (gave him 2 vials, or Kavya stabilized him with her Medical Satchel) **and** arrived with 4 safe-cold vials before 11 PM | Meena and Velu both recover. The village lights lamps along the embankment for you. |
| **Full Course** | ≥ 4 viable doses before 11 PM | Meena recovers fully. |
| **Thin Line** | 2–3 viable doses, or arrival 11 PM–1 AM | Meena survives but with a lasting limp. |
| **Too Late** | < 2 doses, or after 1 AM | Meena is airlifted at dawn; her fate is left unknown (resolved in Level 5). |

**Epilogue (the Wake):** the Joseph family, Banerjee's shop, Anwar's brother and Velu each get a beat, depending on your choices.

---

## Relay Handoff

At a faded red postbox outside Nadikarai's school, the courier opens the envelope's flap just enough to add one line, then drops it in.

### Relay Token (choose one you qualify for)
| Token | Condition | Use in Level 5 |
|---|---|---|
| **Meena's Drawing** | Two Lives or Full Course | Big Resolve boost; a powerful thing to show Maren |
| **The Empty Cooler Box** | Always | Floats: carry it across the flooded rail tunnel; sit on it to rest |
| **Brass Temple Lamp** | Found the Temple Hill Echo | Light in fog; can flash the old lamp code |

### Letter line (choose one you qualify for)
- *"The water took every road, so we made new ones."* (any ending)
- *"I carried cold through the heat. Some love looks like that."* (Full Course / Two Lives)
- *"I gave away what I needed, and it was still enough."* (Two Lives, having given Velu the vials)
- *"I was late. I'm sorry. I still went."* (Thin Line / Too Late)

---

## Design Notes: What Level 1 Teaches

- **The North Star:** the radio mast; you always know *where*.
- **The Store matters:** rope, a float and an ID each open a different road.
- **Cargo care:** shade, ice, padding, the Protect verb.
- **Time closes doors:** the market floods, the boat leaves.
- **Dead ends pay:** Temple Hill leads to the secret ferry rope.
- **First moral weight:** Velu.
- **Tuning target:** ~70% of first-time players reach Nadikarai before 11 PM.
