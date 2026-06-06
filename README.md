# n8n Lab Template

Template ini disiapkan untuk diletakkan di repo final:

```text
/home/<user>/n8n
```

Contoh:

```text
/home/aprildualapan45/n8n
/home/warungbudina/n8n
```

## Isi template

- `Dockerfile.media-worker`
- `docker-compose.yml`
- `.env.example`
- `.gitignore`
- `VIDEO-WORKFLOW-SOP.md`

## Karakter template

- `n8n` memakai image stock `n8nio/n8n:1.123.41`
- `media-worker` terpisah membawa `ffmpeg` + `python3` + `yt-dlp`
- single-instance `n8n`
- `postgres` tunggal
- `cloudflared` bawaan compose
- `media-worker` idle sampai dipakai workflow
- bind ke localhost saja
- cocok untuk host lab yang resource-nya terbatas
- belum memakai queue mode / distributed worker

## Kenapa template ini dipilih

Host lab saat ini cukup untuk:

- `n8n` utama
- `postgres` kecil-menengah
- reverse proxy / tunnel

Template ini sengaja menghindari:

- Redis
- queue mode
- worker banyak
- service tambahan yang belum perlu

## Struktur target di host

```text
/home/<user>/n8n/
  Dockerfile.media-worker
  docker-compose.yml
  .env
  .env.example
  .gitignore
  work/
    input/
    temp/
    output/
  n8n-data/
  postgres-data/
```

## Langkah nanti saat siap deploy

1. copy template ke `/home/<user>/n8n`
2. copy `.env.example` menjadi `.env`
3. isi `.env`
4. review value bersama Ayang
5. baru `docker compose up -d`

## Catatan penting

- template ini **belum dieksekusi**
- `.env` harus dicek manual dulu
- jika nanti domain khusus n8n dipakai, sesuaikan:
  - `N8N_HOST`
  - `WEBHOOK_URL`
  - `N8N_BIND_PORT`
- `yt-dlp` akan di-download saat build `media-worker`, jadi tidak perlu disimpan di repo
- `n8n` tidak lagi di-custom build; modifikasi tool video dipindah ke worker terpisah

## Final mapping rule

Repo final `/home/<user>/n8n` hanya menerima isi dari:

```text
/home/node/.openclaw/workspace/cloudshell-debug-lab/templates/n8n
```

Tidak perlu mencampur file lain dari luar template ini kecuali nanti Ayang setujui secara eksplisit.

## Mapping standard

Untuk project ini, mapping ke repo target mengikuti SOP umum:

```text
/home/node/.openclaw/workspace/cloudshell-debug-lab/PROJECT-MAPPING-SOP.md
```

Tool standar yang dipakai:

- `rsync`
- selalu mulai dari dry-run
