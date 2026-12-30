# SYAEFUR HOK Creator Studio (v2.0)

Paket skill & playbook produksi konten Honor of Kings (HOK) terverifikasi untuk **SYAEFUR / syaefur.** dengan gaya Tegal **enyong**, sistem **Dual-Engine 100 Hari**, dan eksekusi langsung **Adobe Premiere Pro 2021 MCP + FFmpeg + Google Drive**.

## Apa yang Baru di v2.0 (Terverifikasi Produksi Live)

- **Premiere Pro 2021 MCP Playbook (`references/premiere_mcp_playbook.md`):** Solusi penuh aturan `V1`-dulu-baru-`A1` (anti-VO terhapus), preset 9:16 30fps, keyframe still-image `3599.9667`, animasi maskot muter samping **`Basic 3D > Swivel`**, cache-busting PNG, panah merah presisi berbasis grid `10×10`, dan auto-export H.264 AME 2021 + verifikasi audio/frame.
- **Standar Audio Clarity EQ (Anti-Ngebas):** Rantai `ffmpeg` otomatis (`highpass 130 Hz`, potong *mud* `230 Hz`, angkat kejernihan `3,2 kHz`, target `-13 dB`) untuk semua VO & bank suara.
- **Standar Visual V2 & Roadmap V3:** Grid vacuum transparan tengah, panah merah klik presisi, maskot pojok kanan bawah saat tutorial UI, **larangan slideshow gambar diam 2D** (fokus footage 3D bergerak: Gameplay 60/120fps, Skin Showcase, & Trailer CG 3D resmi HOK), plus upgrade V3 (**Subtitle muncul 1-per-1**, **Meme Green-Screen `colorkey`**, **Zoom Punch**).
- **Strategi Dual-Engine 100 Hari:** Mesin 1 (Event HOK Studio & review rilis YouTube Official HOK) + Mesin 2 (Sejarah Three Kingdoms × Hero HOK, Seri Tuntas 42+ Item, Gameplay Menang/Kalah) dengan jadwal aman kerja (30–45 menit/hari, batch 3–5 video, tayang 2–3/hari × 3 platform).
- **Inventaris Aset & Kepatuhan HOK Studio Riil:** Path aset terverifikasi di `D:\content`, audit leading-silence SFX, kredit CC BY 4.0, aturan bebas kartun TV berhak cipta, serta panduan binding >100 subs YouTube/FB Page.

## Struktur Paket

- `SKILL.md` — Master instruction v2.0 (alur 3 tahap, mode otomatis, Dual-Engine, QA pre-publish).
- `references/premiere_mcp_playbook.md` — Panduan engineering Adobe Premiere Pro 2021 MCP & EQ audio.
- `references/premiere_workflow.md` — Struktur layer 9:16 V1–V6 / A1–A4 & workflow editing.
- `references/sounds_mascot_and_rights.md` — Inventaris aset lokal terverifikasi, audit SFX, BGM CC BY 4.0, & aturan meme aman.
- `references/content_pillars_and_calendar.md` — Dual-Engine 100 Hari, pola Batch 5, seri Three Kingdoms & Item tuntas.
- `references/research_and_hok_studio.md` — Hierarki sumber resmi, syarat binding >100 subs, & checklist upload 3 platform.
- `references/brand_bible.md`, `references/gameplay_analysis.md`, `references/growth_and_analytics.md`.
- `templates/`, `examples/`, `scripts/`, dan `COPY_PASTE_INSTRUCTIONS.md`.

## Contoh Perintah Cepat

```text
HOK GAS HARI INI — cek event paling mepet, susun blueprint + script dubbing 4-5 file pendek.
```

```text
HOK RAW: Bedah gameplay dari Drive, temukan timestamp Quadra/Penta/MVP, buatkan script dubbing + rencana edit V3.
```

```text
HOK MCP BUILD: Proses EQ suara, buat grafis V2/V3, rakit di Premiere Pro MCP, export MP4, verifikasi audio & frame, plus paket upload 3 platform.
```

```text
HOK 3K LORE: Lu Bu — buat script sejarah Three Kingdoms x skill HOK pakai cuplikan Trailer CG 3D resmi (tanpa slideshow gambar diam).
```

## Skrip Utilitas Windows (`D:\content`)

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\audit_assets.ps1 -SourceRoot "D:\content"
powershell -ExecutionPolicy Bypass -File .\scripts\new_episode.ps1 -Title "Xuance Gameplay" -OutputRoot "D:\content\04_WEEKLY_PRODUCTION"
```

## Catatan Kepatuhan

Aturan HOK Studio, syarat subscriber binding, patch, dan kebijakan hak cipta platform dapat berubah sewaktu-waktu. Selalu verifikasi sumber resmi saat produksi, cantumkan kredit CC BY 4.0 untuk musik, dan hindari akun fake maupun potongan kartun TV berhak cipta ketat.
