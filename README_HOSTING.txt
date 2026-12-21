PAKET HOSTING MULTI-KLIEN SIMPRIMA (CLOUDFLARE PAGES)
======================================================

Isi paket:
1. index.html   - Wrapper layar penuh + splash loader + routing multi-Puskesmas (PUSKESMAS_ROUTES)
2. _headers     - Header keamanan HTTP, anti-indeks mesin pencari, & izin kamera/QR/geolocation
3. _redirects   - Fallback URL rapi (/login, /absen, /app) tanpa error 404
4. robots.txt   - Memblokir pengindeksan URL aplikasi internal oleh Google Search

Cara unggah ke Cloudflare Pages:
1. Buka index.html dengan Notepad/VS Code.
   - Jika memakai akun Gmail gratis untuk deploy GAS, ubah: var HIDE_GAS_BANNER = true;
   - Pada PUSKESMAS_ROUTES, tambahkan subdomain & URL /exec setiap Puskesmas klien:
     'pkm-harapan.simprima.id': 'https://script.google.com/macros/s/AKfycb.../exec',
2. Login ke Cloudflare Dashboard -> Workers & Pages -> Create -> Pages -> Upload assets.
3. Beri nama project (mis. simprima), lalu unggah seluruh isi folder/ZIP ini.
4. Setelah deploy selesai, catat alamat default (mis. simprima.pages.dev).

Cara menyambungkan domain/subdomain kustom (DNS):
1. Di panel DNS penyedia domain Anda (atau Cloudflare DNS):
   - Type   : CNAME
   - Name   : pkm-harapan   (atau "app" untuk domain utama)
   - Target : simprima.pages.dev
   - Proxy  : Proxied / Auto
2. Di Cloudflare Pages -> buka project -> tab Custom domains -> Set up a custom domain.
3. Masukkan pkm-harapan.simprima.id lalu ikuti konfirmasi DNS. SSL/HTTPS aktif otomatis.
