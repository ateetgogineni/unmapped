# UNMAPPED: 1-Month Plan (Compact Edition)
*Build a complete, playable 5-level game in 30 days with Godot and free AI tools*

---

## 1. The Short Answer

**The full design** (5 large levels, 5 paths and 3 Kits each, 4 endings each, store-ready quality) is still a 1–2 year project, even with AI.

**The Compact Edition can be done in about 30 days:** all 5 levels playable start to finish on phones, good-looking stylized art, narration and music, ready for beta testers.

It needs two things:
- **You work about 6–8 hours a day** (testing, generating art, reviewing).
- **We accept the cuts in section 3.**

Getting into the app stores adds **about 3–4 weeks of polish** after the month.

| Goal | Odds |
|---|---|
| Level 1 finished within the month | Very likely |
| All 5 compact levels playable within the month | Realistic, but tight |
| Store-ready within the month | No: add 3–4 weeks |

The full design (5 paths, 4 endings, full voice) can come back later as free updates after launch.

---

## 2. Example Calendar

If you start on **Monday 19 October 2026**:

| Milestone | Day | Date |
|---|---|---|
| Setup done | Day 0 | Mon 19 Oct |
| Walking around a test street on your phone | Day 3 | Thu 22 Oct |
| Level 1 playable start to end (rough shapes) | Day 7 | Mon 26 Oct |
| Speed test on a cheap Android phone (decides whether Godot stays) | Day 9 | Wed 28 Oct |
| **Level 1 finished** | Day 12 | Sat 31 Oct |
| Level 2 done | Day 16 | Wed 4 Nov |
| Level 3 done | Day 20 | Sun 8 Nov |
| Level 4 done | Day 24 | Thu 12 Nov |
| **Whole game playable** | Day 27 | Sun 15 Nov |
| **Beta builds** (Android internal testing + iPhone TestFlight) | Day 30 | Wed 18 Nov |
| Polish and store submission | Weeks 5–8 | 19 Nov – 16 Dec |
| **Soft launch** (Level 1 free in a few countries) | | About mid-December 2026 |

---

## 3. What We Cut for the Compact Edition

| | Full design | Compact Edition |
|---|---|---|
| Level size | 30–45 min, 0.5–1.5 km² | **15–20 min, about 200×200 m** |
| Paths per level | 5 | **3**: main road, shortcut, dead end with an Echo |
| Kits | 3, each with its own routes | 3, but they change **items, dialogue and one shortcut** |
| Endings | 4 per level | **2 per level**, plus the full Relay Letter finale |
| Story scenes | 3D cutscenes | **Illustrated story panels** (Gemini art; looks premium) |
| Voice | Every character voiced | **Narrator (Iris) voiced**; other characters get painted portraits and text |
| Engine | Unity | **Godot**: everything is plain text, so Claude can build most of it directly |
| Later (month 2) | | In-app purchase, cloud save, PC/Switch, other languages |

**Rule:** nothing new gets added until Day 27.

---

## 4. The Art Plan

Gemini and ChatGPT make excellent **2D images**, but they **can't make 3D models**. So the art splits two ways.

### Pure 2D art (Gemini / ChatGPT)
- Story panels, character portraits, Kit cards, journal pages
- Menus, sky backdrops, seamless textures
- App icon and store screenshots

### 3D world (built in steps)
1. Gemini makes a concept image of the object.
2. **Hunyuan3D** (free, runs on your Mac) turns it into a 3D model.
3. Claude cleans the model up in **Blender**.
4. It goes into Godot.

### Characters
Start from free, pre-rigged CC0 models (Quaternius) and repaint them with Gemini-made textures. AI-generated 3D characters still come out rough.

### Keeping one consistent style
- **Day 1:** generate about 15 style frames and pick one look.
- Every later image uses that picture as a reference.
- In Godot, one shared stylized shader plus the weather (rain, fog, snow) hides small mismatches between assets.

### Image budget
| | Number |
|---|---|
| Final images needed (whole game) | About 300 |
| Total tries including retries | About 600 |
| Gemini free app | About 20 a day (≈600 a month) + about 2 a day of the top "Pro" model |
| ChatGPT free | About 3 a day |
| Draw Things (on your Mac) | Unlimited: backup for textures and variations |
| Optional: Google AI Pro, 1 month (~$20) | About 100 Pro images a day: the best way to speed up the art |

