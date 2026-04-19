# Tutorial Lengkap Install 9Router di Ubuntu + Integrasi dengan OpenClaw

Panduan step-by-step install **9Router** di Ubuntu dan menghubungkannya ke **OpenClaw** agar Anda bisa pakai model AI gratis/murah (iFlow, Qwen, Kiro, GLM, MiniMax, dll) tanpa harus bayar langganan Claude Pro atau OpenAI API.

---

## Apa Itu 9Router dan Kenapa Perlu?

**9Router** adalah smart router/proxy lokal yang:
- Berjalan di komputer Anda di port `20128`
- Menggabungkan 40+ provider AI (Anthropic, OpenAI, Gemini, iFlow, Qwen, GLM, dll) ke dalam satu endpoint OpenAI-compatible
- Auto-fallback: kalau model utama kena rate limit, otomatis pindah ke model backup
- Bisa pakai model **gratis unlimited** (iFlow, Qwen, Kiro) sebagai otak OpenClaw

**Arsitektur integrasi:**

```
[OpenClaw] ──► [9Router :20128] ──► [iFlow / Qwen / Claude / GPT / ...]
                                        (pilih otomatis dari tier gratis → murah → berbayar)
```

**Keuntungan connect OpenClaw ke 9Router:**
- ✅ **Gratis** — pakai model `if/glm-4.7`, `if/kimi-k2-thinking`, dll tanpa bayar
- ✅ **Tidak kena rate limit** — kalau satu provider habis, otomatis pindah provider lain
- ✅ **Ganti model tanpa restart** — tinggal ubah di dashboard 9Router
- ✅ **Lebih privat** — request Anda tetap melewati komputer sendiri dulu

---

## Prasyarat

| Item | Keterangan |
|---|---|
| **OS** | Ubuntu 22.04 / 24.04 / 26.04 |
| **Node.js** | Versi 20+ (untuk 9Router), versi 22.14+ atau 24 (untuk OpenClaw) |
| **OpenClaw** | Sudah ter-install (lihat tutorial sebelumnya) |
| **RAM** | Minimal 2 GB |
| **Port** | `20128` (9Router dashboard) harus bebas |

---

## BAGIAN 1 — Install 9Router di Ubuntu

### Langkah 1 — Pastikan Node.js Sudah Terpasang

9Router butuh Node.js 20+. Cek dulu versi Anda:

```bash
node --version
```

Kalau belum ada atau versinya di bawah 20, install dulu:

```bash
# Install Node.js 22 via NodeSource (direkomendasikan)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# Verifikasi
node --version   # harus v22.x.x atau lebih baru
npm --version
```

### Langkah 2 — Install 9Router via npm

Cara paling cepat:

```bash
npm install -g 9router
```

Kalau kena error permission (EACCES), setup npm prefix di home dir dulu:

```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
npm install -g 9router
```

### Langkah 3 — Jalankan 9Router

```bash
9router
```

Anda akan melihat output seperti:

```
🎉 9Router running at http://localhost:20128
Dashboard: http://localhost:20128/dashboard
```

Biarkan terminal ini terbuka, atau jalankan di background (lihat Langkah 5).

### Langkah 4 — Akses Dashboard

Buka browser:

```
http://localhost:20128
```

**Login pertama kali:**
- Password default: `123456`
- **Wajib ganti password** setelah login pertama di menu Settings

### Langkah 5 — Jalankan 9Router sebagai Service (Background)

Supaya 9Router auto-start saat boot dan restart kalau crash, pakai **PM2** atau **systemd**.

#### Opsi A — PM2 (paling mudah)

```bash
# Install PM2
npm install -g pm2

# Jalankan 9router dengan PM2
pm2 start 9router --name 9router

# Simpan config biar auto-start saat boot
pm2 save
pm2 startup
# → copy dan jalankan command yang ditampilkan (biasanya pakai sudo)

# Perintah umum
pm2 status             # cek status
pm2 logs 9router       # lihat log real-time
pm2 restart 9router    # restart
pm2 stop 9router       # stop
```

#### Opsi B — systemd user service

Buat file service:

```bash
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/9router.service
```

Isi dengan:

