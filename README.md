# 🏥 Sistem Informasi Rumah Sakit — RS Client-Server

Aplikasi manajemen rumah sakit berbasis **REST API** menggunakan **Node.js + Express + Sequelize (MySQL)**. Sistem ini mencakup manajemen dokter, pasien, rekam medis, jadwal dokter, dan transaksi pembayaran, dilengkapi autentikasi JWT dan kontrol akses berbasis role.

---

## 🗂️ Struktur Proyek

```
Project_RS_Client_Server/
├── config/
│   └── database.js          # Konfigurasi koneksi Sequelize ke MySQL
├── middleware/
│   ├── authMiddleware.js     # Verifikasi JWT token
│   └── roleMiddleware.js     # Kontrol akses berdasarkan role
├── models/
│   ├── User.js
│   ├── Dokter.js
│   ├── Pasien.js
│   ├── RekamMedis.js
│   ├── JadwalDokter.js
│   └── Transaksi.js
├── routes/
│   ├── authRoutes.js         # Register & Login
│   ├── dokterRoutes.js
│   ├── pasienRoutes.js
│   ├── rekamMedisRoutes.js
│   ├── jadwalRoutes.js
│   └── transaksiRoutes.js
├── project_client/           # Frontend (HTML/CSS/JS)
│   ├── index.html            # Halaman Login
│   ├── dashboard-dokter.html
│   ├── dashboard-pasien.html
│   ├── dashboard-jadwal.html
│   ├── dashboard-rekammedis.html
│   └── style.css
├── .env                      # Konfigurasi environment (tidak di-commit)
├── .env.example              # Template konfigurasi
├── index.js                  # Entry point server
└── package.json
```

---

## ⚙️ Prasyarat

- **Node.js** v18+
- **MySQL** (lokal atau cloud)
- **npm**

---

## 🚀 Cara Menjalankan

### 1. Clone & Install Dependensi

```bash
git clone <url-repo>
cd Project_RS_Client_Server
npm install
```

### 2. Konfigurasi Environment

Salin file `.env.example` menjadi `.env`, lalu sesuaikan isinya:

```bash
cp .env.example .env
```

```env
# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=password_mysql_kamu
DB_NAME=klinik_db
DB_DIALECT=mysql

# JWT Configuration
JWT_SECRET=ganti_dengan_secret_yang_kuat

# Server Configuration
PORT=3000
```

### 3. Buat Database

Buat database MySQL dengan nama sesuai `DB_NAME` di `.env` (default: `klinik_db`). Tabel akan dibuat otomatis oleh Sequelize saat server pertama kali dijalankan.

```sql
CREATE DATABASE klinik_db;
```

### 4. Jalankan Server

```bash
# Mode produksi
node index.js

# Mode development (auto-restart)
npx nodemon index.js
```

Server berjalan di: `http://localhost:3000`

---

## 🔐 Autentikasi & Role

Semua endpoint (kecuali `/api/auth`) dilindungi JWT. Sertakan token di header:

```
Authorization: Bearer <token>
```

Token didapat dari endpoint login dan berlaku selama **24 jam**.

| Role | Deskripsi |
|---|---|
| `resepsionis` | Akses penuh CRUD: dokter, pasien, jadwal, transaksi |
| `dokter` | Lihat data pasien yang ditanganinya, tambah & edit rekam medis |
| `admin` | Dapat membuat transaksi dan menghapus transaksi |

---

## 📡 Daftar Endpoint API

### 🔑 Auth — `/api/auth`

| Method | Endpoint | Deskripsi |
|---|---|---|
| `POST` | `/api/auth/register` | Daftarkan user baru |
| `POST` | `/api/auth/login` | Login dan dapatkan JWT token |

**Body Register:**
```json
{
  "username": "budi",
  "email": "budi@example.com",
  "password": "password123",
  "role": "resepsionis",
  "dokterId": null
}
```

**Body Login:**
```json
{
  "username": "budi",
  "password": "password123"
}
```

---

### 👨‍⚕️ Dokter — `/api/dokter`

| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| `GET` | `/api/dokter` | resepsionis, dokter | Lihat semua dokter |
| `GET` | `/api/dokter/:id` | resepsionis, dokter | Lihat detail dokter |
| `POST` | `/api/dokter` | resepsionis | Tambah dokter baru |
| `PUT` | `/api/dokter/:id` | resepsionis | Update data dokter |
| `DELETE` | `/api/dokter/:id` | resepsionis | Hapus dokter |

---

### 🧑‍🤝‍🧑 Pasien — `/api/pasien`

| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| `GET` | `/api/pasien` | resepsionis (semua), dokter (pasiennya saja) | Lihat daftar pasien |
| `GET` | `/api/pasien/:id` | resepsionis, dokter | Lihat detail pasien |
| `POST` | `/api/pasien` | resepsionis | Tambah pasien baru |
| `PUT` | `/api/pasien/:id` | resepsionis | Update data pasien |
| `DELETE` | `/api/pasien/:id` | resepsionis | Hapus pasien |

---

### 📋 Rekam Medis — `/api/rekam-medis`

| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| `GET` | `/api/rekam-medis` | resepsionis, dokter | Lihat semua rekam medis |
| `GET` | `/api/rekam-medis/:id` | resepsionis, dokter | Lihat detail rekam medis |
| `POST` | `/api/rekam-medis` | resepsionis, dokter | Tambah catatan baru |
| `PUT` | `/api/rekam-medis/:id` | dokter | Update rekam medis |
| `DELETE` | `/api/rekam-medis/:id` | resepsionis | Hapus rekam medis |

---

### 🗓️ Jadwal Dokter — `/api/jadwal`

| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| `GET` | `/api/jadwal` | resepsionis, dokter | Lihat semua jadwal |
| `POST` | `/api/jadwal` | resepsionis | Tambah jadwal baru |
| `PUT` | `/api/jadwal/:id` | resepsionis | Update jadwal |
| `DELETE` | `/api/jadwal/:id` | resepsionis | Hapus jadwal |

---

### 💰 Transaksi — `/api/transaksi`

| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| `GET` | `/api/transaksi` | semua role | Lihat semua transaksi |
| `GET` | `/api/transaksi/:id` | semua role | Lihat detail transaksi |
| `POST` | `/api/transaksi` | admin, resepsionis | Buat transaksi baru |
| `PUT` | `/api/transaksi/:id` | admin, resepsionis | Update status pembayaran |
| `DELETE` | `/api/transaksi/:id` | admin | Hapus transaksi |

> Total bayar dihitung otomatis: `totalBayar = biayaDokter + biayaObat`
> Status pembayaran: `"Belum Lunas"` atau `"Lunas"`

---

## 🧰 Teknologi yang Digunakan

| Teknologi | Versi | Fungsi |
|---|---|---|
| Node.js | v18+ | Runtime JavaScript |
| Express | ^5.2.1 | Framework REST API |
| Sequelize | ^6.37.8 | ORM untuk MySQL |
| mysql2 | ^3.22.3 | Driver MySQL |
| jsonwebtoken | ^9.0.3 | Autentikasi JWT |
| bcryptjs | ^3.0.3 | Enkripsi password |
| dotenv | ^17.4.2 | Manajemen environment variable |
| nodemon | ^3.1.14 | Auto-restart development |

---

## 🗄️ Relasi Database (ERD)

```
User ──────── Dokter (via dokterId, opsional)

Dokter ──< Pasien         (satu dokter, banyak pasien)
Dokter ──< JadwalDokter   (satu dokter, banyak jadwal)
Dokter ──< RekamMedis     (satu dokter, banyak rekam medis)
Pasien ──< RekamMedis     (satu pasien, banyak rekam medis)
RekamMedis ──< Transaksi  (satu rekam medis, banyak transaksi)
```

---

## 🖥️ Frontend (Client)

Halaman frontend tersedia di folder `project_client/` dan dapat dibuka langsung di browser:

| File | Deskripsi |
|---|---|
| `index.html` | Halaman login |
| `dashboard-dokter.html` | Manajemen data dokter |
| `dashboard-pasien.html` | Manajemen data pasien |
| `dashboard-jadwal.html` | Manajemen jadwal dokter |
| `dashboard-rekammedis.html` | Manajemen rekam medis |

> **Catatan:** Pastikan server backend sudah berjalan di `http://localhost:3000` sebelum membuka frontend.