Free-app Gemini images may carry a small visible watermark. Free limits change often, so check each tool's current terms.

---

## 5. What to Download, and How Claude Connects

Already on your Mac: Homebrew, Git, Node, Chrome. Python is old (3.9), but `uv` fixes that.

### Step 1: Terminal (main apps)
```
brew install --cask godot blender android-studio
```
```
brew install uv git-lfs openjdk@17
```

### Step 2: Mac App Store
- **Xcode** (needed for iPhone builds, about 15 GB)
- **Draw Things**

### Step 3: Free accounts
- Google (Gemini)
- ChatGPT
- Adobe (for **Mixamo**)
- **Tripo** (300 free credits a month)

### How each tool connects
| Tool | Cost | Used for | How Claude connects |
|---|---|---|---|
| **Godot** | Free | The game engine | Directly: edits files, runs builds from the terminal, and uses a **Godot MCP** add-on (runs the game, takes screenshots, simulates taps) |
| **Blender** | Free | Cleaning and exporting 3D models | **Blender MCP** add-on: Claude controls Blender directly (includes free Poly Haven assets) |
| **Hunyuan3D 2.1** (Mac version) | Free, unlimited | Image → 3D model, 2–5 min each | Claude installs and runs it locally (about a 12 GB download) |
| **Gemini / ChatGPT** | Free tiers | Concept art, panels, UI, textures | **Free route:** you paste Claude's prompts and drop results into `Unmapped/ArtInbox/`. **Direct route:** a Gemini API key you put in a `.env` file yourself (about $10–30 total); Claude never handles the key |
| **Draw Things** | Free | Unlimited image generation on your Mac | You turn on its local API mode; Claude calls it from scripts |
| **Tripo** (backup to Hunyuan3D) | Free credits | Image → 3D on the web | Through its MCP bridge, with a key you add yourself |
| **Mixamo** | Free | Rigging and animating characters | You upload files Claude prepares (about 5 min per character) |
| **Kokoro / Chatterbox** | Free, open source | Narrator voice, the final letter | Claude runs them locally |
| **ACE-Step** | Free, open source | Instrumental music | Claude runs it locally; free CC0 music libraries as backup |
| **Quaternius, KayKit, Kenney, Poly Haven, Freesound (CC0)** | Free | Characters, props, sound effects | Claude downloads and imports them |

---

## 6. The 30-Day Timeline

| Days | Dates (example) | Claude | You | Result |
|---|---|---|---|---|
| **0** (half a day) | Mon 19 Oct | Set up the Godot project, Git, both MCP bridges, Hunyuan3D, the voice tool | Run the installs, create the accounts | Everything connected |
| **1–3** | 20–22 Oct | Touch controls, camera, satchel and Kit choice (from `store.json`), Ink story engine, saving | Style frames → pick the look; character sheets | Walking around a test street on your phone |
| **4–7** | 23–26 Oct | Cargo and the Protect button with vibration, journal, clock, menus matching the mockups; shortened Ink scripts for all 5 levels | Level 1 concept images | **Level 1 playable start to end** (rough, untextured shapes) |
| **8–12** | 27–31 Oct | Level 1 art, flood water and rain effects, lighting, music, narration. **Day 9: speed test on a cheap Android phone** | Story panels; test on your phone every day | **Level 1 finished** |
| **13–16** | 1–4 Nov | Level 2: Neon Ledger | Level 2 art | Level 2 done |
| **17–20** | 5–8 Nov | Level 3: The Cartographer (Ezra follows you) | Level 3 art | Level 3 done |
| **21–24** | 9–12 Nov | Level 4: Ember | Level 4 art | Level 4 done |
| **25–27** | 13–15 Nov | Level 5: Last Light, plus the final letter in the couriers' voices | Level 5 art; 3–5 testers | **Whole game playable** |
| **28–30** | 16–18 Nov | Bug fixes, speed tuning, icon, screenshots, builds | Testers; sign up to both stores | **Beta builds:** Android internal testing + iPhone TestFlight |

Level 1 gets 12 days because it builds every system. Levels 2–5 reuse those systems, so they get about 4 days each.

