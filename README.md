# Portofolio Arvyn — Desainer Komunikasi Visual

Web portofolio statis: `index.html` + 3 video di folder `karya/`.

## Isi paket
- `index.html` — halaman utama
- `karya/japota.mp4`, `karya/multi-coffee.mp4`, `karya/pin-peniti.mp4` — video motion graphic
- `firebase.json` — pengaturan Firebase Hosting (opsional)

## Tutorial GitHub Pages dari HP (Android + Chrome)
Aktifkan dulu menu Chrome (titik tiga) -> **Situs desktop**.

1. Ekstrak zip ini dengan Files by Google (tekan zip -> Ekstrak).
2. Di github.com tekan **+** -> **New repository**. Nama `portofolio-arvyn`, pilih **Public**, lalu **Create repository**.
3. Tekan **uploading an existing file**, pilih `index.html` (dan `firebase.json`, `README.md` kalau mau), lalu **Commit changes**.
4. Buat folder video: **Add file -> Create new file**, ketik nama `karya/.gitkeep`, lalu **Commit changes**.
5. Buka folder `karya`, tekan **Add file -> Upload files**, pilih ketiga file `.mp4`, lalu **Commit changes**.
6. Buka **Settings -> Pages**. Source: **Deploy from a branch**. Branch: **main** dan **/ (root)**, lalu **Save**.
7. Tunggu 1-3 menit. Alamat web muncul di bagian atas halaman Pages, bentuknya `https://USERNAME.github.io/portofolio-arvyn/`.
8. Buka alamat itu di tab incognito dan cek video di bagian Motion Graphic.

Nama folder dan file harus persis sama (huruf kecil semua). Untuk memperbarui, unggah ulang file dengan nama yang sama lalu Commit changes.

## Tutorial Firebase Hosting dari HP (Google Cloud Shell)
1. Buat proyek di console.firebase.google.com (**Add project**).
2. Buka shell.cloud.google.com di Chrome (mode Situs desktop), login Google.
3. Menu titik tiga di terminal -> **Upload**, pilih zip ini. Lalu jalankan:
   ```
   mkdir portofolio && cd portofolio
   unzip ../portofolio-arvyn.zip
   firebase login --no-localhost
   firebase init hosting
   firebase deploy --only hosting
   ```
4. Jawaban `firebase init hosting`: pilih proyek yang tadi dibuat; public directory `.` (titik); single-page app **N**; GitHub builds **N**; overwrite index.html **N**.
5. Alamat web muncul di akhir proses: `https://NAMA-PROYEK.web.app`.
