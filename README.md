# ADIDOS — Vercel + GitHub

Project website statis HTML/CSS dengan backend login menggunakan Vercel Node.js Functions. Tidak menggunakan PHP atau MySQL.

## Deploy
1. Upload semua isi folder `adidos` ke repository GitHub.
2. Import repository itu di Vercel: Add New → Project.
3. Framework Preset pilih **Other**. Build Command dan Output Directory dikosongkan.
4. Di Project Settings → Environment Variables tambahkan:
   - `ADMIN_USERNAME` = username admin pilihanmu
   - `ADMIN_PASSWORD` = password admin pilihanmu
   - `SESSION_SECRET` = string acak panjang minimal 32 karakter
5. Deploy. Jika environment variables ditambahkan setelah deploy, lakukan redeploy.

## URL
- Website: `https://nama-project.vercel.app/`
- Login: `https://nama-project.vercel.app/admin/login.html`

## Catatan
Jangan memasukkan password atau SESSION_SECRET ke GitHub. Ubah nomor WhatsApp contoh `6281234567890` di `index.html`. Nama, foto, dan harga produk masih contoh dan dapat diedit di `index.html`. Login admin hanya untuk autentikasi dan halaman sambutan; tidak ada CRUD. Brand ADIDOS adalah nama fiktif untuk proyek contoh, bukan situs resmi adidas.
