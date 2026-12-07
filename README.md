# Deployment CV Inference

Repository deployment untuk menjalankan frontend dan backend CV Inference menggunakan Docker Compose. Image aplikasi diambil dari GitHub Container Registry (GHCR), sedangkan konfigurasi routing Caddy dan environment backend dikelola melalui repository ini.

Repository ini tidak melakukan build kode aplikasi. Perubahan aplikasi perlu dibuild dan dipublikasikan sebagai image dari repository frontend atau backend, kemudian tag image di `compose.yaml` diperbarui.

## Arsitektur

```mermaid
flowchart LR
    browser["Browser pengguna"]
    env[".env pada host"]
    config["caddy/Caddyfile pada host"]
    r2["Cloudflare R2"]

    subgraph host["Host Docker: komputer lokal atau VM"]
        subgraph network["Jaringan default Compose"]
            subgraph frontend["Service frontend"]
                caddy["Caddy: HTTP port 80"]
                files["Static files di /srv"]
                caddy -->|"request selain /api/*"| files
            end
            backend["Service backend: port 8000"]
            caddy -->|"/api/* melalui HTTP internal"| backend
        end
    end

    browser -->|"HTTP port 80"| caddy
    browser -.->|"Akses langsung port 8000 juga dipublikasikan"| backend
    config -->|"Bind mount read-only"| caddy
    env -->|"Environment saat container dibuat"| backend
    backend -.->|"Akses storage sesuai implementasi backend"| r2
```

### Pembagian tanggung jawab

| Komponen | Tanggung jawab |
| --- | --- |
| Image frontend | Menyediakan Caddy dan static files frontend di `/srv`. |
| `caddy/Caddyfile` | Mengatur penyajian file frontend dan reverse proxy API. |
| Image backend | Menjalankan layanan API pada port internal `8000`. |
| `compose.yaml` | Menentukan image, port host, jaringan, mount, dan environment container. |
| `.env` | Menyediakan konfigurasi backend, termasuk variabel R2. |

Tidak ada service Caddy terpisah: proses Caddy berjalan di dalam container `frontend`. Karena Caddyfile menggunakan `root * /srv` dan `file_server`, image frontend harus berisi file hasil build yang siap disajikan, termasuk `index.html`, serta menjalankan Caddy dengan konfigurasi yang dipasang ke `/etc/caddy/Caddyfile`.

### Alur request

1. Browser membuka `http://localhost` pada komputer yang menjalankan Docker, atau `http://IP-VM` jika aplikasi berjalan di VM.
2. Port `80` host meneruskan request ke Caddy pada port `80` container frontend.
3. Request `/api/*` diteruskan ke `http://backend:8000` melalui jaringan Compose. Prefix `/api` tetap dipertahankan: `/api/predict` diteruskan sebagai `/api/predict`.
4. Request lainnya dilayani dari static files di `/srv`.

Frontend sebaiknya memanggil API dengan URL relatif seperti `/api/predict`, sesuai endpoint backend yang tersedia. Dengan demikian, browser memakai host dan protokol halaman yang sedang dibuka. Nama `backend` adalah alamat internal antarkontainer, bukan hostname yang digunakan browser pengguna.

## Struktur repository

```text
.
├── compose.yaml       # Definisi service frontend dan backend
├── caddy/
│   └── Caddyfile      # Static file server dan reverse proxy API
├── .env.example       # Template konfigurasi backend
├── .env               # Konfigurasi lokal; diabaikan oleh Git
└── README.md
```

## Prasyarat

- Docker Engine dan Docker Compose dengan perintah `docker compose`.
- Akses jaringan untuk menarik image dari GHCR.
- Konfigurasi R2 yang diperlukan backend.
- Port host `80`, `443`, `5000`, dan `8000` tersedia, sesuai mapping Compose saat ini.
- Image frontend dan backend mendukung arsitektur CPU host.

Jika image GHCR bersifat privat, lakukan `docker login ghcr.io` menggunakan kredensial yang memiliki akses baca paket sebelum menarik image.

## Menjalankan aplikasi

Jalankan perintah berikut dari root repository.

### 1. Siapkan environment backend

Jika `.env` belum tersedia, salin template:

```bash
cp .env.example .env
```

Isi nilainya sesuai environment deployment:

```dotenv
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=
```

Variabel ini diberikan kepada container backend melalui `env_file`. File `.env` sudah diabaikan oleh Git. Jangan memasukkan kredensial ke image atau static files frontend. Kebutuhan variabel tambahan mengikuti implementasi image backend.

### 2. Validasi konfigurasi

```bash
docker compose config --quiet
```

Perintah ini memeriksa konfigurasi Compose tanpa menjalankan container dan tanpa menampilkan nilai environment. Validasi yang berhasil belum membuktikan bahwa aplikasi, port internal image, atau koneksi R2 berfungsi.

### 3. Tarik image dan jalankan service

```bash
docker compose pull
docker compose up -d
```

Image yang digunakan saat README ini dibuat:

| Service | Image |
| --- | --- |
| `frontend` | `ghcr.io/ridhaginanjar/cv-inference-fe:1.0.2` |
| `backend` | `ghcr.io/ridhaginanjar/cv-inference-be:1.0.2` |

