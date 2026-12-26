# WaniCoded (`@wanicoded`) — Master Production Guideline (v2.0)

> **Status:** **LOCKED & SAVED AS SKILL (`wani-stats`)**
> **Brand / Akun:** **WaniCoded** (`@wanicoded`) — *Football, Decoded.*
> **Niche:** Edukasi & hiburan sepak bola (fakta unik, sejarah, taktik, statistik, head-to-head, klasemen) — cakupan **Surabaya, Indonesia, dan Dunia**.

---

## 1. Identitas Visual, Pencahayaan & Color System — "Cyber Acid"
- **Nuansa:** *Dark-mode tactical broadcast* × *investigasi AI (JARVIS)* × *poster editorial sepak bola modern*. Tajam, kontras tinggi, berdimensi, dan tidak *card-centric*.
- **Rasio Utama:** **9:16 Vertikal** (`1080 × 1920 px`, `30 fps` / `60 fps`).
- **Base Canvas (60%):** Obsidian Black (`#000000`) → Deep Carbon (`#0A0D10`), diperkaya foto latar **full-bleed** yang digelapkan terkontrol alih-alih ruang hitam kosong.
- **Tactical Surface / Depth (30%):** Carbon-Emerald sangat gelap (`#040D07` → `#0A1406`) atau foto asli *full-bleed* dengan *contrast scrim* hitam agar subjek cutout & data depan menonjol.
- **Aksen Dinamis (10% — sesuai emosi narasi):**
  - **Acid Volt (`#39FF14`):** *Signature utama* — fakta, taktik, statistik positif, identitas Surabaya, highlight aktif.
  - **Metallic Gold (`#D4AF37`):** Sejarah, trofi, era klasik, rekor legenda.
  - **Crimson Red (`#FF2E55`):** Bahaya, kartu merah, cedera, celah taktik, kontroversi, tensi derby.
  - **Amber Yellow (`#FFC400`):** Peringatan, kartu kuning, penanda transisi.
- **Ink & Neutrals:** Pure Crisp White (`#FFFFFF`) untuk teks utama & subtitle; Cool Ash (`#A3B1C6`) untuk label mikro/telemetry.
- **Pencahayaan, Shadow & Highlight Estetik:**
  - **Volumetric Rim Light / Backlight Halo:** Tambahkan *glow* radial lembut di belakang cutout subjek & angka hero untuk memisahkan foreground dari background.
  - **Deep Layered Shadows:** Beri `drop-shadow` berlapis pada cutout transparan, logo klub, dan headline mengambang.
  - **Specular Light Sweeps & Edge Highlights:** Sapuan kilau cahaya halus pada badge emas, pita anchor, headline, serta ujung depan progress bar yang sedang terisi.
  - **Aturan 1 Hero Glow:** Maksimal 1 elemen utama per frame yang diberi *glow* neon intens agar tetap elegan.

---

## 2. Tipografi "Sport Banget" & Skala Baca HP
1. **Display / Callout / Angka Raksasa:** **Barlow Condensed (Black Italic)** atau **Oswald / Teko (Bold)**.
2. **Subtitle VO & Narasi Pendek:** **Plus Jakarta Sans** atau **Space Grotesk (Bold / ExtraBold)**.
3. **Telemetry / HUD / Angka Tabel:** **JetBrains Mono** *(wajib `tabular-nums` untuk skor, menit, tahun, klasemen)*.
4. **Skala Ukuran Wajib (Mobile 9:16 Readability):**
   - **Angka Hero / Headline Raksasa:** `88–310 px`.
   - **Nilai Data / Skor / Match Chip / Baris Tabel:** `42–72 px`.
   - **Label Telemetri / Tanggal / Keterangan Data:** Minimal `22–28 px` (tebal, berkontras tinggi).
   - **Watermark Akun Saja:** Tetap ringkas & kecil (`14–18 px`) agar tidak mengganggu visual utama.

---

