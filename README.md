# Landing page Hoomy

Halaman statis: HTML, CSS, JavaScript biasa. Tidak perlu build, Node, PHP, atau database.

## Cara hosting
1. Salin semua berkas di repositori ini ke folder situs di server, dengan `index.html` di akar.
2. Arahkan domain `hoomyrab.id` ke server. DNS domain ini ada di Cloudflare.
3. Aktifkan HTTPS.
4. Atur `404.html` sebagai halaman untuk alamat yang tidak ditemukan.

Contoh nginx:

```nginx
server {
    listen 80;
    server_name hoomyrab.id www.hoomyrab.id;
    root /var/www/hoomy-landing;
    index index.html;
    error_page 404 /404.html;
    location / { try_files $uri $uri/ =404; }
    location ~ /\.git { deny all; }
}
```

## Berkas
| Berkas | Isi |
|---|---|
| `index.html` | Landing page |
| `syarat.html` | Syarat dan privasi |
| `404.html` | Halaman tidak ditemukan |
| `konstruksi.jpg`, `layar-*.jpg`, `ikon.png` | Gambar |
| `lib/` | Huruf Figtree dan lisensinya |

## Belum final
- Aplikasi dan halaman pembeli dikirim terpisah, dan harus terpasang sebelum halaman ini dipromosikan.
- Halaman masih memakai `noindex`, jadi belum muncul di mesin pencari. Dihapus saat penjualan dibuka.
