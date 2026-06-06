# SOP Workflow Video untuk Host Lab

Dokumen ini menetapkan cara aman menjalankan workflow video pada host lab.

## Profil host yang diasumsikan

- CPU terbatas
- RAM terbatas dibanding workstation/render node
- storage lokal bukan archive permanen
- cocok untuk orchestration + pemrosesan terbatas

## Prinsip utama

1. **n8n adalah orchestrator, bukan render farm**
2. **pemrosesan video berat dijalankan di `media-worker`, bukan di container `n8n`**
3. **satu workflow video berat berjalan satu waktu**
4. **file temp harus dibersihkan**
5. **output akhir jangan dibiarkan menumpuk lama di host**
6. **workflow harus dibatasi durasi dan ukuran file**

## Struktur kerja file

Gunakan folder berikut:

```text
work/
  input/
  temp/
  output/
```

### Aturan folder

- `input/` = file unduhan awal
- `temp/` = file antara / intermediate
- `output/` = hasil final siap upload

## Pola workflow yang direkomendasikan

### 1. Download
- unduh video ke `work/input/`
- validasi ukuran file
- validasi durasi bila bisa

### 2. Analisa
- baca metadata dasar
- cek codec/resolution/durasi
- putuskan apakah perlu transcode penuh atau cukup trim ringan

### 3. Proses di media-worker
- langkah berat (`yt-dlp`, `ffmpeg`, analisa media) dijalankan di container `media-worker`
- `n8n` hanya mengatur input, command, dan alur hasil
- `media-worker` bekerja pada volume bersama `work/`

### 4. Proses ffmpeg
- tulis hasil sementara ke `work/temp/`
- hasil final ke `work/output/`
- hindari chain ffmpeg terlalu panjang dalam satu langkah bila bisa dipisah

### 5. Upload
- upload hasil final ke tujuan
- verifikasi sukses

### 6. Cleanup
- hapus file `temp/`
- hapus `input/` jika tidak lagi dibutuhkan
- simpan `output/` hanya bila perlu

## Batas aman operasional

### Concurrency
- **maks 1 workflow video berat pada satu waktu**

### Ukuran file
- jangan mulai dari file sangat besar tanpa budget storage jelas
- workflow harus menolak file yang melewati ambang yang Ayang tentukan

### Timeout
- workflow video harus punya timeout yang jelas
- kalau proses lebih cocok dijalankan sebagai job panjang terpisah, jangan paksa di langkah n8n tunggal

## Larangan

- jangan jalankan banyak transcode paralel
- jangan simpan file video mentah lama-lama
- jangan campur render berat dengan banyak workflow non-video aktif bersamaan
- jangan jadikan host ini tempat arsip media permanen

## Rekomendasi implementasi n8n

- gunakan node command / shell dengan path kerja eksplisit
- command berat harus diarahkan ke `media-worker`, bukan dieksekusi langsung di container `n8n`
- selalu log:
  - source url
  - nama file input
  - nama file output
  - durasi proses
  - ukuran file
- tambahkan jalur gagal untuk cleanup

## Upgrade path nanti

Kalau kebutuhan makin berat:

1. pertahankan pemisahan media worker dari n8n utama
2. tambahkan storage eksternal
3. tambahkan queue mode
4. pindahkan render berat ke host yang lebih kuat
