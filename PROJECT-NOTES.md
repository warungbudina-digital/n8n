# n8n Lab Notes

## Default assumptions

- host lab diakses lewat tunnel / reverse proxy
- n8n dibind ke localhost host
- reverse proxy akan meneruskan request ke port host `N8N_BIND_PORT`
- domain utama project ini: `n8n.obc-crypto.com`
- `n8n` memakai image stock `n8nio/n8n:1.123.41`
- `media-worker` adalah tempat tool video (`ffmpeg`, `python3`, `yt-dlp`)
- `yt-dlp` di-download saat build `media-worker` agar selalu update

## Resource stance

Template ini diasumsikan untuk host lab:

- CPU terbatas
- RAM moderat
- bukan production core

Karena itu baseline dipilih:

- `n8n` + `postgres` + `media-worker`
- tanpa Redis
- tanpa queue mode

## Future upgrade path

Jika nanti host cukup kuat dan workflow makin berat:

1. tambah `redis`
2. aktifkan queue mode
3. scale / pisah media worker lebih jauh
4. tambah backup policy

Tapi itu **bukan baseline awal**.
