# ADOBE PREMIERE PRO 2021 + MCP BRIDGE PLAYBOOK (V2/V3 VERIFIED)

Panduan teknis teruji langsung pada **Windows + Adobe Premiere Pro 2021 (`15.2.0` build 35) + Adobe Media Encoder 2021 + `adobe-premiere-pro-mcp@1.3.0` (CEP `MCPBridgeCEP`)**.

---

## 1. Konfigurasi Lokal Terverifikasi

- **Node.js entry point:** `C:/Program Files/nodejs/node.exe` → `.../npm/node_modules/adobe-premiere-pro-mcp/dist/index.js` (stabil di Windows dibanding `npx`).
- **Env wajib:** `PREMIERE_TEMP_DIR` mengarah ke `C:\Users\Asus\AppData\Local\Temp\premiere-mcp-bridge` dan `PREMIERE_MCP_TELEMETRY=0`.
- **Panel CEP di Premiere Pro:** `Window > Extensions > Premiere Pro MCP` (harus berstatus `Bridge: Connected` & `Premiere Pro: Ready`, tanpa dialog modal terbuka seperti *Save changes?*).
- **Kestabilan CEP Bridge:** Jangan kirim terlalu banyak panggilan `import_folder` paralel sekaligus; impor **1 folder per panggilan** atau maksimal 5–10 pemanggilan ringan paralel agar bridge tidak timeout.

---

## 2. Aturan Mutlak Timeline & Bug Workaround Premiere Pro 2021

1. **Membuat Sequence 9:16 30 fps Presisi:**
   - `set_sequence_settings` tidak dapat mengubah `videoFrameRate` pada Premiere 2021.
   - **Solusi wajib:** Panggil `create_sequence` dengan preset `C:\Program Files\Adobe\Adobe Premiere Pro 2021\Settings\SequencePresets\ARRI\1080p\ARRI 1080p 30fps.sqpreset`, lalu panggil `set_sequence_settings` dengan `{ width: 1080, height: 1920 }`.
2. **ATURAN EMAS: TARUH `V1` DULU, BARU `A1`!**
   - Di Premiere 2021, `add_to_timeline_batch` untuk klip video dengan `linkAudio: false` tetap melakukan *overwrite* pada `A1` lebih dulu sebelum menghapus audio bawaan klip video tersebut — jika `A1` sudah diisi VO sebelumnya, **VO akan terhapus!**
   - **Wajib:** Tempatkan seluruh track video (`V1`–`V6`) terlebih dahulu, **baru** tempatkan seluruh klip VO pada `A1` (`trackIndex: 0`), lalu **verifikasi wajib via `list_sequence_tracks`** untuk memastikan 100% klip VO di `A1` utuh dari `0.00s` sampai akhir sebelum export!
3. **Source Time Keyframe pada Still Image (PNG/JPG):**
   - Still image di Premiere Pro memiliki `inPoint` internal **`3599.96666666667`** (`00:59:59:29`).
   - Semua `add_keyframe` pada PNG/JPG **wajib** menggunakan `time = 3599.9667 + localOffsetSeconds`.
   - Untuk klip video/audio yang di-trim (`sourceInPoint`), keyframe menggunakan `sourceInPoint + localOffsetSeconds`.
4. **Aturan 1-Frame `sourceOutPoint`:**
   - `sourceOutPoint` bersifat inklusif frame terakhir (1 frame lebih pendek dari `out - in`). Tambahkan **`+0.0334` detik** pada `sourceOutPoint` agar tidak timbul celah 1 frame.
5. **Satuan Posisi (`Position`):**
   - `set_clip_properties` / `set_clip_properties_batch` memakai **piksel** (`{ x: 540, y: 960 }`).
   - `add_keyframe` (`Motion > Position`) dan `set_clip_anchor_point` memakai **koordinat ternormalisasi `0..1`** (`[x/1080, y/1920]`).
