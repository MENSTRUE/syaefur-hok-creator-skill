# ROBLOX 3D ANIMATION, ASSET 3D ASLI & DEVLOG "JUNKYARD HEROES / PLANET RAKES" (V2.2)

Modul strategis **Mesin ke-3 (High-Value Personal Brand & IP Sendiri)** untuk mengangkat nilai **SYAEFUR** dari sekadar kreator gameplay menjadi **HOK Creator + Solo Indie Roblox Game Developer + 3D Mecha Animator**.

---

## 1. KENAPA MODUL INI MENAIKKAN VALUE SYAEFUR 10× LIPAT?

1. **Pembeda Mutlak di Algoritma & Portofolio:** Kreator gameplay banyak, tapi kreator yang **bikin game 3D Mecha gabungan sendiri dari nol di Roblox + render 3D Blender sendiri** sangat langka. Rasio *Follow/Subscribe* niche **Indie Game Devlog** jauh lebih tinggi dibanding gameplay biasa.
2. **100% IP & Hak Cipta Milik Sendiri:** Nol risiko *copyright strike* di YouTube, TikTok, maupun Facebook Reels. Setiap video devlog sekaligus menjadi **iklan organik gratis** menjelang rilis game.
3. **Jembatan Cross-Audience (`HOK ↔ Roblox Devlog`):** Penonton HOK tertarik ikut mengawal game buatan SYAEFUR (membantu YouTube & FB Page menembus **100 → 1.000+ subscriber organik** lebih cepat); pemain Roblox yang menonton devlog ikut kenal channel SYAEFUR.

---

## 2. INVENTARIS IP & ASET 3D ASLI TERVERIFIKASI (`D:\junkyard` — READ-ONLY!)

