# ADOBE PREMIERE PRO — SYAEFUR EDIT PLAYBOOK

## Urutan produksi long-first yang efisien

**0. Persiapan.** Simpan project di folder episode terpisah dari aset asli. Buat subfolder `01_raw`, `02_voice`, `03_assets_used`, `04_project`, `05_exports`, `06_subtitles`, `07_thumbnail`, `08_notes`. Link asset dari `D:\content` tanpa memindahkan original; salin hanya bila perlu portable project dan mematuhi lisensi.

**1. Set project & sequence.** `File > New > Project`; bin `RAW_GAMEPLAY`, `VOICE`, `CHARACTER`, `MUSIC`, `SFX`, `GRAPHICS`, `EXPORTS`. `File > New > Sequence`; untuk YouTube panjang target 1920×1080, 16:9; 30/60 fps mengikuti source dan tujuan. Pastikan scratch disk memadai.

**2. Import & sync.** `File > Import` atau drag media ke Project panel. Jika VO terpisah, sync dengan clap/marker/waveform. Simpan raw sebagai file utuh. Jika transcript support bahasa hasilnya kurang akurat untuk logat Tegal, proofreading manual.

**3. Rough cut voice-first.** Taruh VO pada A1, gameplay V1. Potong dead air/error. Tandai tiap beat dengan sequence markers: `HOOK`, `PROBLEM`, `EXAMPLE`, `SOLUTION`, `CTA`. Adobe menyediakan Text-Based Editing untuk memotong berdasar transcript pada workflow yang didukung; teks/maksud tetap harus dicek manual.

**4. Tambah gameplay dan B-roll.** Susun momen yang cocok dengan ucapan, bukan random battle loop. Guna freeze-frame/frame hold pada momen edukatif. Tambahkan callout/pointer hanya saat penting.

**5. Maskot setengah badan.** Taruh asset body/face pada layer terpisah jika file memang tersedia dan posisinya sesuai. Jika belum punya rig, pakai PNG full yang dipisahkan dengan 2–3 frame expression swap. Opsi animasi: Position keyframe 20 px, Scale 95→105→100 dalam 6–10 frames, Rotation 0→±3°; gunakan Ease In/Out/Bezier secukupnya. Untuk mouth sync sederhana: buka mulut pada aksen 2–4 frame, tutup saat jeda. Hindari framing yang menutup minimap.

**6. Grafik & captions.** `Window > Text` atau workspace caption sesuai versi Premiere. Transcribe sequence (bila tersedia) lalu koreksi logat; buat caption setelah final rough cut. Letakkan lower-third, title, dan callout; gunakan style master sehingga render konsisten. Pantau safe margins pada vertikal.

**7. Mixing audio.** VO prioritas tertinggi. A1 VO, A2 original game, A3 BGM, A4 SFX, A5 character/extra. Jadikan BGM umumnya ~18–25 dB lebih pelan daripada VO sebagai titik awal, sesuaikan pendengaran; suara target harus jelas di ponsel. BGM duck pada narasi. SFX diletakkan tepat pada visual/humor yang diperkuat. Jangan pakai sound berhak cipta tanpa izin.

**8. Color & graphics.** Gunakan Lumetri secara ringan; jangan mengganti warna hero/UI sampai informasi sulit dibaca. Prioritaskan saturasi dan ketajaman normal, jangan over-sharpen.

**9. Export master.** `File > Export > Media` (antarmuka bisa berbeda antar-versi), H.264/MP4, 1920×1080 (16:9), fps mengikuti sequence, AAC audio. Periksa preview 5 detik awal, 5 detik akhir, dan 3 momen random; no black frames, clipping, broken alpha, atau subtitles salah.

## Konversi ke Shorts/TikTok/Reels

1. Duplicate sequence master, beri nama `SYYMMDD_C01_VERTICAL`. Jangan mengubah master.
2. `Sequence > Auto Reframe Sequence` jika tersedia; target 9:16, lazimnya 1080×1920, atau buat sequence vertikal dan scale secara manual. Auto Reframe **bukan** pengganti pengecekan: minimap, UI skill, hero sasaran, dan caption perlu koreksi framing.
3. **Ganti hook.** Cutdown yang dimulai di tengah pembahasan harus punya konteks dan payoff sendiri. Tambahkan 1–2 detik hook VO/teks baru jika perlu.
4. Reposisi maskot: coba area bawah atau sudut yang tidak menutupi HUD; zoom gameplay hanya cukup untuk fokus. Jika 16:9 terlalu luas, gunakan layout split, crop adaptif, atau latar blur dari source, bukan paksa crop seluruh map.
5. Rebuild captions untuk ponsel; hindari lapisan UI yang menutupi area tombol app di bawah/kanan.
6. Export H.264/MP4 1080×1920 dan cek di layar HP. Target default 20–60 detik jika cocok; YouTube Shorts saat referensi dibuat mendukung maksimal 3 menit untuk video vertikal/persegi, tetapi video lebih singkat sering lebih ringan produksi. **Jangan memaksakan 3 menit.**