## 3. Aturan "Anti-Card", Full-Bleed, Cutout Subjek & Subtitle Selektif
- **Anti-Card Rule:** Maksimal **1 elemen ber-border** per frame (biasanya hanya *subtitle pill* atau 1 penanda fokus). Data & angka mengambang bebas di atas ruang gelap atau foto full-bleed.
- **Jangan Split Atas-Bawah Terus-Menerus:** Jangan membagi layar 9:16 menjadi kotak foto atas dan separuh hitam bawah secara monoton. Gunakan foto **full-bleed (`1080×1920`)** baik sebagai highlight utama maupun background gelap berkontras (`brightness(0.30–0.65)` + *gradient scrim*) di belakang cutout & data.
- **Aturan Hook 0–4 Detik (Focal-Point Rule):** Jangan melakukan *cropping* terlalu jauh atau menenggelamkan awal video dengan fade hitam pekat. Fokuskan frame **full-bleed** terang dan tajam tepat ke *focal point* narasi (pemain, pelatih, logo klub, atau aksi kunci) dipadukan cutout depan & angka hero besar.
- **Cutout Subjek Transparan (Tanpa Kotak Latar Bawaan):** Hindari menjebak foto tokoh/pemain di dalam kotak/frame portrait beserta latar bawaannya. Gunakan **`rembg`** untuk membuat PNG cutout transparan (orang, wajah, pemain, trofi, motor/objek) dan padukan dengan Z-depth layout animasi serta *alpha mask fade* halus (`mask-image: linear-gradient(...)`) di bagian bawah torso.
- **Z-Depth Layering:** Background Full-Bleed Scrimmed → Rim Light / Halo → Watermark/Angka Raksasa → Cutout Subjek Transparan (+ shadow) → Data/Progress Bar/Radar/Ikon → Subtitle Selektif.
- **Persistent Top HUD:**
  - Kiri: Mark ringkas `WANICODED @wanicoded` (`14–18 px`, titik Acid Volt `#39FF14`).
  - Kanan: Badge chapter aktif (`• DATA MUSIM`, `• TAKTIK`, `• HEAD TO HEAD`, `• KLASEMEN`, `• INVESTIGASI`).
  - Bawah header: *Segmented chapter progress bar*.
- **Aturan Subtitle Selektif (~78–82% tinggi layar):** *Floating pill* gelap semi-transparan (`rgba(0,0,0,0.85)`), 2–4 kata per *beat*, hanya **1–2 kata kunci** disorot warna aksen. **Tidak semua kalimat script wajib dijadikan subtitle** apabila tipografi kinetik atau angka highlight utama di layar sudah merepresentasikan beat tersebut secara langsung.
- **Variasi Scene:** Jangan memakai layout yang sama 2× berturut-turut dalam 1 video.

---

## 4. Katalog 10 Opsi Layout (Pilih Sesuai Narasi VO)
1. **3D Tactical Pitch** — Full-bleed stadion/cutout pemain + panggung lapangan perspektif 3D (`rotateX`), bidak/logo klub, zona putus-putus, panah umpan animasi.
2. **Radial Emblem** — Latar gelap full-bleed + watermark emblem berputar → angka raksasa di belakang cutout subjek transparan → statistik besar mengorbit + breakdown bawah.
3. **Open Ring Gauge & Anchor Ribbon** — Latar aksi gelap full-bleed + cutout subjek transparan + 3–4 busur ring terbuka besar + 1 pita horizontal tegas (*light sweep*).
4. **Forensic Callout Connectors** — Angka *outline* di atas, cutout subjek/stadion/objek di tengah, garis siku 90° + titik target melingkar.
5. **Asymmetric Giant Type Stack** — Latar aksi full-bleed terang dengan scrim kontras; 3 angka raksasa bertumpuk di kiri, cutout pemain/pelatih transparan di kanan menimpa angka *(standar Hook 0–4s)*.
6. **Full-Bleed Action Photo + Radar Web** — Foto aksi/key art penuh gelap + judul editorial kiri atas + cutout subjek/trofi + poligon radar semi-transparan dengan angka sudut besar.
7. **Mirror Dual-Face H2H + Chevron Bars** — Latar momen full-bleed gelap + dua cutout tokoh transparan kiri/kanan (tanpa latar kotak) + progress/chevron bar dua arah + label besar.
8. **Full-Bleed Action + Tug-of-War Split Bars** — Foto aksi full-bleed memudar halus hanya di zona data bawah + skor ber-reticle `┌ ┐ └ ┘` + progress bar 2 warna animasi dengan *leading-edge glow*.
9. **Authority Cutout + Compact Form Grid** — Latar stadion gelap full-bleed + cutout figur utama dengan *alpha fade* halus + logo + grid strip hasil 5–10 laga terakhir tanpa border kotak penuh.
10. **Giant Title Behind Hero + Borderless Table** — Judul *super-tall* di belakang cutout subjek + tabel mengambang tanpa garis + **hanya 1 baris fokus** disorot solid.