6. **Animasi Maskot "Muter Samping" (`Basic 3D > Swivel`):**
   - **DILARANG** memutar maskot 2D memakai `Motion > Rotation` 360° (sumbu Z / muter roda).
   - **Wajib:** Panggil `apply_effect(effectName: "Basic 3D")` **tanpa objek `parameters`** (menghindari bug double-quote parameter di MCP server), lalu animasikan `Swivel` via `add_keyframe`:
     - Masuk: `0.00s (-90°)` → `0.24s (+8°)` → `0.38s (0°)`.
     - Keluar: `dur - 0.25s (0°)` → `dur - 0.02s (+90°)`.
   - **Jangan panggil `set_keyframe_interpolation`** pada Premiere 2021 (akan melempar `Invalid parameter` dan mereset nilai keyframe menjadi `0`). Simulasikan *ease-out* / *overshoot* dengan 3–5 keyframe bertahap.
7. **Media Cache Busting untuk PNG & `.mov` Subtitle yang Diperbarui:**
   - Jika menimpa file PNG atau `.mov` overlay yang sudah terimpor di Premiere, Premiere 2021 sering merender cache lama. Selalu simpan revisi grafis/subtitle dengan **nama file baru** (mis. `00_vacuum_grid_v2.png`, `subtitles_v3_sync_v2.mov`) lalu impor & overwrite di timeline.
8. **Kalibrasi Audio dB:**
   - `Volume > Level` menggunakan skala linear `10^((dB - 15) / 20)` (`0.17783 = 0 dB`). Gunakan `adjust_audio_levels` dan `add_audio_keyframes` yang menangani konversi otomatis.
   - Jangan gunakan `move_clip_to_track` pada klip audio di Premiere 2021 (bug `placed.move is not a function` meninggalkan klip duplikat).

---

## 3. Pipeline Audio Clarity EQ (Anti-Ngebas — Wajib untuk Semua VO & Bank Suara)