## Layer map rekomendasi

```
V6  Logo / final CTA / pointer highlights
V5  Mascot face (eye/brow/mouth)
V4  Mascot body / accessories
V3  Captions / title / callout
V2  B-roll / screenshots / zoomed source
V1  Main gameplay (locked when possible)
A5  Extra avatar vocalization
A4  SFX stings / whoosh / comedic impact
A3  BGM (ducks under speech)
A2  Game audio
A1  Voice-over SYAEFUR
```

Track bisa ditambah/dikurangi sesuai ketersediaan. Jangan membuat keyframe "lip sync" identik setiap suku kata bila tidak ada rig; cukup ekspresif pada kata kunci.

## Jenis transition yang direkomendasikan

- Hard cut: penjelasan gameplay & humor, paling sering.
- Short zoom/whip 4–8 frame: perubahan konteks/beat berita, jarang.
- Dip to Black singkat: berganti bab serius, jangan berulang.
- Match cut posisi minimap: contoh before vs after.
- J-cut/L-cut audio: transisi ke gameplay supaya tidak patah.
- Freeze + zoom + record scratch: kesalahan yang memang terbukti pada footage.

## Editing direction sheet contoh

| Timeline output | Visual | Voice | Mascot | SFX/BGM | Premiere steps |
| --- | --- | --- | --- | --- | --- |
| 00:00–00:04 | Replay momen gagal objektif (jika ada) | "Lah, kill unggul kok kalah?" | shocked pop | impact at 00:00.5 | cut on action, keyframe scale mascot |
| 00:04–00:12 | Freeze minimap & title | "Kiyé, masalahé..." | teaching | silence beat then low BGM | frame hold, circle, caption |
| 00:12–00:25 | Gameplay illustration | [VO full] | neutral | light whoosh on labels | L-cut, shape annotation |

Jika raw tak tersedia, kolom `source IN/OUT` berisi `SHOT NEEDED`, bukan angka yang diada-adakan.

## Rujukan resmi Adobe (fitur mungkin berbeda menurut versi)

- Text-Based Editing: https://helpx.adobe.com/premiere/desktop/edit-projects/edit-video-using-text-based-editing/overview-of-text-based-editing.html
- Auto Reframe: https://helpx.adobe.com/premiere/desktop/add-video-effects/commonly-used-effects/auto-reframe-overview.html
- Export settings: https://helpx.adobe.com/premiere/desktop/render-and-export/export-files/overview-of-export-settings.html


---

## UPDATE TERVERIFIKASI V2/V3 — LAYER MAP 9:16 SHORTS & INTEGRASI PREMIERE MCP

Untuk eksekusi otomatis via **Adobe Premiere Pro 2021 + MCP Bridge (`1.3.0`)**, baca panduan teknis lengkap di `references/premiere_mcp_playbook.md`.

### Layer Map 9:16 Terverifikasi (6 Video × 4 Audio)

```text
V6  Subtitle sinkron zona aman HP (y=1490-1540; V3: muncul 1-per-1 / word-by-word pop)
V5  Panah Merah Presisi + Pill Label (diukur lewat grid 10x10) / Frame Polaroid Meme
V4  Top Badge Urgent / Kartu Info Event-Item / Meme Cutaway (360p atau green-screen colorkey)
V3  Maskot setengah badan (Scale 80% Basic 3D Swivel tengah; Scale 30% pojok kanan bawah saat UI)
V2  Grid Vacuum Transparan Tengah (gradasi grid hanya di atas y<500 & bawah y>1380)
V1  Footage bergerak 3D (Gameplay 60/120fps, Skin Showcase 60fps, atau CG 3D resmi HOK)
---
A4  SFX Whoosh (nol leading silence, -5 dB)
A3  BGM CC BY 4.0 (-14,5 dB, duck ke -26 dB saat meme bersuara, fade-out 1,5s akhir)
A2  SFX Impact / Pop / Bell (-4 dB, sudah di-trim leading silence)
A1  VO SYAEFUR & Bank Suara hasil EQ Broadcast Anti-Ngebas (-13 dB mean) + Audio Meme Punchline
```

### Checklist Kritis Premiere MCP
- **Taruh seluruh klip `V1`–`V6` LEBIH DULU, baru taruh track `A1`!** (Mencegah `linkAudio: false` pada video menimpa VO di `A1`.)
- **Gunakan `Basic 3D > Swivel` untuk animasi maskot muter samping** (`-90° → +8° → 0° → +90°`); dilarang memutar maskot 2D 360° pada sumbu Z.
- **Hindari slideshow gambar diam 2D:** gunakan footage bergerak 3D berkualitas tinggi + Zoom Punch (`100% → 112% → 100%`) pada momen kill/punchline.
- **Verifikasi `list_sequence_tracks` pada `A1`** sebelum export dan **dengarkan langsung MP4 hasil export** + cek frame kunci sebelum dirilis.
