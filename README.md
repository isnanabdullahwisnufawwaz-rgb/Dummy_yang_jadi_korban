# Yang Jadi Korban — Sistem Pemesanan Tiket

Website pemesanan tiket online untuk pagelaran teater **Yang Jadi Korban** (*Kharismancir · Produksi ke-81 — Teater Lamac SMAN 1 Ciruas*).  
Dibuat dalam satu file statis (`index.html`) dengan integrasi backend **Google Sheets (Google Apps Script)** dan pembuatan **QRIS Dinamis**.

## Fitur Utama

- Pemesanan tiket berdasarkan 3 tanggal acara & 2 sesi jam dengan monitoring kuota otomatis.
- Pembuatan kode pesanan unik (`YJK-XXXXXX`) dan kode **QRIS Dinamis** (EMVCo + CRC16).
- Banner **Pesanan Terakhir** & **Riwayat Pesanan di Perangkat Ini** agar pembeli tidak bingung jika popup QRIS tertutup.
- Halaman **Cek Tiket** (cari dengan kode pesanan atau No. WA/Email) + tombol **Refresh Status**.
- Tombol **Contact Person WhatsApp** langsung di header & footer.
- **Portal Admin** (`#admin`) dengan kunci password, statistik penjualan, verifikasi check-in, export CSV, dan pengaturan aplikasi.
- Mode **Terang / Gelap** dan tampilan responsif untuk HP maupun desktop.

## Struktur File untuk Repository

- `index.html` — Aplikasi utama website tiket (wajib berada di root folder agar otomatis jadi halaman utama).
- `README.md` — Dokumentasi dan panduan deployment ini.
- `google_apps_script.js` — Opsional, arsip kode backend Google Apps Script (kode aktifnya sudah berjalan di Google Sheets).

---

## Checklist Wajib Sebelum Upload ke Repo Public

Sesuai pengingat sebelum rilis, periksa 5 hal ini terlebih dahulu di dalam `index.html`:

1. **QRIS Statis Resmi (`DEFAULT_QRIS_STATIC`):** Saat ini masih memakai string contoh/dummy. Ganti dengan hasil decode QRIS resmi panitia agar pembayaran masuk ke rekening yang benar.
2. **Nomor WhatsApp Panitia (`DEFAULT_CP_PHONE`):** Saat ini masih default `081234567890`.
3. **Password Admin (`DEFAULT_ADMIN_PASSWORD`):** Saat ini masih `lamac81`. Jika repository diset **Public**, siapa pun bisa membaca password tersebut langsung dari kode `index.html`.
4. **URL Google Apps Script (`DEFAULT_SHEET_URL`):** Karena URL backend berada di frontend, siapa pun yang melihat kode repo publik bisa menemukannya. Saat ini endpoint Apps Script belum memakai autentikasi token/server-side password.
5. **Tailwind Play CDN:** Pesan `cdn.tailwindcss.com should not be used in production` hanya peringatan (*warning*) di Console dan tidak mengganggu fungsi website. Jika ingin warning hilang sebelum rilis, ubah styling ke CSS statis atau Tailwind CLI.

---

## Cara Upload ke GitHub (Pilih Salah Satu)

### Opsi A — Paling Mudah (Tanpa Install Git / Lewat Browser)

1. Login ke [github.com](https://github.com) lalu buat repository baru (klik **+** → **New repository**).
2. Isi nama repository (contoh: `tiket-yang-jadi-korban`).
3. Pilih **Public** jika ingin langsung online gratis lewat GitHub Pages (atau **Private** jika hanya untuk arsip).
4. Klik **Create repository**.
5. Di halaman repo baru, klik **uploading an existing file**.
6. Tarik file `index.html` dan `README.md` dari komputer kamu ke halaman tersebut.
7. Klik **Commit changes**.

### Opsi B — Lewat Terminal (Git CLI)

Pastikan file `index.html` dan `README.md` berada di satu folder yang sama, lalu buka Terminal / Command Prompt / Git Bash di folder tersebut dan jalankan perintah ini satu per satu:

    git init
    git add index.html README.md
    git commit -m "Upload awal website tiket Yang Jadi Korban"
    git branch -M main
    git remote add origin https://github.com/USERNAME/NAMA-REPO.git
    git push -u origin main

Ganti `USERNAME` dengan username GitHub kamu dan `NAMA-REPO` dengan nama repository yang sudah dibuat.  
*Catatan:* Jika diminta login di terminal menggunakan HTTPS, password yang dimasukkan adalah **Personal Access Token (PAT)** GitHub—atau gunakan aplikasi **GitHub Desktop** agar lebih praktis.

### Update File di Kemudian Hari

Jika ada perubahan di `index.html` setelah repo sudah tersambung:

    git add index.html
    git commit -m "Update tampilan dan fitur"
    git push

---

## Cara Online-kan Website (GitHub Pages)

Setelah file berhasil di-upload ke repository **Public**:

1. Buka repository di GitHub → masuk ke tab **Settings**.
2. Di menu kiri, pilih **Pages**.
3. Pada bagian **Build and deployment → Source**, pilih **Deploy from a branch**.
4. Pada **Branch**, pilih **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
5. Tunggu 1–2 menit lalu refresh halaman tersebut. Website akan aktif di:

    https://USERNAME.github.io/NAMA-REPO/

Untuk membuka Portal Admin:

    https://USERNAME.github.io/NAMA-REPO/#admin