---
name: wani-stats
description: End-to-end production guideline and technical workflow for WaniCoded (@wanicoded) — high-contrast Cyber Acid football educational motion graphic videos (facts, history, tactics, stats, H2H, standings) for Surabaya, Indonesia, and world football using Remotion, Node.js, FFmpeg, Whisper, and rembg subject cutouts with user-provided VO.
---
# WaniCoded (`@wanicoded`) — Official Production Skill (`wani-stats`)

Official guideline for producing **9:16 vertical** educational & entertaining football motion graphic videos (unique facts, history, tactics, stats, head-to-head, standings) for **WaniCoded (`@wanicoded`)**, covering **Surabaya, Indonesia, and World football**, synced to a user-provided Voice Over (VO).

## 1. Brand Identity & Visual System — "Cyber Acid"
- **Account / Watermark:** `WaniCoded` (`@wanicoded`) — tagline vibe: *"Football, Decoded."* Keep the account watermark **compact and unobtrusive** (`14–18px`).
- **Format:** `1080 × 1920` (9:16 vertical), `30 fps` (or `60 fps` for ultra-smooth 2.5D camera sweeps).
- **Vibe:** Dark-mode tactical broadcast × AI/JARVIS investigation × modern editorial sports poster.
- **Base Canvas (60%):** Obsidian Black (`#000000`) → Deep Carbon (`#0A0D10`), frequently enriched with **full-bleed darkened/scrimmed photography** rather than empty black voids.
- **Tactical Surface / Depth (30%):** Dark carbon-emerald (`#040D07` → `#0A1406`) for 3D pitch scenes, or full-bleed real photography with a balanced black contrast scrim behind foreground cutouts and data.
- **Dynamic Accents (10% — match narrative emotion):**
  - **Acid Volt (`#39FF14`):** Default signature — facts, tactics, positive stats, active highlights, Surabaya identity.
  - **Metallic Gold (`#D4AF37`):** History, trophies, classic eras, legends.
  - **Crimson Red (`#FF2E55`):** Danger, red cards, injuries, tactical gaps, controversy, derby tension.
  - **Amber Yellow (`#FFC400`):** Warnings, yellow cards, transition markers.
- **Typography Ink:** Pure White (`#FFFFFF`) for headlines/subtitles; Cool Ash (`#A3B1C6`) for telemetry/micro labels.
- **Lighting, Shadows & Highlights (Broadcast Depth):**
  - **Volumetric Rim Light / Backlight Halo:** Place a soft radial accent glow behind transparent subject cutouts and hero numbers to separate foreground from background with studio-grade depth.
  - **Deep Layered Shadows:** Apply directional `drop-shadow` on transparent cutouts, club crests, and floating headlines so every Z-depth layer casts realistic separation.
  - **Specular Light Sweeps & Edge Highlights:** Run subtle animated light sheen/glint sweeps across metallic gold badges, anchor ribbons, headlines, and progress-bar leading edges.
  - **1 Hero Glow Rule:** Keep intense neon bloom focused on at most ONE primary hero element per frame so highlights look sharp and premium, never muddy.

## 2. Sporty Typography Stack & Mobile Legibility Scale
- **Display / Callouts / Giant Numbers:** `Barlow Condensed` (Black Italic) — fallback `Oswald` / `Teko`.
- **Subtitles & Short Copy:** `Plus Jakarta Sans` or `Space Grotesk` (Bold/ExtraBold).
- **Telemetry / HUD / Table Data:** `JetBrains Mono` (always use `tabular-nums` for scores, minutes, years, standings).
- **Outro Retro 8-Bit Font:** `Press Start 2P` or `Silkscreen` (used exclusively for the trademark terminal outro).
- **Mandatory Large Data Scale (9:16 Mobile Readability):**
  - **Giant Hero Numerals / Headlines:** `88–310px` (instant readability at a glance).
  - **Data Values / Scores / Match Chips / Table Rows:** `42–72px`.
  - **Telemetry Labels / Dates / Captions:** Minimum `22–28px` (bold, high contrast with subtle drop shadow over photos — never tiny `14–18px` data text).
  - **Account Watermark Only:** Keep small and clean (`14–18px`) so it never competes with content.

