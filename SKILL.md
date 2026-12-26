---
name: wani-stats
description: End-to-end production guideline and technical workflow for WaniCoded (@wanicoded) — high-contrast Cyber Acid football educational motion graphic videos (facts, history, tactics, stats, H2H, standings) for Surabaya, Indonesia, and world football using Remotion, Node.js, FFmpeg, and Whisper with user-provided VO.
---
# WaniCoded (`@wanicoded`) — Official Production Skill (`wani-stats`)

Official guideline for producing **9:16 vertical** educational & entertaining football motion graphic videos (unique facts, history, tactics, stats, head-to-head, standings) for **WaniCoded (`@wanicoded`)**, covering **Surabaya, Indonesia, and World football**, synced to a user-provided Voice Over (VO).

## 1. Brand Identity & Visual System — "Cyber Acid"
- **Account / Watermark:** `WaniCoded` (`@wanicoded`) — tagline vibe: *"Football, Decoded."*
- **Format:** `1080 × 1920` (9:16 vertical), `30 fps` (or `60 fps` for ultra-smooth 2.5D camera sweeps).
- **Vibe:** Dark-mode tactical broadcast × AI/JARVIS investigation × modern editorial sports poster.
- **Base Canvas (60%):** Obsidian Black (`#000000`) → Deep Carbon (`#0A0D10`).
- **Tactical Surface / Depth (30%):** Dark carbon-emerald (`#040D07` → `#0A1406`) for 3D pitch scenes, or darkened/vignetted real photography.
- **Dynamic Accents (10% — match narrative emotion):**
  - **Acid Volt (`#39FF14`):** Default signature — facts, tactics, positive stats, active highlights, Surabaya identity.
  - **Metallic Gold (`#D4AF37`):** History, trophies, classic eras, legends.
  - **Crimson Red (`#FF2E55`):** Danger, red cards, injuries, tactical gaps, controversy, derby tension.
  - **Amber Yellow (`#FFC400`):** Warnings, yellow cards, transition markers.
- **Typography Ink:** Pure White (`#FFFFFF`) for headlines/subtitles; Cool Ash (`#A3B1C6`) for telemetry/micro labels.
- **1 Hero Glow Rule:** Apply subtle glow to at most ONE hero element per frame (e.g., giant numeral or active tactical vector) so neon stays elegant and sharp.

## 2. Sporty Typography Stack
- **Display / Callouts / Giant Numbers:** `Barlow Condensed` (Black Italic) — fallback `Oswald` / `Teko`.
- **Subtitles & Short Copy:** `Plus Jakarta Sans` or `Space Grotesk` (Bold).
- **Telemetry / HUD / Table Data:** `JetBrains Mono` (always use `tabular-nums` for scores, minutes, years, standings).
- **Outro Retro 8-Bit Font:** `Press Start 2P` or `Silkscreen` (used exclusively for the trademark terminal outro).

## 3. Anti-Card Layout Rules & Persistent HUD
- **Anti-Card Rule:** Never enclose all stats in bordered rectangles. Max **1 bordered element per frame** (typically only the subtitle pill or a single focus highlight). Float numbers, labels, and data directly over dark space or photography.
- **Z-Depth Layering:** Background → Watermark/Giant Number → Cutout Subject/Photo → Data/Radar/Vectors → Subtitle.
- **Persistent Top HUD:**
  - Left: Minimal `WANICODED` mark/badge (dot Acid Volt `#39FF14` + `WANICODED`).
  - Right: Active chapter pill (`• DATA MUSIM`, `• TAKTIK`, `• HEAD TO HEAD`, `• KLASEMEN`, `• INVESTIGASI`).
  - Under header: Segmented chapter progress bar.
- **Subtitle Safe Zone (~76–82% height):** Translucent dark pill (`rgba(0,0,0,0.82)`), 2–4 words per beat, highlight only **1–2 keywords** in the active accent color.
- **No Repeat Rule:** Never use the same layout archetype twice in a row.