> **ATURAN KESELAMATAN WAJIB:** Seluruh folder `D:\junkyard\` bersifat **READ-ONLY** untuk agen konten. **DILARANG** mengubah, menimpa, memindahkan, atau menghapus `.blend`, `.fbx`, `.rbxl`, `.lua`, `.csv`, maupun dokumen proposal di `D:\junkyard`. Semua hasil render 9:16, video potongan, dan file edit konten wajib disimpan ke `D:\content\04_WEEKLY_PRODUCTION\TANGGAL_junkyard-...\`.

- **Identitas Game:** **JUNKYARD HEROES / Planet Rakes Season 1** (*"Dari rongsokan menjadi pahlawan — Build your mech. Rescue your world."*, Roblox PC & Mobile, Luau, 100% orisinal).
- **Palet Warna & Gaya Resmi:** Low-poly stylized bengkel industri — Charcoal `#19232D`, Steel `#344C60`, Amber `#FFB73D`, Off-White `#F4F5F2`. *(Aturan proyek 3D v9: lampu amber saja, tanpa glow biru/cyan!)*
- **Toolchain Lokal Terverifikasi:**
  - **Blender:** `C:\Program Files\Blender Foundation\Blender 4.4\blender.exe` (dan skrip Python `bpy` headless di folder proyek).
  - **Roblox Place:** `D:\junkyard\roblox studio\JUNKYARD_HEROES.rbxl` & `JUNKYARD_HEROES revision.rbxl`.
  - **Key Art Resmi:** `D:\junkyard\Pahlawan Rongsokan di Bengkel Mecha.png`.
  - **Proposal & Database:** `D:\junkyard\JUNKYARD_HEROES_FINAL_PROPOSAL.docx`, `JUNKYARD_HEROES_Robot_Master_Database.xlsx`, `Planet_Rakes_Code_Only\data\` (13 CSV master: 26 daerah, 200 item, 210 quest, 50 senjata, 16 ability Gattai).
- **Harta Karun Aset 3D Asli Siap Konten (`D:\junkyard\season 1\Planet_Rakes_Season1\Gattai_v9_3D_2026-12-27\`):**
  - **`blend\` (Halus 28k–39k tris + bevel — KHUSUS RENDER KONTEN SINEMATIK 3D!):**
    - `G5_v9_formasi_5kendaraan.blend` (Animasi penuh **frame 1–240, 30fps**: 5 kendaraan datang → melompat → panel membuka → terkunci jadi **Gattai-5 Salvage Rex 32,55m, 499 part** → pose **SIAGA KAPAK RANTAI**!)
    - `ST01_v9_kendaraan_gattai1.blend` (**Fire-Allo** — Truk Pemadam → Gattai-1 Kapak Tangga, frame 1–150)
    - `ST02_v9_kendaraan_gattai1.blend` (**Tow-Raptor** — Truk Derek → Gattai-1 Kait Derek, frame 1–150)
    - `ST03_v9_kendaraan_gattai1.blend` (**Patrol-Dilopho** — Mobil Patroli → Gattai-1 Tonfa Antena, frame 1–150)
    - `ST04_v9_kendaraan_gattai1.blend` (**Med-Para** — Ambulans → Gattai-1 Perisai Pintu, frame 1–150)
    - `ST05_v9_kendaraan_gattai1.blend` (**Cargo-Iguano** — Truk Kargo → Gattai-1 Paku Jempol, frame 1–150)
  - **`video\` (Video 3D Asli Siap Olah Langsung ke Premiere V3!):**
    - `G5_v9_formasi_5_kendaraan.mp4` + `ST01..ST05_v9_kendaraan_ke_gattai1.mp4`.
  - **`fbx_roblox\` (Rig R15 0-benturan + Motor6D + part `cast-off`):** siap showcase in-engine di Roblox Studio (`<11.000 tris/unit` agar lancar di HP!).
  - **`00_LIHAT_DULU\` & `2D_v9\`:** Lembar perbandingan **v8 vs v9**, peta part `cast-off` (Kapak Rantai, Perisai, Ransel Kereta), & 8 pose Rig R15.

---

## 3. PIPELINE OTOMASI ANIMASI 3D ASLI (BLENDER HEADLESS → PREMIERE MCP V3)

Untuk menghasilkan konten vertikal **9:16 (`1080×1920`, 30fps)** kualitas studio tanpa gambar diam 2D:

1. **Jalur Cepat (Olah Video 3D yang Sudah Ada — 5 Menit):**
   - Ambil `G5_v9_formasi_5_kendaraan.mp4` atau `ST01..05_v9_kendaraan_ke_gattai1.mp4` → pre-cut 9:16 (dengan *blurred industrial background* atau *dynamic pan/zoom punch* mengikuti transformasi!) → masuk **Premiere Pro MCP V3**.
2. **Jalur Sinematik Custom 9:16 (Render Ulang Kamera 3D via Blender Headless CLI):**
   - Jalankan `blender --background <file.blend> --python <script_cam_9x16.py>` (tanpa mengubah file `.blend` asli — simpan hasil render ke `D:\content\04_WEEKLY_PRODUCTION\...\03_assets_used\`):
     - Resolusi: **`1080×1920` (9:16)**, **`30 fps`**, EEVEE Next (cepat untuk preview/reel) atau Cycles denoised (untuk hero shot).
     - **Trik Kamera Biar Terasa Raksasa (Ala Transformers / Super Sentai):** Gunakan **Low-Angle Hero Shot** (kamera dekat lantai `Z=2–4m` mendongak ke arah dada/helm mecha setinggi `32m` dengan lensa `28–35mm`) + **Orbit 360° halus** + **Dramatic Rim Light Amber `#FFB73D`** pada latar bengkel gelap `#19232D`.
     - **Pose & Aksi Tambahan:** Jika membuat animasi baru di Roblox Studio (`Motor6D` / Animation Editor / Moon Animator), ekspor atau rekam `60fps` dengan kamera sinematik (matikan UI Roblox sementara saat rekam *beauty shot*).
3. **Finishing Premiere Pro MCP V3:**
   - **Audio:** Gentle Vocal Leveling V3 (`mean -18 dB`) + BGM Epik/Tension CC BY 4.0 (`-21 dB`) + SFX Mekanik (`whoosh`, `tiny impact` saat part *locking/docking*, `bell` saat transformasi selesai).
   - **Visual:** Subtitle Kinetik 30fps Zero-Delay (50ms pause-locked) + Maskot Chibi SYAEFUR muter samping (`Basic 3D > Swivel`) di Hook & Closing + Badge *"DEVLOG #01 • ROBLOX 3D"*.
4. **Aturan Kejujuran Devlog (Wajib!):**
   - Pisahkan tegas dengan teks layar kecil: **`3D BLENDER RENDER (ASSET ASLI)`** vs **`GAMEPLAY ROBLOX STUDIO (WIP)`**. Jangan pernah menyamarkan render Blender seolah-olah gameplay final!

---

## 4. BANK 12 SERI KONTEN DEVLOG & ANIMASI 3D SIAP VIRAL (VALUE BOOSTER)

