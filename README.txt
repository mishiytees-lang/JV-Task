# JV Task

Aplikasi PWA ringkas untuk merekod bayaran diterima (Income) dan bayaran dibuat (Expenses).

## Fail
- `index.html` — aplikasi
- `manifest.webmanifest` — tetapan pemasangan PWA
- `sw.js` — sokongan cache/offline

## Ciri
- Dashboard Income, Expenses dan Baki Bersih (Income - Expenses)
- Ringkasan bulanan, tahunan atau keseluruhan
- Rekod transaksi: tarikh, keterangan, jumlah, kategori, pihak terlibat dan nota
- Edit, padam, carian dan tapisan
- Backup/restore JSON dan eksport CSV
- Simpanan setempat dalam browser; tiada akaun atau cloud sync

## Penting
Data berada pada browser/peranti ini sahaja. Backup secara berkala. Baki bersih ialah perbezaan transaksi yang direkod, bukan semestinya untung/rugi perakaunan. Rekodkan bayaran yang telah dibuat atau diterima sahaja.

## Terbitkan melalui GitHub Pages
Muat naik ketiga-tiga fail ke root repository baharu, kemudian aktifkan Settings > Pages > Deploy from a branch > `main` > `/ (root)`. Buka URL Pages melalui Safari iPhone dan pilih Share > Add to Home Screen.