## 3. Anti-Card, Full-Bleed, Cutout & Selective Subtitle Rules
- **Anti-Card Rule:** Never enclose all stats in bordered rectangles. Max **1 bordered element per frame** (typically only the subtitle pill or a single focus highlight). Float numbers, labels, and data directly over dark space or full-bleed photography.
- **No Repetitive Top/Bottom Split:** Do NOT default to dividing every 9:16 frame into a top photo box and a bottom black half. Mix **full-bleed photography (`1080×1920`)** as either the vivid main highlight or a darkened contrast background (`brightness(0.30–0.65)` + directional gradient scrim) layered behind foreground cutouts and floating data.
- **Opening Hook (0–4s) Focal-Point Rule:** Never crop too far out or drown the opening hook in heavy black fades. Use **full-bleed, vivid, well-lit framing** focused tightly on the primary focal point (player, coach, club emblem, or key action matching the script) paired with a crisp foreground cutout and bold hero numbers.
- **Subject Cutout Rule (No Raw Photo Boxes):** Avoid trapping people/portraits inside rectangular boxes or portrait frames with their raw photo backgrounds. Use **`rembg`** to extract **transparent PNG cutouts** (person, face, player, trophy, vehicle) and compose them directly into the animated layout with Z-depth layering (behind/in front of giant numerals, watermarks, radar webs, or 3D pitches). Apply smooth bottom `mask-image: linear-gradient(...)` alpha fades on waist/torso edges so cutouts blend seamlessly.
- **Z-Depth Layering:** Full-Bleed Scrimmed Background → Rim Light / Backlight Halo → Watermark/Giant Number → Transparent Cutout Subject (with deep shadow) → Data/Progress Bars/Radar/Vectors/Motion Icons → Selective Subtitle.
- **Persistent Top HUD:**
  - Left: Compact `WANICODED @wanicoded` mark (`14–18px`, Acid Volt `#39FF14` dot).
  - Right: Active chapter pill (`• DATA MUSIM`, `• TAKTIK`, `• HEAD TO HEAD`, `• KLASEMEN`, `• INVESTIGASI`).
  - Under header: Segmented chapter progress bar.
- **Selective Subtitle Rule (~78–82% height):** Translucent dark pill (`rgba(0,0,0,0.85)`), 2–4 words per beat, highlight only **1–2 keywords** in the active accent color. **Do NOT subtitle every spoken phrase when giant kinetic typography or hero data already conveys that exact beat on screen** (e.g., colossal opening numbers, giant scoreboards, rapid-fire recap titles, or climax badges). Use subtitles selectively for spoken narrative context so the frame stays clean and non-redundant.
- **No Repeat Rule:** Never use the same layout archetype twice in a row.