### Your daily rhythm (about 6–8 hours)
| Time | Task |
|---|---|
| 2–3 h | Generate art with Claude's prompts |
| 1 h | Test the latest build on your phone |
| 1 h | Review and give feedback |
| Rest | Image → 3D runs, Mixamo uploads, testers |

---

## 7. After the Month (Weeks 5–8)

| Weeks | Dates | Work |
|---|---|---|
| 5–6 | 19 Nov – 2 Dec | Fixes from tester feedback, speed on low-end phones, the one-time unlock purchase, captions for muted phones |
| 7–8 | 3 – 16 Dec | Store listings, screenshots, trailer, privacy policy, store submission |
| Launch | About mid-December 2026 | Soft launch: Level 1 free in a few countries |

---

## 8. Cost

| Item | Cost |
|---|---|
| All the tools above | **$0** |
| Optional: Google AI Pro for 1 month, or the Gemini API | About $20 |
| Store accounts (only at the end) | Apple $99 a year, Google $25 once |
| A cheap Android test phone, if you don't have one | About $150–250 |

**Licensing:**
- Avoid **free Suno or Udio** music: their free tiers don't allow commercial use.
- Free Meshy and Tripo models require credit. Claude keeps a `CREDITS.md` file listing every asset.

---

## 9. Biggest Risks

| Risk | What we do |
|---|---|
| **16 GB MacBook Air runs out of memory or slows down** | Don't run Hunyuan3D, Blender and Godot at the same time; run 3D generation in batches while you're away (a fanless Air slows on long runs) |
| **Art styles don't match** | One style frame as the reference for every image + one shared shader in Godot |
| **AI 3D characters look rough** | Use free rigged CC0 characters, repainted with Gemini textures; use AI 3D for props and buildings |
| **Too slow on cheap Android phones** | Day 9 speed test; if Godot fails, switch to Unity having lost only about 2 weeks |
| **Whether it's fun can't be generated by AI** | Test on your phone every day; testers from Day 25 |
| **Adding features** | Nothing new until Day 27 |
| **Free limits change** | Draw Things and Hunyuan3D run on your Mac with no limit |

---

## 10. How to Start

- [ ] Tell Claude **"go"** (with Godot)
- [ ] Run the two `brew` commands in section 5
- [ ] Install Xcode and Draw Things from the Mac App Store
- [ ] Create the free accounts: Google, ChatGPT, Adobe (Mixamo), Tripo
- [ ] Choose the art route: **free** (you paste prompts) or **about $20** (faster; Claude can generate some art directly)
- [ ] Make sure you have an iPhone and an Android phone for testing

---

## Sources
- [Gemini image limits by plan (2026)](https://ai.zenken.co.jp/en/post/gemini-image-guide/)
- [Nano Banana Pro free limit cut](https://www.androidauthority.com/gemini-3-pro-high-demand-free-tier-limit-3620382)
- [Gemini API image pricing](https://blog.laozhang.ai/en/posts/gemini-image-generation-free-limit-2026)
- [ChatGPT free image limits 2026](https://www.cometapi.com/how-many-images-can-you-create-with-chatgpt-free-in-2026/)
- [Best free AI 3D generators 2026](https://www.3daistudio.com/blog/best-free-ai-3d-model-generators-2026)
- [Hunyuan3D 2.1 on Mac (MPS)](https://raw.githubusercontent.com/VladimirTalyzin/hunyuan3d-2.1-mac/main/README.md)
- [Blender MCP](https://github.com/ahujasid/blender-mcp)
- [Tripo MCP](https://glama.ai/mcp/servers/@VAST-AI-Research/tripo-mcp/blob/7e8ec9eeb751e38f7bd1955f9df961c2676c5e38/README.md)
- [Godot MCP servers guide 2026](https://www.strayspark.studio/blog/godot-mcp-setup-claude-code-2026)
- [Mixamo and alternatives 2026](https://app.cinevva.com/guides/free-character-animations-rigging)
- [Draw Things](https://apps.apple.com/app/draw-things/id6444050820)
- [Free AI music and licensing](https://learn.traeai.com/t/ai-engineering/phases/06-speech-and-audio/09-music-generation)
- [Open-source TTS guide 2026](https://tts.ai/blog/open-source-text-to-speech-guide-2026/?lang=ti)
