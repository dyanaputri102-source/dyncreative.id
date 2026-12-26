# DYN Creative

Website katalog layanan DYN Creative, berupa HTML, CSS, dan JavaScript statis.

## Deployment

- Repository: `dyanaputri102-source/dyncreative.id`
- Proyek Vercel: `dyncreative`
- Branch produksi: `main`
- Website: https://dyncreative.vercel.app
- Root repository dan output: `.`
- Tidak memerlukan install dependency atau build command.

Push ke `main` memicu deployment produksi melalui integrasi GitHub Vercel.
Konfigurasi situs statis disimpan di `vercel.json`.

## Mengubah situs

Edit `index.html` untuk konten, tampilan responsif, motion, dan pengaturan video.
Folder `assets/` menyimpan cuplikan video hero dan poster. Video hero juga
tertanam di HTML, jadi perubahan media harus diselaraskan dengan sumber di HTML.

Sebelum push, periksa tiga video hero, harga paket, dedicated talent khusus
Premium, tombol WhatsApp, dan layout pada lebar HP 320–430 px.
