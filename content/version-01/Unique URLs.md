---
date: 2026-12-29T11:08:00+07:00
title: "Unique URLs/Rediraction Behavior"
group: "Phython"
sorts: 6
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan Unique URLs/Rediraction Behavior yang ada flask"
---

## General
Dua aturan pada contoh berbeda dalam penggunaan garis miring di akhir (trailing slash). URL kanonis untuk endpoint projects pakai garis miring di akhir, mirip folder dalam sistem berkas. Sementara itu, URL kanonis untuk endpoint about tidak pakai garis miring di akhir, mirip nama jalur (pathname) sebuah berkas. Ini membantu menjaga URL tetap unik untuk sumber daya tersebut, jadi mesin pencari tidak mengindeks halaman yang sama dua kali.

## Attribute
- Endpoint = projects dan about
- URL dengan garis miring di akhir = /projects/
- URL tanpa garis miring di akhir = /about
  
## Example
```
@app.route('/projects/')
def projects():
    return 'The project page'
```
Kode ini membuat halaman dengan alamat /projects/. Saat alamat itu dibuka, fungsi projects() dijalankan dan menampilkan teks The project page. Kalau kamu mengetik /projects tanpa garis miring, Flask otomatis mengalihkanmu ke /projects/.
```
@app.route('/about')
def about():
    return 'The about page'
```
Kode ini membuat halaman dengan alamat /about. Saat alamat itu dibuka, fungsi about() dijalankan dan menampilkan teks The about page. Kalau kamu mengetik /about/ pakai garis miring, yang muncul error 404 "Not Found".

```
/projects
```
Ini alamat projects yang diketik tanpa garis miring di akhir. Halamannya tetap bisa dibuka karena Flask mengalihkannya ke /projects/.

```
/projects/
```
Ini alamat resmi (kanonis) untuk halaman projects. Bentuknya mirip folder, jadi ada garis miring di akhir.

```
/about/
```
Ini alamat yang tidak cocok dengan route /about. Bentuk resminya mirip nama berkas, jadi tidak pakai garis miring di akhir.

## Security and Privacy
Pengaturan URL yang sesuai dapat membantu menjaga konsistensi alamat halaman pada aplikasi Flask. Namun, pengaturan garis miring pada URL tidak secara langsung memberikan perlindungan terhadap data pengguna. Oleh karena itu, halaman yang berisi informasi pribadi tetap memerlukan pembatasan akses

## Technical Summary
- Topik = URL unik dan perilaku pengalihan
- /projects = dialihkan ke /projects/
- /about/ = error 404 "Not Found"

## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