```ini
[Unit]
Description=9Router - AI Model Router
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/9router
Restart=on-failure
RestartSec=5
Environment="PORT=20128"
Environment="HOSTNAME=0.0.0.0"

[Install]
WantedBy=default.target
```

**Catatan:** Ganti `/usr/bin/9router` dengan hasil `which 9router` di terminal Anda.

Lalu enable dan jalankan:

```bash
systemctl --user daemon-reload
systemctl --user enable 9router
systemctl --user start 9router

# Cek status
systemctl --user status 9router

# Agar tetap jalan setelah logout
sudo loginctl enable-linger $USER
```

---

## BAGIAN 2 — Konfigurasi Provider AI di 9Router

Setelah dashboard terbuka, Anda perlu minimal satu provider untuk dipakai. Saya rekomendasikan mulai dari **iFlow** karena gratis unlimited.

### Opsi 1 — iFlow (GRATIS, Unlimited, Direkomendasikan)

iFlow memberikan akses gratis tak terbatas ke 8+ model termasuk GLM-4.7, Kimi K2, Qwen3, DeepSeek R1.

1. Di dashboard 9Router: **Providers** → klik **Connect iFlow**
2. Klik tombol **Login with iFlow**
3. Browser akan terbuka ke halaman iFlow OAuth — login/daftar
4. Authorize aplikasi
5. Kembali ke dashboard — status provider harus jadi **Connected** ✅

**Model yang tersedia setelah connect:**
- `if/glm-4.7` — bagus untuk coding dan general
- `if/kimi-k2-thinking` — bagus untuk reasoning kompleks
- `if/qwen3-coder-plus` — bagus untuk coding
- `if/minimax-m2` — bagus untuk long context
- `if/deepseek-r1` — reasoning model

### Opsi 2 — Qwen (GRATIS)

1. Dashboard → **Providers** → **Connect Qwen**
2. Ikuti device code authorization (masukkan kode di browser)
3. Setelah terkoneksi, tersedia:
   - `qw/qwen3-coder-plus`
   - `qw/qwen3-coder-flash`

### Opsi 3 — Kiro (Claude GRATIS via AWS)

1. Dashboard → **Providers** → **Connect Kiro**
2. Login dengan AWS Builder ID, Google, atau GitHub
3. Model yang tersedia:
   - `kr/claude-sonnet-4.5`
   - `kr/claude-haiku-4.5`

### Opsi 4 — Anthropic/OpenAI (Berbayar, Kualitas Premium)

Kalau Anda sudah punya subscription Claude Pro atau punya API key berbayar:

1. Dashboard → **Providers** → **Add API Key**
2. Pilih provider (Anthropic / OpenAI)
3. Paste API key Anda
4. Pilih model yang tersedia

### (Opsional) Buat Combo untuk Auto-Fallback

Kombinasikan beberapa model jadi satu "combo" yang otomatis fallback kalau satu provider kena limit:

1. Dashboard → **Combos** → **Create New**
2. Beri nama, contoh: `openclaw-free`
3. Pilih urutan model:
   1. `if/glm-4.7` (primary - iFlow gratis)
   2. `if/kimi-k2-thinking` (backup - iFlow gratis)
   3. `qw/qwen3-coder-plus` (emergency - Qwen gratis)
4. Save

Nanti di OpenClaw tinggal pakai nama combo `openclaw-free` alih-alih model tunggal.

### Langkah Penting — Copy API Key dari Dashboard

1. Di dashboard 9Router, buka menu **API Keys** atau **CLI Tools**
2. Copy API key yang ditampilkan (formatnya sesuatu seperti `sk_9router_xxxxx`)
3. Simpan — akan dipakai di Bagian 3

---

## BAGIAN 3 — Connect OpenClaw ke 9Router

Sekarang bagian utamanya: hubungkan OpenClaw agar pakai 9Router sebagai sumber LLM.

### Metode A — Lewat Dashboard 9Router (Paling Mudah)

1. Di dashboard 9Router, buka **CLI Tools** → **OpenClaw**
2. Pilih model atau combo yang mau dipakai (contoh: `if/glm-4.7` atau combo `openclaw-free`)
3. Klik **Apply**

Dashboard akan otomatis memodifikasi config OpenClaw di `~/.openclaw/openclaw.json`.