---

## 4B. Wajib Motion Icon & Metafora Visual (Pendamping Foto)
- **Jangan hanya mengandalkan foto utama.** Setiap konsep penting dalam data atau narasi wajib ditemani **ikon SVG bergerak, ilustrasi vektor, atau tipografi kinetik** sesuai inti kalimat:
  - *Juara / Trofi / Era Emas:* **Trofi / Mahkota / Bintang** dengan efek *gold gleam* (`#D4AF37`).
  - *Gol / Tembakan / Akurasi:* **Bola / Target Reticle / Riak Jaring**.
  - *Kecepatan / Momentum / Pressing:* **Petir / Speedometer / Chevron Arah**.
  - *Kartu / Pelanggaran / Kontroversi:* **Kartu Merah/Kuning Flip 3D**, **Peluit**, **Segitiga Peringatan**.
  - *Cedera / Fisik:* **Palang Medis / Garis Detak Jantung (ECG)**.
  - *Waktu / Menit Krusial:* **Stopwatch / Jam Berdetak**.
  - *Rekor / Tren:* **Panah Naik/Turun Draw-On**, **Api**, **Badge Peringkat**.
  - *Lokasi / Stadion / Sejarah:* **Pin Peta / Kompas / Siluet Stadion / Stempel Arsip**.
- **Standar Scene Tanpa Foto:** Saat tidak ada foto, **tipografi kinetik + motion icon semantik + mikro-grafis data** wajib menjadi hero utama agar layar tetap hidup dan menarik.

---

## 5. Aturan Animasi Per-Layer, Efek Getar, Progress Bar & Pacing
- **Animasi Independen Per-Layer (Bukan Sekadar Per-Scene):**
  - *Layer Background (`0.3×`):* Ken Burns *zoom-in/out* halus (`1.0 → 1.12`) atau pan pelan.
  - *Layer Watermark / Angka Raksasa (`0.6×`):* Slide masuk atau *scale slam* (`1.25 → 1.0`) + odometer roll-up.
  - *Layer Cutout Subjek (`1.0×`):* Slide masuk dari sisi/bawah + *zoom-in/push-in* tersendiri dengan parallax terpisah dari background.
  - *Layer Data / Ikon / Bar (`1.25×`):* Kemunculan *staggered* (jedanya `4–8 frame`), SVG *draw-on*, dan kilau *highlight sweep*.
- **Efek Bergetar Saat Impact (`Impact Micro-Shake`):** Terapkan getaran teredam singkat (`±6–14 px` translasi + `±0.6°` rotasi selama `6–10 frame`) saat **data utama, angka kejut, skor krusial, kartu merah, atau twist narasi** masuk, disinkronkan dengan SFX `boom`/`impact`.
- **Progress Bar Animasi + SFX (Wajib Saat Ada Bar):** Setiap bar (tug-of-war, meter perbandingan, stat bar, timeline) wajib terisi dinamis `0% → target%` lengkap dengan **ujung depan bercahaya (*leading-edge glow*)**, kilau sweep, roll-up angka, dan **SFX `tick`/`ratchet` saat mengisi + `ding`/`lock` saat terkunci**.
- **2.5D / 3D Camera Moves:** Gunakan `perspective`, `rotateX`, `rotateY`, dan `translateZ` pada layer 2D untuk efek bedah data yang dinamis.
- **Pacing Dinamis Sesuai Narasi:** Cepat (1.5–2.5s) untuk hook/fakta kejut; sedang stabil (3–5s) untuk taktik/data; lebih lambat & dramatis untuk sejarah/klimaks.
- **Sync ke VO:** Tiap animasi layer, getaran, progress bar, dan subtitle selektif mengikuti ritme `words.json`.

---