## 4. The 10 Layout Archetypes (Select by VO Narrative)
1. **3D Tactical Pitch:** Dark upper callout zone + tilted perspective pitch (`rotateX`), 3D player pucks with `• NAME` pills, dashed tactical zones, animated curved passing vectors. *(Use for formations, movement, goals, pressing traps.)*
2. **Radial Emblem:** Faint circular crest watermark → giant hero number behind subject cutout → borderless stats orbiting radially + thin breakdown row at bottom. *(Use for legends, all-time records, milestone numbers.)*
3. **Open Ring Gauge & Anchor Ribbon:** Selective-color photo (B&W face/bg, colored jersey) + 3–4 open circular arc gauges + 1 bold horizontal anchor ribbon crossing behind torso. *(Use for season ratings, captain/defender/GK profiles.)*
4. **Forensic Callout Connectors:** Hollow outlined comparison numbers on top + centered full-body subject/stadium/object + 2–4 90° elbow connector lines with target rings pointing to key areas. *(Use for injuries, VAR/referee controversies, stadium anatomy, investigations.)*
5. **Asymmetric Giant Type Stack:** Borderless 40/60 split; 3 colossal stacked italic numbers on the left, cutout subject on the right overlapping/pointing toward the stats. *(Use for 3-second opening hooks, triple-stat summaries.)*
6. **Full-Bleed Action Photo + Radar Web:** Darkened full-bleed action photo + editorial title top-left + translucent 5–6 sided radar polygon directly over photo with floating vertex stats. *(Use for single-match stats, player style profiles.)*
7. **Mirror Dual-Face H2H + Chevron Bars:** Two half-cropped faces (left/right edges, monochrome/tinted) + dual-directional chevron meter bars radiating from center metric labels + name/outlined jersey number/crest anchors. *(Use for head-to-head matchups, club/player/era duels.)*
8. **Action Top + Tug-of-War Split Bars:** Action photo upper half fading into black + proportional 2-color tug-of-war bars floating directly on the dark gradient + compact corner-reticle scoreboard (`┌ ┐ └ ┘`). *(Use for match stat wraps: possession, xG, shots, cards.)*
9. **Authority Portrait + Compact Form Grid:** Upper 55% portrait fading smoothly into dark + crest at transition seam + bold title + symmetrical 2-row grid of compact result chips (competition tag + opponent crest + color-coded score strip). *(Use for unbeaten runs, last 5–10 match form, tournament journeys.)*
10. **Giant Title Behind Hero + Borderless Table:** Super-tall condensed title behind subject's head/arm + borderless floating table (`#`, crest, name, right-aligned stat). Highlight **ONLY the 1 focus row** with a solid accent bar. *(Use for league standings, top scorers, FIFA rankings, all-time lists.)*

## 4B. Mandatory Semantic Motion Icons & Visual Metaphors
- **Never rely solely on the main photo.** Always pair key concepts, stats, and narration beats with **animated SVG icons, vector illustrations, or expressive kinetic typography** matching the scene's core meaning (e.g., use `lucide-react` / custom crisp SVGs + Remotion animation):
  - *Juara / Trofi / Era Emas:* Animated **Trophy / Crown / Star** (`#D4AF37` gold gleam/shine sweep).
  - *Gol / Tembakan / Akurasi:* **Football / Target Reticle / Net ripple**.
  - *Kecepatan / Momentum / Pressing:* **Lightning Bolt / Speedometer / Directional Chevrons**.
  - *Kartu / Pelanggaran / Kontroversi:* **3D Flipping Red/Yellow Card**, **Whistle**, **Warning Triangle**.
  - *Cedera / Fisik:* **Medical Cross / ECG Heartbeat Line**.
  - *Waktu / Menit Krusial:* **Animated Stopwatch / Ticking Clock**.
  - *Rekor / Kenaikan / Penurunan:* **Draw-on Rising/Falling Trend Arrow**, **Flame**, **Rank Badge**.
  - *Lokasi / Stadion / Sejarah:* **Map Pin / Compass / Stadium Silhouette / Archive Stamp**.
- **No-Photo Scene Standard:** Whenever a narration beat has **no photo**, do NOT leave an empty dark frame. Make **bold kinetic typography + semantic motion icon(s) + subtle data micro-graphics** the main hero so the screen stays visually rich and engaging.

## 5. Creative Motion, Camera & Narrative Pacing Rules
- **Parallax Layering:** Distinct scroll/drift multipliers — background (`0.3×`), giant numerals/watermarks (`0.6×`), subject cutout (`1.0×`), foreground telemetry/vectors/icons (`1.25×`).
- **Smooth Zoom In / Out:** Subtle Ken Burns (`1.0 → 1.08`) or targeted zoom-in toward a photo hotspot, tactical zone, icon, or key stat.
- **2.5D / 3D Camera Moves:** Animate CSS/Remotion `perspective`, `rotateX`, `rotateY`, and `translateZ` across flat 2D layers/images to inspect data dynamically without needing 3D models.
- **Creative Micro-Motion (Zero Static Slides):** Every scene must stay alive with purposeful motion — SVG stroke draw-ons (`stroke-dashoffset`), odometer number roll-ups, shine sweeps across trophy/gold badges, card flips, pulsing target rings, subtle radar sweeps, or light film grain/ambient particle drift.
- **Broadcast Springs & Easing:** Crisp, energetic motion (`spring({ damping: 14, stiffness: 140 })`) for key reveals; smooth ease-out curves for camera drifts; avoid sluggish linear motion.
- **Narrative-Matched Pacing (Dynamic Rhythm):**
  - **Hook / Hype / Fakta Mengejutkan:** Fast pace (1.5–2.5s per visual beat), punchy zooms, crisp pops/glitches.
  - **Taktik / Penjelasan Data:** Medium steady pace (3–5s), clean sequential draw-ons so viewers can digest lines & numbers effortlessly.
  - **Sejarah / Momen Emosional / Klimaks:** Slower dramatic pace, gentle push-in, subtle light sweep, and brief visual breathing room right before the payoff.