## 4. The 10 Layout Archetypes (Select by VO Narrative)
1. **3D Tactical Pitch:** Full-bleed scrimmed stadium/player cutout + tilted perspective pitch (`rotateX`), 3D player pucks or club crests with `• NAME` pills, dashed tactical zones, animated curved passing vectors. *(Use for formations, movement, goals, pressing traps, matchday showdowns.)*
2. **Radial Emblem:** Full-bleed darkened stage backdrop + faint rotating circular crest watermark → giant hero number behind **transparent subject cutout** → large borderless stats orbiting radially + thin breakdown row at bottom. *(Use for legends, all-time records, milestone numbers, award winners.)*
3. **Open Ring Gauge & Anchor Ribbon:** Full-bleed darkened action backdrop + **transparent cutout subject** + 3–4 large open circular arc gauges + 1 bold horizontal anchor ribbon crossing behind/below torso. *(Use for season ratings, captain/defender/GK profiles, career milestones.)*
4. **Forensic Callout Connectors:** Hollow outlined comparison numbers on top + centered transparent full-body subject/stadium/object cutout + 2–4 90° elbow connector lines with target rings pointing to key areas. *(Use for injuries, VAR/referee controversies, stadium anatomy, investigations.)*
5. **Asymmetric Giant Type Stack:** Full-bleed vivid action backdrop + contrast scrim on text side; 3 colossal stacked italic numbers on the left, **transparent foreground player/coach cutout** on the right overlapping/pointing toward the stats. *(Use for 0–4s opening hooks, triple-stat summaries.)*
6. **Full-Bleed Action Photo + Radar Web:** Darkened full-bleed action photo + editorial title top-left + **transparent subject/trophy cutout** + translucent 5–6 sided radar polygon with large floating vertex stats. *(Use for single-match stats, player style profiles, award sweeps.)*
7. **Mirror Dual-Face H2H + Chevron Bars:** Full-bleed darkened event backdrop + two **transparent person/face cutouts** (left/right, monochrome/tinted for outgoing vs. glowing for active) + animated dual-directional chevron/progress bars + big name/number anchors. *(Use for head-to-head matchups, club/player/era duels, leadership transitions.)*
8. **Full-Bleed Action + Tug-of-War Split Bars:** Full-bleed vivid match action photo fading smoothly only at the lower data zone + compact corner-reticle scoreboard (`┌ ┐ └ ┘`) + animated proportional 2-color tug-of-war progress bars with glowing leading edges & large readable labels. *(Use for match stat wraps: scorelines, possession, xG, shots, cards.)*
9. **Authority Cutout + Compact Form Grid:** Full-bleed darkened match backdrop + **transparent portrait cutout** with smooth bottom alpha fade + club crest & bold title + symmetrical 3×3 or 2-row grid of borderless color-coded result strips (date, opponent, big score). *(Use for unbeaten runs, winless streaks, last 5–10 match form, tournament journeys.)*
10. **Giant Title Behind Hero + Borderless Table:** Super-tall condensed title behind **transparent subject cutout** + borderless floating table (`#`, crest, name, right-aligned large stat). Highlight **ONLY the 1 focus row** with a solid accent bar. *(Use for league standings, top scorers, FIFA rankings, all-time lists.)*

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

## 5. Creative Motion, Per-Layer Animation, Shake & Progress Bar Rules
- **Per-Layer Independent Motion (Never Just Per-Scene):** Animate EVERY layer separately with staggered timing and distinct trajectories:
  - **Background Photo Layer (`0.3×`):** Continuous smooth Ken Burns zoom-in/out (`1.0 → 1.12`) or subtle pan.
  - **Giant Watermark / Hero Number Layer (`0.6×`):** Punchy slide-in, scale-slam (`1.25 → 1.0`), or odometer roll-up.
  - **Transparent Cutout Subject Layer (`1.0×`):** Independent slide-in from side/bottom + subtle zoom-in/push-in + parallax drift relative to the background.
  - **Foreground Data / Icons / Bars Layer (`1.25×`):** Staggered spring pops (`4–8 frame` offsets), SVG stroke draw-ons (`stroke-dashoffset`), and specular highlight sweeps.
- **Impact Camera Shake (Efek Bergetar):** Apply a crisp, damped micro-shake (`translateX` / `translateY` `±6–14px` + `±0.6°` tilt decaying over `6–10 frames`) whenever **primary hero data, shock stats, scores, red cards, or major narrative twists** slam onto screen — always synchronized with a punchy `boom` or `impact` SFX.
- **Animated Progress Bars (Mandatory Whenever Bars Appear):** Any scene involving bars (tug-of-war split bars, chevron comparison meters, stat bars, timeline progress, countdown bars) MUST animate dynamically from `0% → target%` with:
  - Smooth spring/eased fill growth + animated **leading-edge bright highlight / glowing tip** + subtle diagonal shimmer sweep across the filled bar,
  - Synced odometer percentage/value roll-up at the bar label, and
  - Dedicated **progress-bar SFX** (rapid crisp `tick`/`ratchet` ticks during fill + `ding`/`lock` or `thump` when the bar locks at its target value).