### Metode B — Edit Manual Config OpenClaw

Kalau opsi dashboard tidak jalan, edit manual:

```bash
nano ~/.openclaw/openclaw.json
```

Tambahkan atau modifikasi bagian `models` dan `agents.defaults.model` seperti berikut:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "9router/if/glm-4.7"
      }
    }
  },
  "models": {
    "providers": {
      "9router": {
        "baseUrl": "http://127.0.0.1:20128/v1",
        "apiKey": "sk_9router_xxxxx",
        "api": "openai-completions",
        "models": [
          {
            "id": "if/glm-4.7",
            "name": "glm-4.7 (via iFlow)"
          },
          {
            "id": "if/kimi-k2-thinking",
            "name": "Kimi K2 (via iFlow)"
          },
          {
            "id": "qw/qwen3-coder-plus",
            "name": "Qwen3 Coder"
          }
        ]
      }
    }
  }
}
```

**Ganti:**
- `sk_9router_xxxxx` → API key Anda dari dashboard 9Router
- `primary` → ke model yang ingin dipakai

**⚠️ PENTING:** Gunakan `127.0.0.1` **bukan** `localhost`. Dari dokumentasi 9Router: *"OpenClaw only works with local 9Router. Use `127.0.0.1` instead of `localhost` to avoid IPv6 resolution issues."*

Simpan file (`Ctrl+O`, `Enter`, `Ctrl+X`).

### Langkah Restart OpenClaw

Agar config baru terbaca:

```bash
# Kalau pakai systemd
systemctl --user restart openclaw

# Kalau pakai PM2
pm2 restart openclaw

# Atau manual
openclaw gateway restart
```

---

## BAGIAN 4 — Verifikasi Koneksi

### Test 1 — Cek 9Router Running

```bash
curl http://127.0.0.1:20128/v1/models \
  -H "Authorization: Bearer sk_9router_xxxxx"
```

Harus return list model dalam format JSON.

### Test 2 — Cek OpenClaw Doctor

```bash
openclaw doctor
```

Harus tidak ada error, dan model primary menunjukkan `9router/...`.

### Test 3 — Chat Lewat CLI

```bash
openclaw chat
```

Ketik:
```
Halo, kamu pakai model apa?
```

Jika responsnya keluar lancar, koneksi sudah beres.

### Test 4 — Monitor di Dashboard 9Router

Buka `http://localhost:20128/dashboard` → lihat **Usage Analytics**. Setiap kali OpenClaw request ke LLM, counter di dashboard akan bertambah dan Anda bisa lihat:
- Provider mana yang dipakai
- Token usage
- Latency

---

## BAGIAN 5 — Contoh Skenario Lengkap

### Skenario: OpenClaw 100% Gratis via iFlow

**Goal:** Pakai OpenClaw dengan biaya $0/bulan.

**Setup:**

1. Install 9Router (Bagian 1)
2. Connect iFlow di dashboard (Bagian 2 - Opsi 1)
3. Buat combo `openclaw-free` dengan 3 model iFlow sebagai fallback
4. Config OpenClaw:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "9router/openclaw-free"
      }
    }
  },
  "models": {
    "providers": {
      "9router": {
        "baseUrl": "http://127.0.0.1:20128/v1",
        "apiKey": "sk_9router_xxxxx",
        "api": "openai-completions",
        "models": [
          { "id": "openclaw-free", "name": "Free Combo (iFlow)" }
        ]
      }
    }
  }
}
```

5. Restart OpenClaw
6. Chat via Telegram/CLI — semua request mengalir ke iFlow gratis

**Hasil:** OpenClaw jalan penuh, bisa baca email, kontrol browser, dll — semua gratis.

---

## Troubleshooting

### "Connection refused" saat OpenClaw panggil 9Router

- Pastikan 9Router running: `curl http://127.0.0.1:20128/dashboard`
- Cek process: `pm2 status` atau `systemctl --user status 9router`
- Pakai `127.0.0.1` bukan `localhost` di config

### "Invalid API key" di OpenClaw

- Copy ulang API key dari dashboard 9Router → **API Keys**
- Update `~/.openclaw/openclaw.json`, pastikan tidak ada spasi/newline
- Restart OpenClaw setelah edit config

