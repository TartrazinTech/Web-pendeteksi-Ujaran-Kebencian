# Web Pendeteksi Ujaran Kebencian (Netlify)

Struktur:
- public/index.html : halaman web
- netlify/functions/analyze.js : fungsi server yang memanggil API Anthropic
- netlify.toml : konfigurasi Netlify

## Langkah deploy
1. Buat akun di https://app.netlify.com dan akun API di https://console.anthropic.com (buat API key).
2. Unggah folder ini ke GitHub, lalu di Netlify pilih "Add new site" > "Import an existing project" dan pilih repositori itu.
   (Alternatif: install Netlify CLI, jalankan `netlify deploy --prod` dari folder ini.)
   Catatan: drag-and-drop folder di Netlify Drop tidak menjalankan Functions dengan benar; gunakan GitHub atau CLI.
3. Di Netlify: Site configuration > Environment variables, tambahkan:
   - ANTHROPIC_API_KEY = (kunci API Anda)
   - ANTHROPIC_MODEL = (opsional, default claude-sonnet-5-5)
4. Deploy ulang (Deploys > Trigger deploy). Alamat bisa diganti di Domain management, mis. nama-anda.netlify.app.

## Catatan
- Jangan menaruh API key di index.html atau mengunggahnya ke GitHub publik.
- Pemakaian API berbayar per penggunaan. Fungsi ini membatasi 12 permintaan per menit per IP dan teks maksimal 2000 karakter.