- **2.5D / 3D Camera Moves:** Animate CSS/Remotion `perspective`, `rotateX`, `rotateY`, and `translateZ` across flat 2D layers/images to inspect data dynamically without needing 3D models.
- **Broadcast Springs & Easing:** Crisp, energetic motion (`spring({ damping: 13, stiffness: 165 })`) for key reveals; smooth ease-out curves for camera drifts; zero static slides.
- **Narrative-Matched Pacing (Dynamic Rhythm):**
  - **Hook / Hype / Fakta Mengejutkan:** Fast pace (1.5–2.5s per visual beat), punchy zooms, impact shakes, crisp pops/glitches.
  - **Taktik / Penjelasan Data:** Medium steady pace (3–5s), clean sequential per-layer draw-ons so viewers digest lines & numbers effortlessly.
  - **Sejarah / Momen Emosional / Klimaks:** Slower dramatic pace, gentle push-in, rim-light shimmer sweep, and brief visual breathing room right before the payoff.
- **VO Synchronization:** Align every scene transition, per-layer slide/zoom, impact shake, progress bar fill, icon pop, counter roll-up, and selective subtitle highlight directly to VO timing beats (`words.json`).

## 6. Intro Policy & Trademark Outro Bumper ("Terminal Shutdown" ≤ 4.0s)
- **No Fixed Intro:** Opening seconds always depend on the episode's narrative hook (must obey the 0–4s full-bleed focal-point rule).
- **Mandatory Trademark Outro (`4.00s` exact / `120 frames @ 30fps`, right after main content ends):**
  1. **`0.00–0.65s` (frames 0–19):** Slight zoom-out & dim of final content frame while an **8-bit pixel mouse cursor** glides to and clicks the top-left `WANICODED` watermark/logo *(SFX: subtle `swoosh` + crisp `click`)*.
  2. **`0.65–1.00s` (frames 20–30):** Retro **8-bit Matrix/Acid Volt (`#39FF14`) terminal password box** pops open on obsidian `#000000` with blinking block caret *(SFX: retro terminal `blip`)*.
  3. **`1.00–2.25s` (frames 31–67):** **`WANICODED`** types out rapidly (~0.13s/char) in `Press Start 2P` / `Silkscreen` font *(SFX: mechanical keyboard keystrokes per letter)*.
  4. **`2.25–2.55s` (frames 68–76):** Crisp **mechanical `ENTER` key press** (`thock/clack` + subtle digital confirm chirp) + 2–3 frame `#39FF14` flash and `> CONFIRMED` status.
  5. **`2.55–3.55s` (frames 77–106):** **CRT / TV Tabung Power-Off** — screen collapses vertically (`scaleY: 1 → 0.015`) into a glowing horizontal line, shrinks horizontally (`scaleX: 1 → 0`) into a center dot, then vanishes *(SFX: authentic CRT shutdown `zap` + soft low `pop`)*.
  6. **`3.55–4.00s` (frames 107–120):** Pure `#000000` tail hold for clean audio decay and smooth looping.

## 7. Bold Audio Design, Expressive SFX & Dynamic Mixing
- **VO Dead-Air Trimming:** Trim excessively long silences (`>0.55s`) using smooth `15ms` cosine crossfades to keep vertical pacing tight, while **strictly preserving intentional dramatic pauses, question intonations, and emphasis beats**.
- **Bold & Expressive SFX Policy:** Be confident and generous with SFX — every meaningful visual motion should have tactile audio feedback so the video feels alive and broadcast-grade:
  - **Transitions & Layer Slides:** Punchy `whoosh` / `swoosh` / `riser` on every scene cut and major cutout/ribbon slide-in.
  - **Progress Bars & Counters:** Rapid crisp `progress tick` / `ratchet` series synchronized to bar fill frames + crisp `lock/ding` at completion.
  - **Data Impacts & Shake Beats:** Heavy sub-bass `boom` / `cinematic impact` paired with every camera micro-shake, big number slam, twist reveal, or red card.
  - **Micro-Motion & UI Accents:** Sharp `ping` / `pop` / `tring` on radar nodes, forensic connectors, badge reveals, and icon pops.
  - **Football SFX:** `supporter cheering` (goals/wins/stadium hype), `boo` (controversy/mistakes/derby tension), `kick` / ball thump (impact reveals/shot stats), and authentic **football whistle** (intro kick-off, key turn, full-time outro).
  - **Outro SFX:** `mouse click`, `terminal blip`, `mechanical keyboard typing`, `heavy ENTER key`, `CRT TV power-off`.
