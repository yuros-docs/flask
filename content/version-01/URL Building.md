---
date: 2026-12-29T09:11:08+07:00
title: "URL Building"
group: "Phython"
sorts: 7
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan pembuatan URL yang ada flask"
---

## General
URL Building pada Flask digunakan untuk membuat URL berdasarkan nama fungsi dengan menggunakan url_for(). Dengan fitur ini, kita tidak perlu menuliskan alamat URL secara manual pada setiap bagian program. Jika terjadi perubahan URL, Flask akan menyesuaikan alamat yang dihasilkan. Selain itu, url_for() juga dapat digunakan untuk memasukkan variabel dan parameter ke dalam URL.

## Attribute
- url_for() : Digunakan untuk menghasilkan URL berdasarkan nama fungsi.
- endpoint : Nama fungsi yang digunakan sebagai tujuan pembuatan URL.
- @app.route() : Digunakan untuk menentukan alamat URL pada aplikasi.
- test_request_context() : Digunakan untuk mencoba pembuatan URL tanpa harus menjalankan server.
- **values : Digunakan untuk memasukkan nilai variabel ke dalam URL.
- redirect() : Digunakan untuk mengarahkan pengguna menuju URL lain.

## Example
```
@app.route('/')
def index():
    return 'index'
with app.test_request_context():
    print(url_for('index'))
```
untuk Fungsi index terhubung ke alamat /, jadi url_for('index') menghasilkan /.

```
from flask import url_for
```
Kode ini mengambil url_for dari Flask supaya bisa dipakai.

```
with app.test_request_context():
    print(url_for('login', next='/'))
```
next bukan bagian variabel pada aturan URL login, jadi ditambahkan sebagai parameter kueri. Hasilnya /login?next=/.

## Compability
URL Building dapat digunakan pada aplikasi Flask yang menggunakan sistem routing. Fitur ini juga dapat digunakan bersama template Jinja untuk membuat tautan halaman web secara dinamis.
## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
