---
date: 2026-12-29T11:08:00+07:00
title: "A minimal Application"
group: "Phyton"
sorts: 1
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan A minimal Application dari flask"
---

## General
Flask merupakan framework Python yang dapat digunakan untuk membuat aplikasi web. Untuk membuat aplikasi Flask yang paling sederhana, kita perlu mengimpor kelas Flask, membuat instance aplikasi, dan menentukan URL menggunakan route().Aplikasi ini akan menampilkan pesan “Hello, World!” pada browser ketika dijalankan.

## Attribute
- Flask : Kelas yang digunakan untuk membuat aplikasi Flask.
- app : Variabel yang menyimpan instance aplikasi Flask.
- __name__ : Digunakan untuk mengetahui lokasi modul atau paket aplikasi.
- route() : Digunakan untuk menentukan URL yang akan memanggil fungsi.
- hello_world() : Fungsi yang menampilkan pesan pada browser.
- --app : Digunakan untuk menentukan nama aplikasi yang akan dijalankan.
- --host : Digunakan untuk menentukan alamat jaringan server.

## Example

```
from flask import Flask 
```
Kode ini digunakan untuk mengimpor kelas Flask agar dapat digunakan dalam pembuatan aplikasi web.

```
app = Flask(__name__)
```
Kode ini digunakan untuk membuat aplikasi Flask. Variabel __name__ membantu Flask menentukan lokasi modul aplikasi.

```
@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```
Kode ini digunakan untuk menentukan halaman utama dan menampilkan pesan Hello, World! pada browser.
```
flask --app hello run
```
Perintah ini dijalankan melalui terminal untuk membuka aplikasi hello.py di alamat http://127.0.0.1:5000.


```
flask run --host=0.0.0.0
```
Perintah ini digunakan agar server pengembangan dapat menerima koneksi dari perangkat lain dalam jaringan.

## Security and Privacy
Pada pengaturan awal, server Flask hanya dapat diakses melalui komputer sendiri. Hal ini bertujuan untuk menjaga keamanan aplikasi, terutama ketika mode debugging digunakan. 
Penggunaan server secara eksternal perlu memperhatikan keamanan dan privasi karena aplikasi dapat diakses oleh perangkat lain dalam jaringan.

## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
