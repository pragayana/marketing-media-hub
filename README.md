# Marketing Media Hub — GitHub Pages

## Backend (Google Apps Script existing)
1. Cadangkan Code.gs lama. Buka project yang sudah berhasil tayang.
2. Ganti HANYA fungsi doGet lama dengan isi apps-script-patch.gs.txt. Jangan menghapus getMedia, trigger, atau konfigurasi database. API ini read-only dan mempublikasikan indeks materi yang sudah disetujui untuk publik. Jangan gunakan untuk data privat.
3. Simpan. Deploy > Manage deployments > Edit > New version > Deploy. Execute as Me; akses Anyone. Gunakan URL /exec yang berhasil tayang, tanpa /u/1/.
4. Buka URL tersebut dengan tambahan ?api=media di incognito. Respons seharusnya berisi mediaHubReceive({...}); dengan success:true dan items. Jangan lanjut jika berisi halaman error.
5. Isi URL /exec tersebut di config.js (tanpa query string). URL terbaru belum diberikan, sehingga config sengaja kosong.

## GitHub Pages
1. Buat repository publik marketing-media-hub di GitHub.
2. Upload index.html, config.js, .nojekyll ke root repository (bukan ZIP). Commit.
3. Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save.
4. Buka URL Pages yang ditampilkan GitHub. Uji incognito, filter, preview, download dan WhatsApp.

Tautan 18 sumber Drive tersedia walaupun API belum diatur. Tidak ada database baru, tidak ada file Drive yang dipindah. Galeri menggunakan indeks existing; pembaruan mengikuti trigger Apps Script yang sudah ada. Refresh hanya mengambil indeks terbaru. Jangan upload database, kredensial, atau Code.gs lengkap ke repo publik. Thumbnail/preview/download bergantung pada izin dan dukungan Google Drive. Sintaks diperiksa lokal; deployment dan koneksi API live belum diuji.
