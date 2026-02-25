# gator 🐊 — RSS Aggregator CLI

`gator` adalah CLI RSS aggregator sederhana yang:
- Menyimpan **users**, **feeds**, **feed_follows**, dan **posts** ke **PostgreSQL**
- Mengambil RSS feed secara berkala (long-running) dan menyimpan post baru
- Menampilkan post dari feed yang kamu follow langsung di terminal

> Proyek ini dibuat mengikuti guided project Boot.dev.

---

## Prasyarat

- **Go**
- **PostgreSQL** (v15+ direkomendasikan)

---

## Install

### Install dari GitHub (setelah repo kamu public)
Ganti `<username>/<repo>` dengan repo kamu:

```bash
go install github.com/<username>/<repo>@latest