`compose.yaml` menjadi acuan jika tag image berubah.

### 4. Periksa status dan akses

```bash
docker compose ps
docker compose logs --tail=100 frontend backend
```

Buka **http://localhost** untuk mengakses aplikasi di komputer yang menjalankan Docker. Uji juga satu fitur yang mengirim request ke backend untuk memeriksa alur frontend → Caddy → backend.

## Port dan protokol saat ini

| Mapping host → container | Kegunaan |
| --- | --- |
| `80:80` pada frontend | Pintu masuk HTTP yang dikonfigurasi oleh Caddyfile. |
| `443:443` pada frontend | Dipublikasikan, tetapi Caddyfile saat ini belum mengaktifkan listener HTTPS. |
| `5000:5000` pada frontend | Dipublikasikan, tetapi tidak digunakan oleh Caddyfile saat ini. |
| `8000:8000` pada backend | Akses langsung ke backend dari host, melewati Caddy. |

Memublikasikan port tidak membuat aplikasi otomatis mendengarkan pada port tersebut. Untuk desain saat ini, akses frontend melalui port `80`, bukan `5000`.

## Deployment ke VM

1. Siapkan Docker Engine dan Compose di VM.
2. Salin atau clone repository ini, lalu siapkan `.env` di VM menggunakan konfigurasi environment tujuan.
3. Izinkan akses TCP port `80` pada firewall VM dan firewall penyedia cloud untuk pengujian HTTP.
4. Jalankan langkah validasi, pull, dan startup di atas, lalu buka `http://IP-PUBLIK-VM`.

Untuk deployment dengan domain dan HTTPS, lakukan penyesuaian berikut sebelum digunakan:

- Arahkan DNS domain ke IP publik VM dan izinkan TCP port `80` serta `443`.
- Ganti site address `:80` di Caddyfile dengan domain, misalnya `app.example.com`. Caddy dapat mengelola HTTPS otomatis ketika domain dan akses jaringan sesuai.
- Tambahkan named volume ke `/data` pada service frontend untuk mempertahankan sertifikat dan data Caddy saat container diganti. Persistensi `/config` dapat ditambahkan jika diperlukan.
- Hapus mapping frontend `5000:5000` jika tidak ada layanan yang memakainya.
- Hapus mapping backend `8000:8000` jika seluruh akses API harus melewati Caddy. Caddy tetap dapat mengakses `backend:8000` melalui jaringan Compose.
- Tambahkan kebijakan restart, misalnya `restart: unless-stopped`, pada kedua service agar aplikasi dapat kembali berjalan setelah Docker atau host restart.

Konfigurasi repository saat ini masih memakai HTTP dan belum menyertakan penyesuaian operasional tersebut. Nama upstream `backend:8000` tetap sama ketika dipindahkan dari lokal ke VM.

## Mengelola deployment

```bash
# Mengikuti log aplikasi
docker compose logs -f --tail=100 frontend backend

# Memperbarui deployment setelah tag image atau konfigurasi diubah
docker compose pull
docker compose up -d

# Menghentikan dan menghapus container serta jaringan Compose
docker compose down
```

Setelah mengubah `.env`, gunakan `docker compose up -d` agar perubahan diterapkan melalui pembuatan ulang container yang terdampak. `docker compose restart` saja tidak memperbarui environment container.

Untuk kembali ke rilis sebelumnya, kembalikan tag image di `compose.yaml`, lalu jalankan pull dan startup kembali. Pastikan versi tersebut kompatibel dengan data dan dependency yang sedang digunakan.

## Troubleshooting

| Gejala | Hal yang diperiksa |
| --- | --- |
| Compose melaporkan `.env` tidak ditemukan | Buat `.env` dari template dan pastikan file berada di root repository. |
| Image gagal ditarik | Periksa nama/tag image, akses GHCR, autentikasi paket privat, dan dukungan arsitektur CPU. |
| Browser tidak dapat mengakses frontend | Gunakan HTTP port `80`; periksa status frontend, konflik port host, dan firewall jika memakai VM. |
| Caddy mengembalikan `502` untuk API | Periksa log backend, pastikan proses mendengarkan pada `0.0.0.0:8000`, dan backend dapat menerima request. |
| API mengembalikan `404` | Periksa endpoint backend. `handle /api/*` mempertahankan prefix `/api`; jika backend mengharapkan path tanpa prefix, sesuaikan routing. |
| Halaman utama tidak tersedia | Pastikan hasil build frontend berada di `/srv` dan memiliki `index.html`. |
| Refresh route frontend menghasilkan `404` | Jika frontend berupa SPA dengan client-side routing, pertimbangkan `try_files {path} /index.html` sebelum `file_server` pada handler frontend. Fallback ini belum ada dalam Caddyfile saat ini. |
| Frontend bekerja lokal tetapi API gagal di VM | Pastikan URL API frontend tidak tertanam sebagai `localhost:8000`; gunakan path relatif `/api/...` sesuai endpoint. |
| Akses HTTPS gagal | Konfigurasi saat ini hanya HTTP. Periksa konfigurasi domain, DNS, port, dan penyimpanan Caddy setelah mengaktifkan HTTPS. |
