---
date: 2026-12-29T09:11:08+07:00
title: "debug mode "
group: "Phython"
sorts: 2
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan mode debug yang ada flask"
---

## General
Mode Debug pada Flask digunakan untuk membantu pengembang dalam menemukan kesalahan pada aplikasi. Ketika mode ini diaktifkan,
server akan otomatis memuat ulang ketika terjadi perubahan kode dan menampilkan informasi kesalahan melalui debugger interaktif di browser.

## Attribute
Opsi: --debug
Alamat server pada contoh: http://127.0.0.1:5000
Perlindungan debugger: PIN

## Example
```
flask --app hello run --debug
```
kode ini Untuk menjalankan aplikasi hello dengan mode debug aktif.

```
return 'Hello ' + name
```
Untuk menampilkan teks "Hello" diikuti nama. Kode ini error karena name kosong (None).

```
<type 'NoneType'>
```
Untuk mengecek tipe data name di konsol debugger. Hasilnya NoneType, artinya name tidak berisi nilai.

## Security and Privacy
Mode debug memiliki risiko keamanan karena debugger memungkinkan eksekusi kode Python melalui browser.
Meskipun dilindungi dengan PIN, mode debug tidak disarankan untuk digunakan pada lingkungan produksi karena dapat membahayakan keamanan aplikasi.

## Technical Summary
- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: Debug Mode.
- Perintah: flask --app hello run --debug.
- Fungsi: Membantu mendeteksi kesalahan aplikasi.
- Fitur tambahan: Auto reload dan debugger interaktif.


## Compability
Mode debug dapat digunakan pada aplikasi Flask yang dijalankan melalui terminal dan menampilkan informasi kesalahan melalui browser.

## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
