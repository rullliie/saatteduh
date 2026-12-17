# Jurnal Saat Teduh

Satu file `index.html`, tanpa server. Data tersimpan di browser, dan bisa disinkron ke repo GitHub.

## Pasang
1. Buat repo **publik** (mis. `saat-teduh`), upload `index.html` dan `README.md`, lalu aktifkan Settings > Pages > `main` / root. File ini tidak berisi data pribadi.
2. Buat repo **privat** terpisah (mis. `saat-teduh-data`) untuk menyimpan catatan. Isi awalnya boleh kosong.
3. Buat token fine-grained: hanya repo `saat-teduh-data`, izin Contents: Read and write.
4. (Untuk tombol ✨) Buat API key di console.anthropic.com, sebaiknya khusus dengan batas pengeluaran.
5. Buka halaman Pages, isi API key, repo data, dan token di bagian Pengaturan.

## Catatan
- Tombol Simpan ke GitHub menulis `saat-teduh.json` di repo data. Foto tidak ikut disimpan di sana.
- Key dan token hanya disimpan di browser perangkat itu. Isi ulang di tiap perangkat.
- Jangan taruh data di repo publik: catatan doa dan renungan akan terbaca siapa saja.
