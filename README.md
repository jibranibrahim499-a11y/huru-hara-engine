# OikosLedger — Economics Engine (prototype)

Website ekonomi dengan 4 fitur: **basis pengetahuan** (buku/jurnal), **berita**
ekonomi terkini, **analitik** indikator makro, dan **asisten AI**. Backend
FastAPI, frontend server-rendered (Jinja2) + sedikit JS vanilla, database
SQLite (gampang diganti Postgres nanti).

> "OikosLedger" itu nama sementara — cari & ganti di `templates/base.html`
> kalau kamu sudah punya nama produk sendiri.

## Status tiap fitur

| Fitur | Status | Butuh API key? |
|---|---|---|
| Basis Pengetahuan | Aktif, data contoh sudah di-seed | Tidak |
| Analitik (PDB/inflasi/pengangguran) | **Terhubung ke API asli** (World Bank Open Data) | Tidak |
| Berita | **Terhubung ke API asli** (NewsAPI.org) | **Ya** — `NEWS_API_KEY` |
| Asisten AI | **Terhubung ke API asli** (Claude / Anthropic) | **Ya** — `ANTHROPIC_API_KEY` |

## Menjalankan di lokal

```bash
pip install -r requirements.txt
cp .env.example .env
# edit .env — isi ANTHROPIC_API_KEY dan NEWS_API_KEY
uvicorn app.main:app --reload
```

Buka **http://localhost:8000**