| # | Konsep / Judul Kerja | Bahan 3D Asli yang Dipakai | Efek ke Brand & Growth |
| --- | --- | --- | --- |
| 01 | **Devlog #01: Hari ke-1 Bikin Game Robot Gabungan 5 Kendaraan di Roblox!** | `G5_v9_formasi_5_kendaraan.mp4` + `Pahlawan Rongsokan di Bengkel Mecha.png` (brief intro) | Memperkenalkan identitas **Game Dev + Creator**, rasio follow sangat tinggi |
| 02 | **5 Mobil Rongsokan Ini Bisa Gabung Jadi Mecha 32 Meter — Nilai 1–10!** | Render 9:16 orbit `G5_v9_formasi_5kendaraan.blend` (frame 1–240) | Pancing ratusan komentar rating 1–10 |
| 03 | **Crossover Hook: Abis Kena Dark System HOK, Mending Bikin Game Mecha Sendiri!** | 3s clip skor kalah HOK → cut `TEPUK JIDAT` → transformasi 3D `G5_v9`! | Menarik penonton HOK langsung kenal & ikutin **Junkyard Heroes** |
| 04 | **Reveal Unit ST01 `Fire-Allo`: Truk Pemadam Jadi Robot Kapak Tangga!** | `ST01_v9_kendaraan_ke_gattai1.mp4` + render 3D `ST01` | Seri 5 episode (ST01–ST05), bikin penonton nunggu unit favoritnya |
| 05 | **Reveal Unit ST02 `Tow-Raptor`: Truk Derek Rongsokan Jadi Lengan Kanan!** | `ST02_v9_kendaraan_ke_gattai1.mp4` | Lanjutan seri reveal 5 starter |
| 06 | **Reveal Unit ST03 `Patrol-Dilopho`: Mobil Polisi Dino + Tonfa Antena!** | `ST03_v9_kendaraan_ke_gattai1.mp4` | Lanjutan seri reveal 5 starter |
| 07 | **Reveal Unit ST04 `Med-Para`: Ambulans Jadi Kaki Kiri + Perisai!** | `ST04_v9_kendaraan_ke_gattai1.mp4` | Lanjutan seri reveal 5 starter |
| 08 | **Reveal Unit ST05 `Cargo-Iguano`: Truk Kargo Paku Jempol Raksasa!** | `ST05_v9_kendaraan_ke_gattai1.mp4` | Penutup seri 5 unit → pancing voting *"Pilih Starter Favoritmu!"* |
| 09 | **Before vs After: Kenapa Desain Mecha v8 Gua Bongkar Total ke v9?** | `2D_v9\G5_v9_K_banding_v8_v9.png` + klip 3D v9 | Menunjukkan perfeksionisme & standar kualitas studio |
| 10 | **Cara Bikin Mecha 499 Part Nggak Nge-Lag di HP Kentang (Roblox FBX R15)** | Data tris FBX (`<9.200 tris`) vs `.blend` (`38k tris`) + Rig R15 8 pose | Naikkan reputasi teknis/portofolio di mata recruiter & dev lain |
| 11 | **Community Co-Creation: Bantu Kasih Nama Jurus Ultimate Kapak Rantai!** | Pose `SIAGA KAPAK` Gattai-5 (frame 160–240) | Komentar terbaik masuk kredit game → fans loyal jangka panjang! |
| 12 | **Uji Coba Pertama di Roblox Studio: Jalanin Gattai-5 Live di Bengkel!** | Rekaman playtest `JUNKYARD_HEROES.rbxl` | Membuktikan game benar-benar bisa dimainkan (bukan cuma konsep!) |

---

## 5. STANDAR UPLOAD & HASHTAG DEVLOG ROBLOX 3D

- **Hashtag Utama:** `#Roblox #RobloxDev #RobloxIndonesia #GameDevIndonesia #Blender3D #Mecha #JunkyardHeroes #IndieGameDev #Syaefur`
- **CTA Wajib Devlog:** *"Komen ide nama skill / fitur apa lagi yang wajib masuk ke game ini, dan Follow/Subscribe @Syaefur biar nggak ketinggalan pas Open Beta gratis nanti!"*
- **Jadwal Aman (Tanpa Mengganggu HOK Studio):** Sisipkan **2–3 video Devlog 3D/minggu** (mis. Selasa, Kamis, Minggu) berdampingan dengan mesin harian HOK Studio — saat kuota coding Claude sedang limit pun, aset 3D di `D:\junkyard` sudah cukup untuk menghasilkan **10+ video devlog berkualitas studio**!
