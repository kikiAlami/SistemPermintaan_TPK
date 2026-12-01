# Sistem Permintaan TPK PT SSI (Dashboard + Form dalam Satu Halaman)

Satu halaman web berisi **Dashboard** dan **Form Permintaan TPK**. Saat dibuka, pengguna langsung masuk ke dashboard. Menu navigasi di bagian atas membawa pengguna ke form.

| File | Fungsi |
|---|---|
| `index.html` | Halaman tunggal: dashboard (halaman awal) dan form permintaan TPK |
| `Code.gs` | Backend Google Apps Script: baca data master, simpan permintaan, simpan file ke Drive, cek duplikat |

Alamat halaman (satu domain, dua tampilan):

- `https://domain-anda/` atau `https://domain-anda/#dashboard`: Dashboard
- `https://domain-anda/#form`: Form Permintaan TPK

```
index.html ──POST──▶ Apps Script ──▶ sheet "Output" + folder Drive "TPK Upload"
   │  (form)               │
   │  ◀── GET master ──────┘  (sheet "Master")
   └─ (dashboard) GET tiap 10 detik ──▶ Apps Script ──▶ sheet "Output"
```

## Fitur

- Dashboard: ringkasan angka (total, belum diproses, belum dikirim, sudah dikirim), pencarian, filter Region/Pusat, Status Proses, Status Kirim, diperbarui otomatis tiap 10 detik.
- NPP Peminta dipilih dari data master (hanya NPP berupa angka, tidak termasuk NPP berawalan J), dan Nama Peminta/Pimpinan terisi otomatis dari data master. Server memeriksa ulang NPP peminta saat pengiriman.
- Form 3 langkah dengan ID card yang terisi langsung dan Kode TPK otomatis (contoh `TPK-261130-K7M2`).
- Kode TPK yang sama tampil di ID card, layar sukses, sheet `Output`, dan dashboard.
- Pencegahan permintaan ganda: NPP pegawai yang sudah pernah diajukan ditolak.
- Daftar NPP, nama, dan lokasi pegawai di sheet `Output` tampil ke bawah (satu pegawai per baris di dalam sel).
- Tampilan responsif untuk HP, tablet, laptop, dan PC.

## Yang dibutuhkan

- Akun Google (pemilik spreadsheet dan folder upload)
- File `Data_Pegawai.xlsx` (kolom: Nama, NPP, Departemen, Unit, Lokasi)
- Hosting untuk satu file HTML (Vercel, Netlify, GitHub Pages, atau server perusahaan)

---

## Langkah 1. Siapkan Spreadsheet dan sheet Master

1. Buat **Google Spreadsheet baru** (atau pakai yang sudah ada).
2. Ganti nama sheet pertama menjadi **`Master`**.
3. Tempel isi `Data_Pegawai.xlsx` (termasuk baris judul) mulai dari sel **A1**. Urutan kolom harus: `Nama | NPP | Departemen | Unit | Lokasi`.

## Langkah 2. Pasang backend (Apps Script)

1. Di spreadsheet, klik **Extensions > Apps Script**.
2. Hapus kode bawaan, tempel seluruh isi `Code.gs`, lalu simpan.

## Langkah 3. Jalankan setup

1. Pilih fungsi **`setup`** di dropdown atas editor, klik **Run**.
2. Saat muncul **Authorization required**, klik **Review permissions**, pilih akun Anda, lalu **Advanced > Go to ... (unsafe) > Allow**. Peringatan ini normal untuk script buatan sendiri.
3. Sheet **`Output`** terbentuk dengan kolom:

| Kolom | Isi |
|---|---|
| Timestamp, Kode TPK | Waktu kirim dan kode permintaan |
| NPP Peminta, Nama Peminta/Pimpinan | Dari langkah 1 form |
| Departemen, Region, Unit | Dari langkah 1 dan 2 (Region berisi `-` jika Pusat) |
| Jumlah, NPP Pegawai, Nama Pegawai, Lokasi | Dari langkah 2. Pegawai tampil ke bawah, urutannya sama di ketiga kolom |
| File Nitro, File Foto (RAR/ZIP) | Link file di Google Drive |
| **Proses** | Dropdown: Belum, Diproses, Selesai |
| **Kirim** | Dropdown: Belum, Dikirim, Diterima |

> Jika sheet `Output` sudah berisi data lama (NPP dan nama pegawai masih dipisah koma), jalankan juga fungsi **`rapikanOutput`** sekali.

> Fungsi `sudahAda`, `doGet`, dan `doPost` dipanggil otomatis oleh sistem. Jangan dijalankan lewat tombol Run.

## Langkah 4. Deploy sebagai Web App

1. Klik **Deploy > New deployment**.
2. Klik ikon roda gigi di samping "Select type", pilih **Web app**.
3. Isi: Execute as **Me**, Who has access **Anyone**.
4. Klik **Deploy**, lalu **salin Web app URL** (berakhiran `/exec`).

## Langkah 5. Masukkan URL ke index.html

Buka `index.html` dengan editor teks, cari baris ini di bagian `<script>`:

```js
const API="GANTI_DENGAN_URL_WEB_APP";
```

Ganti dengan URL dari Langkah 4, misalnya:

```js
const API="https://script.google.com/macros/s/AKfycb.../exec";
```

Hanya **satu** URL yang perlu diisi, karena dashboard dan form memakai URL yang sama.

## Langkah 6. Hosting

Unggah `index.html` langsung di root proyek (bukan di dalam folder).

- **Vercel:** buat proyek baru, unggah `index.html`, lalu deploy.
- **Netlify:** buka https://app.netlify.com/drop dan seret filenya.
- **GitHub Pages:** unggah ke repository, aktifkan Pages.
- **Server perusahaan:** salin ke folder web.