## 6. Desain Audio Berani, Expressive SFX & Dynamic Mixing
- **Pemangkasan Dead Air VO:** Pangkas jeda diam berlebih (`>0.55s`) memakai *cosine crossfade* `15 ms` agar tempo padat, **tanpa memotong jeda penekanan atau intonasi pertanyaan**.
- **SFX Lebih Berani & Ekspresif (`-6 s.d. -12 dB`):**
  - *Transisi & Slide Layer:* `whoosh` / `swoosh` / `riser` di tiap pergantian scene maupun slide cutout/ribbon utama.
  - *Progress Bar & Counter:* Rangkaian `progress tick` / `ratchet` berirama selama bar bergerak + `lock/ding` saat selesai.
  - *Impact & Getaran:* Sub-bass `boom` / `cinematic impact` setiap kali data utama muncul dengan *impact shake*.
  - *UI & Mikro-Motion:* `ping` / `pop` / `tring` untuk radar node, garis forensik, badge, dan ikon.
  - *Atmosfer Sepak Bola:* `supporter cheering`, `boo`, `kick / ball thump`, dan **peluit sepak bola (`whistle`)**.
  - *Outro SFX:* `mouse click`, `terminal blip`, `mechanical keyboard typing`, `heavy ENTER key`, `CRT TV power-off`.
- **Background Music (BGM) & Ducking:** VO dominan (`-14 LUFS`); BGM di-duck (`-18 s.d. -24 dB` saat bicara) dan naik halus (`-12 dB`) saat jeda/hook/transisi.

---

## 6B. Kebijakan Intro & Trademark Outro Bumper ("Terminal Shutdown" ≤ 4.0s)
- **Tanpa Intro Baku:** Pembukaan selalu mengikuti hook episode (wajib memenuhi aturan full-bleed focal point 0–4 detik).
- **Trademark Outro Resmi (`4.00s` tepat / `120 frames @ 30fps`):**
  1. **`0.00–0.65s`:** Slight zoom-out & dim frame akhir → **8-bit pixel mouse cursor** mengklik watermark `WANICODED` *(SFX: `swoosh` + `click`)*.
  2. **`0.65–1.00s`:** Kolom password retro **8-bit Matrix / Acid Volt (`#39FF14`)** terbuka di `#000000` *(SFX: `blip`)*.
  3. **`1.00–2.25s`:** Mengetik **`WANICODED`** (~0.13s/huruf) pakai **`Press Start 2P`** *(SFX: keyboard mekanikal)*.
  4. **`2.25–2.55s`:** **`ENTER` mekanikal** + flash `#39FF14` 2–3 frame & `> CONFIRMED`.
  5. **`2.55–3.55s`:** **Efek CRT / TV Tabung Mati** *(SFX: CRT `zap` + `pop`)*.
  6. **`3.55–4.00s`:** Tahan hitam murni `#000000`.

---

## 7. Strategi Aset & Fallback
- **Sumber Foto:** Link website/sosmed resmi klub dari user, web search sesuai narasi, screenshot referensi, atau Google Drive. Selalu inspeksi visual foto & hasil cutout sebelum render penuh.
- **Smart Fallback:** Jika foto layak tidak tersedia, gunakan **Motion Icon semantik**, **Logo/emblem**, atau **Kinetic Typography** (jangan memaksa foto buram).

---

## 8. Pipeline Teknis (Lean & Zero-Overlap)
- **Stack Utama:** **Whisper (`faster-whisper`) + `rembg` (Pillow) + Remotion + Node.js + FFmpeg**.
- **`rembg` + Pillow:** Ekstraksi cutout PNG transparan (`public/cutouts/`) agar komposisi layer bebas dari kotak latar foto.
- **Remotion:** Render `1080×1920` (dengan chunk ~500 frame `--muted --image-format=jpeg` pada VM CPU lalu concat + mux audio di FFmpeg), inspeksi still frame lebih dulu sebelum render final.
- **FFmpeg & Delivery:** Mixing BGM/SFX + `loudnorm -14 LUFS`, encoding H.264 `yuv420p` `-movflags +faststart`, lalu unggah hasil final ke Google Drive / Project Resources.
- **Struktur Proyek Standar:**
  `assets/vo/` (`words.json`), `assets/photos/`, `assets/logos/`, `assets/sfx/`, `assets/bgm/`, `public/cutouts/`, `src/scenes/`, `src/components/`, `src/data/timeline.ts`, `out/final.mp4`.