### Model tidak muncul di OpenClaw

- Pastikan provider sudah **Connected** (hijau) di dashboard 9Router
- Model ID harus exact match — `if/glm-4.7`, bukan `glm-4.7` saja
- Coba `curl http://127.0.0.1:20128/v1/models` untuk lihat list valid

### Port 20128 sudah dipakai

```bash
# Cari proses yang memakai
sudo lsof -i :20128

# Atau ubah port 9router lewat env var
PORT=20129 NEXT_PUBLIC_BASE_URL=http://localhost:20129 9router
```

Jangan lupa update `baseUrl` di config OpenClaw ke port baru.

### iFlow/Qwen token expired

Di dashboard 9Router: **Providers** → provider yang bermasalah → klik **Reconnect**. Token OAuth akan refresh otomatis.

### Dashboard tidak bisa diakses dari komputer lain

Default 9Router bind ke `localhost`. Kalau mau akses dari HP/komputer lain di LAN:

```bash
# Stop service
pm2 stop 9router

# Jalankan ulang dengan HOSTNAME=0.0.0.0
HOSTNAME=0.0.0.0 PORT=20128 pm2 start 9router --name 9router
```

**⚠️ Keamanan:** kalau bind ke `0.0.0.0`, siapa pun di jaringan bisa akses. Aktifkan `REQUIRE_API_KEY=true` dan ganti `JWT_SECRET` + `INITIAL_PASSWORD`.

---

## Konfigurasi Keamanan Produksi (Penting)

Kalau mau expose 9Router ke internet atau multi-user, **wajib**:

1. **Ganti password default**:
   ```bash
   export INITIAL_PASSWORD="password-kuat-anda"
   ```
2. **Ganti JWT secret**:
   ```bash
   export JWT_SECRET="$(openssl rand -hex 32)"
   ```
3. **Require API key untuk endpoint /v1**:
   ```bash
   export REQUIRE_API_KEY=true
   ```
4. **Pakai reverse proxy** (nginx/caddy) dengan HTTPS
5. **Aktifkan Secure cookie**:
   ```bash
   export AUTH_COOKIE_SECURE=true
   ```

---

## Update 9Router

```bash
# Kalau install via npm
npm update -g 9router
pm2 restart 9router

# Atau reinstall
npm uninstall -g 9router
npm install -g 9router
```

---

## Uninstall 9Router

```bash
# Stop service
pm2 stop 9router && pm2 delete 9router
# atau
systemctl --user stop 9router && systemctl --user disable 9router

# Hapus binary
npm uninstall -g 9router

# Hapus data (hati-hati, config OAuth token hilang)
rm -rf ~/.9router
```

Jangan lupa juga kembalikan config OpenClaw di `~/.openclaw/openclaw.json` agar tidak merujuk ke 9Router lagi.

---

## Ringkasan Alur Quick-Start

Berikut perintah minimal dari nol sampai OpenClaw jalan pakai 9Router gratis:

```bash
# 1. Install Node.js
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# 2. Install 9router
npm install -g 9router
pm2 start 9router --name 9router    # jalankan di background
pm2 save && pm2 startup

# 3. Buka http://localhost:20128, login (password: 123456), ganti password,
#    connect iFlow (Providers → Connect iFlow), copy API key

# 4. Install OpenClaw (lihat tutorial sebelumnya)
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard

# 5. Edit config OpenClaw untuk pakai 9router
nano ~/.openclaw/openclaw.json
# (masukkan block "9router" provider seperti di Bagian 3)

# 6. Restart OpenClaw
systemctl --user restart openclaw

# 7. Test
openclaw chat
```

---

## Referensi

- 9Router GitHub: https://github.com/decolua/9router
- 9Router Website: https://9router.com
- OpenClaw Docs: https://docs.openclaw.ai
- OpenClaw GitHub: https://github.com/openclaw/openclaw
- Video tutorial 9Router + Claude Code: https://www.youtube.com/watch?v=raEyZPg5xE0

---

*Tutorial ini disusun berdasarkan README resmi 9Router per April 2026 (v0.3.83) dan dokumentasi OpenClaw. Model, harga, dan fitur dapat berubah — selalu cek sumber resmi.*
