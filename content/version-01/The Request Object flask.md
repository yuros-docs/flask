---
date: 2026-12-29T11:08:00+07:00
title: "The Request Object"
group: "Phython"
sorts: 10
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan The Request Object yang ada flask"
---

## General
Objek ini harus diimpor dari modul flask. Metode request bisa dicek lewat atribut method, data formulir dari request POST atau PUT diambil lewat form, dan parameter di URL diambil lewat args. Kalau key yang dicari tidak ada di form, akan muncul KeyError khusus, dan kalau tidak ditangkap, yang tampil halaman error 400 Bad Request. Untuk unggah berkas, formulir HTML harus pakai enctype="multipart/form-data", kalau tidak, browser tidak akan mengirim berkasnya sama sekali.

## Attribute
- method = metode request saat ini
- form = data formulir dari request POST atau PUT
- args = parameter yang dikirim lewat URL (?key=value)
- 
## Example
```
from flask import request
```
Kode ini mengambil objek request dari modul flask supaya bisa dipakai.

```
@app.route('/login', methods=['POST', 'GET'])
def login():
```
Kode ini membuat alamat /login yang menerima metode POST dan GET. Saat alamat itu diakses, fungsi login() dijalankan.
```
error = None
if request.method == 'POST':
    if valid_login(request.form['username'],
                   request.form['password']):
        return log_the_user_in(request.form['username'])
    else:
        error = 'Invalid username/password'
```
Awalnya error dikosongkan. Kalau metodenya POST, username dan password dari formulir diperiksa. Jika valid, pengguna dimasukkan. Jika tidak, error diisi pesan bahwa username atau password salah.
```
return render_template('login.html', error=error)
```
Kode ini menampilkan login.html beserta pesan error jika ada. Ini dijalankan kalau metodenya GET atau data loginnya tidak valid.

```
searchword = request.args.get('key', '')
```
Kode ini mengambil nilai key dari URL, lalu menyimpannya di searchword. Kalau key tidak ada, nilainya teks kosong.

## Technical Summary
- Topik = Objek request dan unggah berkas
- Cara mengambil parameter URL = get atau menangkap KeyError
- Key tidak ada dan tidak ditangani = error 400 Bad Request
- Syarat unggah berkas = enctype="multipart/form-data"

## Compability
Flask, HTML

## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
