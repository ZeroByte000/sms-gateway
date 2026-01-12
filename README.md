# SMS Gateway (Termux + Cloudflare Tunnel)

Struktur ini mendeskripsikan alur SMS gateway berbasis Termux agar dapat mengirim SMS memakai SIM card, terintegrasi dengan web yang diakses lewat internet melalui Cloudflare Tunnel, serta menyimpan riwayat SMS di SQLite dan membatasi pengiriman per nomor (cooldown 5 menit) untuk menghindari spam.

## Ringkasan Arsitektur

1. **Web Client** mengakses API publik.
2. **Cloudflare Tunnel** meneruskan trafik HTTPS ke server lokal di Termux.
3. **API Server (Termux)** menerima request, melakukan rate limit per nomor (5 menit), menulis ke SQLite, lalu memanggil **SMS Sender**.
4. **SMS Sender** memanggil `termux-sms-send` untuk mengirim SMS via SIM card.

## Struktur Direktori (Disarankan, Go)

```
.
├─ README.md
├─ go.mod
├─ cmd/
│  └─ sms-gateway/
│     └─ main.go              # HTTP API untuk send SMS
├─ internal/
│  ├─ handler/
│  │  └─ send_sms.go           # Endpoint /send
│  ├─ rate/
│  │  └─ limiter.go            # Logika cooldown per nomor (5 menit)
│  ├─ sms/
│  │  └─ sender.go             # Wrapper termux-sms-send
│  └─ storage/
│     ├─ sqlite.go             # Koneksi SQLite
│     └─ migrations/
│        └─ 001_init.sql       # Skema tabel
├─ cloudflared/
│  └─ config.yml              # Konfigurasi tunnel
├─ termux/
│  ├─ setup.sh                # Instalasi paket Termux
│  └─ run.sh                  # Menjalankan API + tunnel
└─ docs/
   └─ flow.md                 # Dokumentasi alur request
```

## Skema Database (SQLite)

Simpan riwayat SMS dan kontrol spam sederhana.

**Tabel: `sms_history`**
- `id` INTEGER PRIMARY KEY AUTOINCREMENT
- `phone_number` TEXT NOT NULL
- `message` TEXT NOT NULL
- `status` TEXT NOT NULL  
  Contoh: `queued`, `sent`, `failed`, `blocked`
- `provider_ref` TEXT NULL  
  Referensi dari perangkat/termux jika ada
- `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP

**Index:**
- Index pada `phone_number` dan `created_at` untuk cek cooldown.

**Contoh SQL:**

```sql
CREATE TABLE IF NOT EXISTS sms_history (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  phone_number TEXT NOT NULL,
  message TEXT NOT NULL,
  status TEXT NOT NULL,
  provider_ref TEXT,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_sms_history_phone_time
  ON sms_history (phone_number, created_at);
```

## Logika Cooldown 5 Menit

Tujuan: mencegah pengiriman SMS ke nomor yang sama dalam waktu < 5 menit.

**Langkah sebelum mengirim:**
1. Query `sms_history` untuk `phone_number` yang sama.
2. Ambil SMS terakhir (`ORDER BY created_at DESC LIMIT 1`).
3. Jika `now - created_at < 5 menit`, set status `blocked` dan hentikan.
4. Jika lolos, set status `queued`, kirim, lalu update ke `sent`/`failed`.

**Contoh Query:**

```sql
SELECT created_at
FROM sms_history
WHERE phone_number = ?
ORDER BY created_at DESC
LIMIT 1;
```

## Alur Request (High Level)

```
[Web Client]
    |
    v
[Cloudflare Tunnel] --> [API Server di Termux]
                                 |
                                 v
                         [Rate Limit 5 menit]
                                 |
                           (allowed?)
                          /         \
                         v           v
                 [Simpan: blocked]  [Simpan: queued]
                                         |
                                         v
                                [termux-sms-send]
                                         |
                                         v
                              [Update status sent/failed]
```

## Komponen Kunci

- **Termux API**: `termux-sms-send` digunakan untuk mengirim SMS.
- **SQLite**: penyimpanan ringan untuk history dan audit spam.
- **Cloudflare Tunnel**: mengekspos API lokal ke internet tanpa membuka port publik.
- **Rate Limit**: 1 SMS per nomor per 5 menit.
- **Go HTTP Server**: API ringan dan stabil untuk long-running service di Termux.

## Catatan Keamanan

- Pastikan API memakai autentikasi token untuk mencegah abuse.
- Batasi endpoint hanya untuk kebutuhan kirim SMS.
- Log semua request dan respons agar mudah audit.

## Instalasi (Termux)

1. **Update paket Termux**
   ```bash
   pkg update && pkg upgrade
   ```

2. **Install dependensi utama**
   ```bash
   pkg install golang termux-api sqlite git curl
   ```

3. **Install Cloudflare Tunnel**
   ```bash
   pkg install cloudflared
   ```

4. **Clone project**
   ```bash
   git clone https://github.com/ZeroByte000/sms-gateway
   cd sms-gateway
   ```

5. **Siapkan database**
   ```bash
   mkdir -p data
   sqlite3 data/sms_gateway.db < internal/storage/migrations/001_init.sql
   ```

## Konfigurasi Cloudflare Tunnel (Ringkas)

Contoh `cloudflared/config.yml` minimal:

```yml
tunnel: <TUNNEL_ID>
credentials-file: /data/data/com.termux/files/home/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: sms.example.com
    service: http://localhost:8080
  - service: http_status:404
```

Jalankan tunnel:

```bash
cloudflared tunnel run <TUNNEL_NAME>
```

## Menjalankan Server

Build dan jalankan API:

```bash
go build -o bin/sms-gateway ./cmd/sms-gateway
./bin/sms-gateway
```

Health check:

```bash
curl http://localhost:8080/health
```

## Penggunaan API (Contoh)

Contoh payload untuk endpoint `/send` (akan diimplementasikan di `internal/handler/send_sms.go`):

```json
{
  "phone_number": "+6281234567890",
  "message": "Halo dari Termux"
}
```

Contoh request:

```bash
curl -X POST http://localhost:8080/send \\
  -H "Content-Type: application/json" \\
  -d '{"phone_number":"+6281234567890","message":"Halo dari Termux"}'
```

## Next Steps (Opsional)

- Tambahkan autentikasi API key.
- Tambahkan queue sederhana jika volume tinggi.
- Tambahkan retry jika pengiriman gagal.
