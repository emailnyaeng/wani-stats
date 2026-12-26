# wani-stats — WaniCoded (`@wanicoded`)

Official guideline, sistem visual **Cyber Acid**, dan custom AI skill untuk produksi konten video motion grafis edukasi & hiburan **niche sepak bola** (fakta unik, sejarah, taktik, statistik, head-to-head, dan klasemen) dengan cakupan **Surabaya, Indonesia, dan Dunia**.

Dibangun dengan pipeline: **Whisper + `rembg` + Remotion + Node.js + FFmpeg**, disinkronkan per-kata dengan *Voice Over (VO)* dari kreator.

---

## Ringkasan Sistem (v2.0)
- **Brand:** `WaniCoded` (`@wanicoded`) — *Football, Decoded.*
- **Format:** `1080 × 1920` (9:16 vertikal), `30 fps` / `60 fps`.
- **Palette & Pencahayaan ("Cyber Acid"):**
  - Base: Obsidian Black (`#000000`) → Deep Carbon (`#0A0D10`) + latar foto **full-bleed** berkontras (*scrim*)
  - Accents: **Acid Volt (`#39FF14`)**, **Metallic Gold (`#D4AF37`)**, **Crimson Red (`#FF2E55`)**, **Amber Yellow (`#FFC400`)**
  - Broadcast Depth: Volumetric *rim light / backlight halo*, *layered drop-shadow*, dan *specular light sweep* pada elemen hero & ujung progress bar.
- **Cutout & Full-Bleed:** Ekstraksi subjek transparan via `rembg` + *alpha mask fade* (tanpa kotak latar foto) dan standar hook 0–4 detik terang tepat ke *focal point*.
- **Tipografi & Skala Mobile:** `Barlow Condensed` (Black Italic), `Plus Jakarta Sans`, `JetBrains Mono` (`tabular-nums`), dan `Press Start 2P` (outro). Data & telemetri diperbesar (`22–28px+` hingga `310px`), watermark tetap ringkas (`14–18px`), serta subtitle selektif (tidak duplikat dengan teks hero layar).
- **Animasi Per-Layer & Progress Bar:** Zoom/slide independen per layer, *damped impact shake* saat data utama muncul, dan progress bar animasi (`0% → target%`) lengkap dengan *leading-edge glow* & SFX `tick`/`ding`.
- **10 Opsi Layout *Anti-Card*:** *3D Tactical Pitch*, *Radial Emblem*, *Open Ring Gauge*, *Forensic Callout 90°*, *Asymmetric Giant Type Stack*, *Radar Web*, *Mirror Dual-Face H2H*, *Tug-of-War Split Bars*, *Form Grid*, dan *Borderless Table*.
- **Trademark Outro (`4.00s`):** 8-bit pixel cursor klik watermark `WANICODED` → kolom password retro `#39FF14` → typing `WANICODED` + SFX keyboard mekanikal → tekan `ENTER` → efek CRT / TV tabung mati.
- **Audio Design Berani:** VO trimmed dari dead air berlebih (jeda pertanyaan/penekanan tetap dijaga), SFX ekspresif (`-6 s.d. -12 dB`) di tiap transisi, bar, dan getaran impact, serta BGM dengan *dynamic ducking* (`-14 LUFS`).

---

## Struktur Repositori
```text
wani-stats/
├── SKILL.md                           # Definisi resmi custom skill wani-stats (v2.0)
├── docs/
│   └── visual_guideline_master.md     # Dokumen Master Production Guideline (v2.0)
├── previews/
│   ├── color_palette_lab.html         # Lab kontras interaktif (Cyber Acid dll.)
│   ├── layout_patterns_guide.html     # Simulasi 5 pola layout anti-card
│   └── wanicoded_outro_preview.html   # Simulasi animasi trademark outro 4.00s
└── README.md
```

---

## Cara Menggunakan Skill Ini
Salin `SKILL.md` ke direktori skills AI agent pilihanmu, atau jadikan repositori ini referensi utama saat memulai setiap episode baru **WaniCoded**:
1. Siapkan **topik / script**
2. Sediakan **file Voice Over (VO)**
3. *(Opsional)* Sertakan link website/sosmed klub atau foto referensi
