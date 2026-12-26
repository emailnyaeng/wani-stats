# wani-stats — WaniCoded (`@wanicoded`)

Pilot project **guideline resmi, sistem visual *Cyber Acid*, dan custom AI skill** untuk produksi konten video motion grafis edukasi & hiburan **niche sepak bola** (fakta unik, sejarah, taktik, statistik, head-to-head, dan klasemen) dengan cakupan **Surabaya, Indonesia, dan Dunia**.

Dibangun dengan pipeline ramping tanpa tumpang tindih: **Whisper + Remotion + Node.js + FFmpeg**, disinkronkan presisi per-kata dengan *Voice Over (VO)* yang disediakan oleh kreator.

---

## Ringkasan Sistem
- **Brand:** `WaniCoded` (`@wanicoded`) — *Football, Decoded.*
- **Format:** `1080 × 1920` (9:16 vertikal), `30 fps` / `60 fps`.
- **Palette ("Cyber Acid"):**
  - Base: Obsidian Black (`#000000`) → Deep Carbon (`#0A0D10`)
  - Primary Accent: **Acid Volt (`#39FF14`)**
  - Secondary Accent: **Metallic Gold (`#D4AF37`)**
  - Situational Alerts: **Crimson Red (`#FF2E55`)**, **Amber Yellow (`#FFC400`)**
- **Tipografi:** `Barlow Condensed` (Black Italic), `Plus Jakarta Sans` / `Space Grotesk`, `JetBrains Mono` (`tabular-nums`), dan `Press Start 2P` / `Silkscreen` (outro).
- **10 Opsi Layout *Anti-Card*:** Termasuk *3D Tactical Pitch*, *Radial Emblem*, *Open Ring Gauge*, *Forensic Callout 90°*, *Asymmetric Giant Type Stack*, *Radar Web*, *Mirror Dual-Face H2H*, *Tug-of-War Split Bars*, *Form Grid*, dan *Borderless Table*.
- **Trademark Outro (`4.00s`):** 8-bit pixel cursor klik watermark `WANICODED` → kolom password retro `#39FF14` → typing `WANICODED` + SFX keyboard mekanikal → tekan `ENTER` → efek CRT / TV tabung mati.
- **Audio Design:** SFX data (`swoosh`, `tick`, `ping`/`tring`, `boom`), atmosfer sepak bola (`cheering`, `boo`, `kick`, `whistle`), serta BGM *sport* dengan *dynamic ducking* (`-14 LUFS`).

---

## Struktur Repositori
```text
wani-stats/
├── SKILL.md                           # Definisi resmi custom skill wani-stats
├── docs/
│   └── visual_guideline_master.md     # Dokumen Master Production Guideline (v1.0)
├── previews/
│   ├── color_palette_lab.html         # Lab kontras interaktif (Cyber Acid dll.)
│   ├── layout_patterns_guide.html     # Simulasi 5 pola layout anti-card
│   └── wanicoded_outro_preview.html   # Simulasi animasi trademark outro 4.00s
└── README.md
```

---

## Cara Menggunakan Skill Ini
Salin `SKILL.md` ke direktori skills AI agent pilihanmu, atau jadikan repositori ini referensi utama saat memulai setiap episode baru **WaniCoded**:
1. Siapkan **topik / naskah singkat**
2. Sediakan **file Voice Over (VO)**
3. *(Opsional)* Sertakan link website/sosmed klub atau foto di Drive
