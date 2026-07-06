# Cara Publish ke GitHub Pages (Versi Ini Dijamin Bisa)

Folder ini sekarang **cuma berisi file rata, tanpa folder sama sekali** (CSS dan JS
sudah digabung langsung ke dalam tiap file HTML). Jadi tidak ada lagi risiko
folder `css/` atau `js/` gagal ter-upload saat drag & drop ke GitHub.

Isi paket ini:
- `index.html`
- `dashboard.html`
- `about.html`
- `foto-saya.jpg`
- `.nojekyll`

## Langkah Publish

### Jika membuat REPO BARU (disarankan)
1. Buka https://github.com/new → beri nama repo → Create repository
2. Di halaman repo kosong, klik **"uploading an existing file"**
3. Drag & drop **kelima file di atas sekaligus** (pastikan `.nojekyll` ikut — kalau tidak kelihatan di file explorer, aktifkan dulu "Show hidden files")
4. Commit changes
5. Masuk ke **Settings → Pages**
6. Source: **Deploy from a branch**
7. Branch: **main**, Folder: **/ (root)**
8. Save, tunggu 1-2 menit
9. Buka link yang muncul: `https://<username>.github.io/<nama-repo>/`

### Jika pakai repo yang sudah ada (`web-adc-ezzi`)
1. Hapus dulu file/folder lama di repo itu (termasuk folder `css/` dan `js/` yang lama) supaya tidak bentrok
2. Upload 5 file di atas ke root repo
3. Settings → Pages → pastikan Source tetap Branch **main**, Folder **/ (root)**

## Kalau masih ada yang aneh
Karena sekarang tidak ada folder sama sekali, kemungkinan gagal upload sudah
sangat kecil. Kalau tetap ada masalah, screenshot halaman repo (daftar file)
dan halaman Settings → Pages, kirim ke saya.