Navigasi memakai tanda `#`, jadi tidak perlu pengaturan khusus di server.

## Langkah 7. Uji coba

1. Buka alamat situs. Dashboard tampil lebih dulu.
2. Klik **Form Permintaan TPK** di menu atas.
3. Isi langkah 1: pilih **NPP Peminta** dari daftar (nama peminta terisi otomatis), unggah file Nitro, pilih Pusat atau Region, lalu **Lanjut**.
4. Di langkah 2 pilih Region (jika ada), Unit, dan NPP pegawai. Coba tombol **+ Tambah NPP Pegawai**.
5. Di langkah 3 unggah `.zip` atau `.rar`, lalu **Selesai**.
6. Muncul Kode TPK yang sama dengan di ID card. Cek sheet `Output` (ada baris baru) dan folder Drive **TPK Upload** (ada 2 file).
7. Klik **Lihat di dashboard**. Permintaan tadi harus tampil.

## Penggunaan harian (admin)

1. Pantau permintaan masuk di dashboard atau sheet `Output`.
2. Ubah kolom **Proses** menjadi `Diproses`, lalu `Selesai` saat TPK sudah jadi.
3. Ubah kolom **Kirim** menjadi `Dikirim`, lalu `Diterima`.
4. Dashboard ikut berubah dalam maksimal 10 detik.

## NPP Peminta

- Daftar NPP Peminta diambil dari sheet `Master`, hanya NPP yang seluruhnya angka (misalnya `26`, `40`). NPP berawalan huruf, seperti `J95673`, tidak muncul dan tidak diterima.
- Nama Peminta / Nama Pimpinan tidak diketik, tetapi terisi otomatis sesuai NPP yang dipilih.
- Saat **Selesai**, server memeriksa ulang NPP peminta ke sheet `Master` dan memakai nama dari data master. Jika tidak valid, pengiriman ditolak.
- Jika aturan berubah (misalnya NPP berawalan huruf tertentu juga boleh), ubah pengecekan `/^\d+$/` di `index.html` dan di fungsi `cekPeminta` pada `Code.gs`.

## Pencegahan permintaan ganda

Satu pegawai hanya boleh diajukan satu kali. Server mencocokkan **NPP Pegawai** dengan seluruh isi sheet `Output`.

- Di langkah 2, form langsung memberi tahu jika ada NPP yang sudah pernah diajukan (lengkap dengan waktu dan Kode TPK sebelumnya) dan memberi garis merah pada baris tersebut.
- Saat **Selesai**, server memeriksa lagi dan menolak seluruh permintaan jika masih ada NPP yang sama. Tidak ada baris baru dan tidak ada file yang tersimpan.
- Jika pengajuan sebelumnya memang salah dan perlu diulang, hapus NPP pegawai itu dari baris lama di sheet `Output` (atau hapus barisnya).

## Pindah dari tiga file lama (form, dashboard, landing page)

- `Code.gs` versi ini menambah pengecekan NPP Peminta. Tempel isi terbarunya ke Apps Script, lalu **Deploy > Manage deployments > pensil > New version**. URL Web App tidak berubah.
- Cukup isi URL di `index.html` baru, lalu unggah sebagai pengganti. Proyek Vercel form, dashboard, dan landing page yang lama tidak diperlukan lagi.

## Mengubah kode backend

Setelah mengedit `Code.gs`, perubahan tidak otomatis aktif:

1. **Deploy > Manage deployments**
2. Klik ikon pensil pada deployment yang ada
3. Pada Version pilih **New version**, lalu **Deploy**

URL tidak berubah. Jangan memakai "New deployment" karena akan menghasilkan URL baru.

## Pemecahan masalah

| Gejala | Penyebab dan solusi |
|---|---|
| Dashboard "Gagal memuat data" | URL salah, deployment belum "Anyone", atau sheet `Output` belum dibuat (jalankan `setup`) |
| "Data master belum termuat" di form | URL salah atau sheet `Master` belum ada |
| Pilihan Region atau Unit kosong | Isi sheet `Master` tidak sesuai urutan kolom atau tidak ada baris judul |
| "Gagal mengirim" | Cek izin (Langkah 3), file lebih dari 15 MB, atau deployment belum diperbarui |
| Halaman 404 di Vercel | File harus bernama `index.html` dan berada di root proyek |
| Dropdown Proses atau Kirim tidak ada | Jalankan ulang fungsi `setup` |
| Link file di sheet tidak bisa dibuka orang lain | File ada di Drive pemilik. Bagikan folder **TPK Upload** ke admin |
| Error `TypeError ... forEach` di editor | Anda menjalankan `sudahAda` manual. Fungsi itu hanya dipanggil otomatis |

## Catatan keamanan dan batasan

- Halaman tidak memakai login. Siapa pun yang tahu alamatnya bisa membuka dashboard dan form. Jika perlu, taruh di jaringan internal atau di belakang login perusahaan.
- Dashboard hanya menampilkan data ringkas (tanpa link file dan tanpa daftar NPP pegawai).
- Ukuran tiap file upload dibatasi 15 MB (ubah angka `15e6` di `index.html` bila perlu; batas Apps Script sekitar 50 MB).
- Departemen "Cash Management Operation Control Department" diperlakukan sebagai **Pusat**.
- "Realtime" berarti pembaruan otomatis tiap 10 detik (ubah angka `10000` di bagian akhir `index.html`).
- Huruf Sora dan Plus Jakarta Sans dimuat dari Google Fonts. Tanpa internet, tampilan memakai huruf bawaan sistem.