- **VO Synchronization:** Align every scene transition, icon pop, counter roll-up, radar draw, forensic line, and subtitle highlight directly to VO timing beats (`words.json`).

## 6. Intro Policy & Trademark Outro Bumper ("Terminal Shutdown" ≤ 4.0s)
- **No Fixed Intro:** Opening seconds always depend on the episode's narrative hook.
- **Mandatory Trademark Outro (`4.00s` exact / `120 frames @ 30fps`, right after main content ends):**
  1. **`0.00–0.65s` (frames 0–19):** Slight zoom-out & dim of final content frame while an **8-bit pixel mouse cursor** glides to and clicks the top-left `WANICODED` watermark/logo *(SFX: subtle `swoosh` + crisp `click`)*.
  2. **`0.65–1.00s` (frames 20–30):** Retro **8-bit Matrix/Acid Volt (`#39FF14`) terminal password box** pops open on obsidian `#000000` with blinking block caret *(SFX: retro terminal `blip`)*.
  3. **`1.00–2.25s` (frames 31–67):** **`WANICODED`** types out rapidly (~0.13s/char) in `Press Start 2P` / `Silkscreen` font *(SFX: mechanical keyboard keystrokes per letter)*.
  4. **`2.25–2.55s` (frames 68–76):** Crisp **mechanical `ENTER` key press** (`thock/clack` + subtle digital confirm chirp) + 2–3 frame `#39FF14` flash and `> CONFIRMED` status.
  5. **`2.55–3.55s` (frames 77–106):** **CRT / TV Tabung Power-Off** — screen collapses vertically (`scaleY: 1 → 0.015`) into a glowing horizontal line, shrinks horizontally (`scaleX: 1 → 0`) into a center dot, then vanishes *(SFX: authentic CRT shutdown `zap` + soft low `pop`)*.
  6. **`3.55–4.00s` (frames 107–120):** Pure `#000000` tail hold for clean audio decay and smooth looping.

## 7. Audio Design & Dynamic Mixing
- **UI & Data SFX:** `swoosh` (transitions/parallax), `progress tick` (loading bars/counters/chapters), `ping` / `tring` (callout/radar nodes/forensic targets), `boom` (sub-bass hit on big stats/hooks/red cards).
- **Football SFX:** `supporter cheering` (goals/wins/stadium hype), `boo` (controversy/mistakes/derby tension), `kick` / ball thump (impact reveals/shot stats), and authentic **football whistle** (intro kick-off, key turn, full-time outro).
- **Outro SFX:** `mouse click`, `terminal blip`, `mechanical keyboard typing`, `heavy ENTER key`, `CRT TV power-off`.
- **Background Music (BGM):** Sporty / investigative / epic theme matching the episode's mood.
- **Dynamic Volume Automation:**
  - VO dominant and crisp (final mix normalized to `-14 LUFS`).
  - Duck BGM smoothly to `-18 to -24 dB` under active speech; swell to `-12 dB` during pauses, intro hooks, and outro transitions.
  - Layer SFX cleanly at `-8 to -14 dB` so they add punch without masking speech.

## 8. Asset Sourcing & Smart Fallback
- Prioritize official club websites/social links provided by the user, plus web/Google search using narrative-specific keywords (or clean screenshots when needed) and any user-provided Drive folder.
- **No-Photo Fallback:** If a real photo is unavailable or low quality, NEVER force a bad image. Pivot to:
  1. Club/competition **logo/emblem** integrated into tactical grid/radar visuals, OR
  2. **Kinetic Typography & Narrative/Data Blocking** as the main hero layer.

## 9. Technical Pipeline (Lean & Zero-Overlap)
- **Primary Stack:** **Whisper + Remotion (React + TypeScript) + Node.js + FFmpeg**. *(HyperFrames intentionally excluded to avoid framework overlap — Remotion covers 100% of our reusable 10-layout series templates and trademark outro.)*
- **Whisper (Auto-Caption & Word Timing):** Generate accurate word-level timestamps (`assets/vo/words.json`) from the user's VO to drive 2–4 word subtitle pills, keyword highlights, counter roll-ups, camera punches, and SFX placement. Prefer **`faster-whisper`** (fast & accurate for Bahasa Indonesia football terms) or **`@remotion/install-whisper-cpp`** (native Remotion helper).
- **Remotion:** Deterministic `1080×1920` rendering for all 10 layouts, parallax, 2.5D camera sweeps, SVG telemetry/radar/pitch animations, beat-synced subtitles, and the 4s CRT terminal outro.
- **Node.js:** Project orchestration, timeline JSON generation/validation from `words.json`, and batch rendering scripts.
- **FFmpeg:** Audio mixing, dynamic BGM ducking envelope, SFX placement, `loudnorm` (`-14 LUFS`), image grading, and final MP4 encoding (`H.264`, `yuv420p`).
- **Standard Folder Structure:**
  `assets/vo/` (including `words.json`), `assets/photos/`, `assets/logos/`, `assets/sfx/`, `assets/bgm/`, `src/scenes/`, `src/components/`, `timeline.json`, `out/final.mp4`.
