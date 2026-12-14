OPERATOR OBSERVATION HARVESTER — PAKET GITHUB TERHUBUNG GOOGLE SHEETS

PAKET INI SUDAH SIAP DIUPLOAD KE GITHUB
Tidak perlu mengedit index.html atau mengganti URL secara manual di kode.

ISI FOLDER
- index.html: aplikasi PWA, checklist, 3 kolom tombol kompetensi, dashboard, formula, draft, Excel export, antrean offline, dan koneksi Sheets
- manifest.json: konfigurasi instalasi PWA
- service-worker.js: cache/offline
- icon.svg: ikon aplikasi
- Code.gs: backend Google Apps Script untuk menerima data

A. BUAT DATABASE GOOGLE SHEETS
1. Buat Google Spreadsheet baru, misalnya Operator Observation Harvester Database.
2. Di Spreadsheet, klik Extensions > Apps Script.
3. Buka Code.gs dari paket ini, copy semua kode, paste di editor Apps Script.
4. Save project.
5. Klik Deploy > New deployment > pilih Web app.
6. Execute as: Me.
7. Who has access: Anyone jika diizinkan kebijakan organisasi. Untuk data sensitif, gunakan akses organisasi dan kebijakan keamanan yang sesuai.
8. Klik Deploy dan selesaikan otorisasi.
9. Copy URL Web App yang berakhiran /exec.

B. UPLOAD SEKALI KE GITHUB
1. Buat atau buka repository GitHub.
2. Upload seluruh isi folder paket ini ke root repository (index.html, manifest.json, service-worker.js, icon.svg, Code.gs, README_SETUP.txt).
3. Commit changes.
4. Buka Settings > Pages.
5. Pilih deploy from branch, branch main, folder /(root), lalu Save.
6. Buka URL GitHub Pages setelah publish.

C. SET URL GOOGLE SHEETS DARI DALAM APLIKASI (TANPA EDIT HTML)
1. Buka aplikasi GitHub Pages.
2. Di bagian bawah aplikasi, klik tombol ⚙ Konfigurasi Google Sheets.
3. Paste URL Apps Script Web App /exec yang tadi dicopy.
4. URL disimpan di browser/perangkat yang sedang digunakan.
5. Klik Kirim ke Spreadsheet untuk mengirim data observasi.
6. Untuk paket offline yang tertahan, klik Kirim Data Tertunda saat online.

CATATAN
- Konfigurasi URL disimpan di localStorage browser perangkat tersebut. Jika buka aplikasi di HP atau browser lain, masukkan URL sekali lagi di perangkat itu.
- Apps Script akan membuat sheet bernama Operator Observation Data secara otomatis pada submit pertama.
- Data dikirim satu baris per checklist item, beserta metadata, Pass 1–7, COUNT, RESULT, saran improvement, catatan, Submission ID, dan waktu submit.
- Submission ID digunakan untuk menghindari baris duplikat saat paket dikirim ulang.
- Mode fetch no-cors browser tidak dapat membaca balasan server; setelah pengiriman, cek sheet untuk memastikan data benar-benar masuk.
- Data offline dan draft tersimpan pada browser/perangkat tersebut. Jangan hapus data situs sebelum antrean disinkronkan.
- PWA service worker aktif melalui HTTPS/GitHub Pages, bukan saat membuka file HTML lokal.