- **Background Music (BGM):** Sporty / investigative / epic theme matching the episode's mood.
- **Dynamic Volume Automation:**
  - VO dominant and crisp (final mix normalized to `-14 LUFS`).
  - Duck BGM smoothly to `-18 to -24 dB` under active speech; swell to `-12 dB` during pauses, intro hooks, and outro transitions.
  - Mix SFX boldly and clearly at **`-6 to -12 dB`** so transitions, progress bars, and impact shakes feel genuinely tactile without masking speech.

## 8. VO Workflow, Asset Sourcing & Smart Fallback
- **VO Input:** User provides the externally generated VO file (`.mp3` / `.wav` or Google Drive link).
- **Photo Sourcing:** Prioritize official club websites/social links provided by the user, plus web/Google search using narrative-specific keywords (or clean screenshots when needed) and any user-provided Drive folder. Always visually inspect downloaded photos and cutouts before rendering.
- **No-Photo Fallback:** If a real photo is unavailable or low quality, NEVER force a bad image. Pivot to:
  1. **Semantic Motion Icon / Vector Illustration** (trophy, whistle, ball, stadium silhouette, map pin, flipping card, etc.), OR
  2. Club/competition **logo/emblem** integrated into tactical grid/radar visuals, OR
  3. **Kinetic Typography & Narrative/Data Blocking** as the main hero layer.

## 9. Technical Pipeline (Lean & Zero-Overlap)
- **Primary Stack:** **Whisper + `rembg` (Pillow) + Remotion (React + TypeScript) + Node.js + FFmpeg**. *(HyperFrames intentionally excluded to avoid framework overlap — Remotion covers 100% of our reusable 10-layout series templates, semantic motion icons, and trademark outro.)*
- **Whisper (Auto-Caption & Word Timing):** Generate accurate word-level timestamps (`assets/vo/words.json`) from the trimmed VO using **`faster-whisper`** (with PCM decode fallback if PyAV conflicts).
- **`rembg` + Pillow (Subject Cutouts):** Automatically isolate foreground people, players, coaches, trophies, and vehicles into transparent PNGs (`public/cutouts/`) for clean Z-depth compositing without rectangular photo boxes.
- **Remotion:** Deterministic `1080×1920` rendering for all 10 layouts, per-layer parallax/zoom/slide, impact camera shakes, glowing progress bars, rim lighting & light sweeps, animated SVG icons, selective beat-synced subtitles, and the 4s CRT terminal outro. Inspect keyframe stills (`remotion still`) before full render. For long videos on CPU VMs, render muted video in ~500-frame chunks (`--frames=a-b --muted --image-format=jpeg`) and concatenate + mux audio via FFmpeg to avoid timeouts.
- **FFmpeg:** Audio mixing, dynamic BGM ducking envelope, bold SFX placement, `loudnorm` (`-14 LUFS`), and final MP4 encoding (`H.264`, `yuv420p`, `-movflags +faststart`).
- **Delivery:** Upload final MP4 to Google Drive via `gdrive` (when connected) and attach to Project Resources so the user can stream/download full `1080×1920` quality directly.
- **Standard Folder Structure:**
  `assets/vo/` (including `words.json`), `assets/photos/`, `assets/logos/`, `assets/sfx/`, `assets/bgm/`, `public/cutouts/`, `src/scenes/`, `src/components/`, `src/data/timeline.ts`, `out/final.mp4`.