Rekaman mic HP SYAEFUR cenderung memiliki penumpukan bass/boomy (`100–300 Hz`) dan jeda antar-frasa. Proses semua file VO & bank suara dengan `ffmpeg` menjadi `.wav` 48 kHz stereo bersih di `02_voice\clean\` sebelum diimpor ke Premiere (jangan pernah menimpa file asli):

```text
silenceremove=start_periods=1:start_duration=0.04:start_threshold=-34dB:stop_periods=-1:stop_duration=0.16:stop_threshold=-34dB,
areverse,silenceremove=start_periods=1:start_duration=0.04:start_threshold=-34dB,areverse,
atempo=1.08,
highpass=f=130,
equalizer=f=230:t=q:w=1.2:g=-5.0,
equalizer=f=450:t=q:w=1.2:g=-1.8,
equalizer=f=3200:t=q:w=1.2:g=4.0,
equalizer=f=7800:t=q:w=1.0:g=2.5,
acompressor=threshold=-18dB:ratio=3.2:attack=5:release=60:makeup=3,
alimiter=limit=0.89:attack=3:release=40,
volume=+3.0dB,
alimiter=limit=0.90:attack=2:release=30
```

- **Target hasil V2 (Energi Tinggi):** `mean_volume` sekitar **`-12,5` s.d. `-14,0 dB`**, `max_volume` **`-3,0 dB`** per klip.
- **Standar V3 — Gentle Vocal Leveling (Meredam Teriakan Keras Biar Halus & Hangat):**
  Jika VO memiliki bagian nada tinggi/teriakan yang terlalu keras, gunakan rantai leveling lembut berikut agar suara rata, hangat, dan tidak menusuk telinga:
  ```text
  silenceremove=start_periods=1:start_duration=0.04:start_threshold=-34dB:stop_periods=-1:stop_duration=0.16:stop_threshold=-34dB,
  areverse,silenceremove=start_periods=1:start_duration=0.04:start_threshold=-34dB,areverse,
  atempo=1.10,
  afftdn=nf=-24,
  highpass=f=125,
  equalizer=f=230:t=q:w=1.2:g=-4.0,
  equalizer=f=2800:t=q:w=1.2:g=2.4,
  equalizer=f=5500:t=q:w=1.0:g=-1.8,
  acompressor=threshold=-20dB:ratio=3.5:attack=4:release=80:makeup=1,
  dynaudnorm=f=150:g=11:p=0.72:m=6,
  alimiter=limit=0.70:attack=2:release=40
  ```
  - **Target mix V3:** VO (`A1`) `0 dB` (`mean -18 dB`, `max -3 dB`) | BGM (`A3`) **`-21 dB`** (+ fade-out 1,5s akhir) | SFX Whoosh (`A4`) **`-9 dB`** | SFX Impact/Pop/Bell (`A2`) **`-7 dB`** | Meme cutaway (`A1` gap) **`-5 dB`**. Hasil gabungan MP4: `mean -18,3 dB`, `max -1,5 dB` (nol clipping, nyaman didengar).

---

## 4. Standar Visual V2 & Upgrade V3 (No Static 2D Slideshow!)

- **Layer Map 9:16 Terverifikasi (6 Video × 4 Audio):**
  - `V1`: Footage bergerak 3D (Gameplay 60/120fps, Skin Showcase 60fps, atau Trailer CG 3D resmi HOK — **hindari slideshow gambar diam 2D**).
  - `V2`: Grid Vacuum **Transparan Tengah** (`y=500..1380` 100% transparan; gradasi gelap + garis grid halus hanya di atas & bawah).
  - `V3`: Maskot setengah badan — **`Scale 80%`** di tengah dengan `Basic 3D Swivel` pada Opening/Twist/Closing; perkecil ke **`Scale 30%`** di pojok kanan bawah (`{x: 885, y: 1280}`) saat tutorial UI agar tidak menutup tombol.
  - `V4`: Top Badge Urgent, Kartu Info/Statistik Item-Hero, atau Meme Cutaway (polaroid frame untuk klip 360p; `ffmpeg colorkey` transparan untuk meme green-screen).
  - `V5`: **Panah Merah Presisi + Pill Label (`KLIK EVENT!`, `PILIH INI!`, `KLIK TUKAR!`)** — **WAJIB** ukur koordinat tombol dulu memakai frame grid `10×10` (`drawgrid=w=108:h=192`) agar ujung panah tepat ke tombol, bukan lingkaran meleset!
  - `V6`: **Subtitle Kinetik 30fps Zero-Delay Zona Aman HP (`y=1340–1720`)** — standar V3 **WAJIB** menggunakan video RGBA transparan 30fps (`-c:v png`, mis. `subtitles_v3_sync_v2.mov`):
    - **Animasi Anti-Kaku:** *Elastic pop-in*, *spring bounce* pada kata aktif (`scale 0.92 → 1.28 → 1.14`), rotasi dinamis bergantian **`±3,4°`**, dan pill warna kontras menyala **1-per-1 kata**.
    - **Aturan Anti-Delay (WAJIB!):** JANGAN pernah mengira-ngira batas kalimat secara manual! Jalankan deteksi jeda audio resolusi **50ms** pada seluruh WAV bersih + audit dengar potongan audio per segmen (`5–10s`) untuk mengunci timestamp tepat setiap frasa, lalu beri **lead-in `-0,04s`** (1 frame lebih awal dari onset suara) agar tulisan terasa 100% instan!
- **Zoom Punch V3 & Pre-Cut 30fps:** Untuk rekaman HP 100–120fps VFR berukuran gigabyte (`>1 GB`), **pre-cut dulu** menjadi klip 30fps `1080×1920` H.264 ringan (`clip_01..04.mp4`) lengkap dengan Zoom Punch (`100% → 112% → 100%`) dan blurred vertical background untuk papan skor sebelum masuk Premiere agar timeline & export super mulus.

---

## 5. Export H.264 & Verifikasi Wajib (Anti-Bisu & Anti-Meleset)

1. Simpan proyek (`save_project`).
2. Jalankan `export_sequence` ke `D:\content\06_READY_TO_POST\TANGGAL_judul_PLATFORM_v1.mp4` (naikkan `v2`, `v3`; **jangan pernah gunakan kata `final`**) dengan preset:
   `C:\Program Files\Adobe\Adobe Media Encoder 2021\MediaIO\systempresets\4E49434B_48323634\00 - Match Source - High bitrate.epr`.
3. **Verifikasi Wajib Setelah Render Selesai:**
   - Cek ukuran file, `duration`, `width×height`, `fps`, `sample_rate` dengan `ffprobe`.
   - Cek `mean_volume` & `max_volume` dengan `ffmpeg -af volumedetect` (target gabungan sekitar `-13` s.d. `-16 dB`, tidak bisu).
   - **Dengarkan audio MP4 hasil export** (ekstrak MP3 ringan) untuk memastikan tidak ada segmen VO yang hilang.
   - **Ekstrak & periksa visual 4–6 frame kunci** (Opening, Meme, Gameplay/Panah, Kartu Info, Closing) sebelum menyatakan selesai ke kreator.
