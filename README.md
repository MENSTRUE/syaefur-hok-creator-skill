# SYAEFUR HOK Creator Studio (v2.1)

Paket skill & playbook produksi konten Honor of Kings (HOK) terverifikasi untuk **SYAEFUR / syaefur.** dengan gaya Tegal **enyong**, sistem **Dual-Engine 100 Hari**, **Auto-Pitch Ide Gila / Meme Parodi Hero**, **SOP Riset HOK China (`王者荣耀`) & Advance Server (`体验服`)**, serta eksekusi langsung **Adobe Premiere Pro 2021 MCP (V3) + FFmpeg + Google Drive**.

## Apa yang Baru di v2.1 (Terverifikasi Produksi V3)

- **Bank Ide Gila & Parodi Meme Hero HOK (`references/meme_and_hero_comedy_bank.md`):** Protokol **Auto-Pitch 3 Opsi Ide** (Event Cuan / Hype-Lore / Ide Gila) otomatis saat kreator setor gameplay/CG + formula parodi 10+ hero ikonik (mis. **Daji Hantu Semak Mata Merah "Haaaaa!"**, Nezha Kurir COD, Kui Tarik Buff, Lam CG vs Realita Rank) yang **100% aman hak cipta** (dubbing suara asli SYAEFUR + efek mata merah glow + chibi, bebas klaim kartun TV).
- **SOP Riset HOK China (`王者荣耀`) & Advance Server (`体验服`) (`references/hok_cn_and_advance_server.md`):** Kamus pencarian Mandarin (Hanzi), hierarki sumber resmi CN (`pvp.qq.com`, `@王者荣耀`) & Global, tabel mapping 23+ nama hero CN↔Global, serta aturan disclaimer wajib anti-hoaks.
- **Upgrade V3 Teruji di Produksi Nyata (`references/premiere_mcp_playbook.md`):**
  - **Subtitle Kinetik 30fps Zero-Delay:** RGBA `.mov` 30fps dengan *spring bounce*, miring dinamis `±3,4°`, pill menyala 1-per-1 kata, dikunci ke deteksi jeda audio **50ms** + lead-in `-0,04s` (nol delay).
  - **Gentle Vocal Leveling V3:** Meredam teriakan keras agar suara hangat & rata (`mean -18 dB`, `max -1,5 dB`, nol clipping).
  - **Pre-Cut 30fps Gameplay + Scoreboard Blur Background** untuk footage HP 120fps berukuran gigabyte agar render AME mulus & tajam.

## Struktur Paket

- `SKILL.md` — Master instruction v2.1 (alur 3 tahap + Auto-Pitch 3 opsi, mode otomatis, Dual-Engine, QA pre-publish).
- `references/meme_and_hero_comedy_bank.md` — Auto-Pitch 3 ide + bank formula parodi meme per hero HOK (100% aman hak cipta).
- `references/hok_cn_and_advance_server.md` — SOP riset HOK China (`王者荣耀`) & Advance Server (`体验服`) + kamus Hanzi + mapping hero CN↔Global.
- `references/premiere_mcp_playbook.md` — Panduan engineering Adobe Premiere Pro 2021 MCP, V3 gentle vocal leveling, & V3 subtitle kinetik 30fps zero-delay.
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
HOK IDE GILA: Daji — buatkan konsep parodi hantu mata merah semak-semak (100% aman hak cipta) + script dubbing 4 file pendek.
```

```text
HOK CN: Cek update hero/skin terbaru di Honor of Kings China (王者荣耀) & Advance Server (体验服), kasih fakta + disclaimer Global + script review cepat.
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
