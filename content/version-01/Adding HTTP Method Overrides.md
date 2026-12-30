---
date: 2026-12-29T09:11:08+07:00
title: "Adding HTTP Method Overrides"
group: "Python"
sorts: 8
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan Adding HTTP Method Overrides yang ada flask"
---

## General
Ada proxy HTTP yang tidak mendukung sembarang metode HTTP atau metode yang lebih baru, contohnya PATCH. Kalau begitu, metodenya bisa "dititipkan" lewat metode HTTP lain, walaupun cara ini sepenuhnya melanggar protokol. Caranya, klien mengirim request POST dan mengatur header X-HTTP-Method-Override, lalu metodenya diganti dengan nilai header itu sebelum diteruskan ke Flask. Ini bisa dilakukan pakai middleware HTTP.

## Attribute
- Header = X-HTTP-Method-Override
- Metode request dari klien = POST
- Metode yang diizinkan = GET, HEAD, POST, DELETE, PUT, PATCH, OPTIONS

## Example
```
def __init__(self, app):
    self.app = app
```
Bagian ini menyimpan aplikasi yang dibungkus, supaya bisa dipanggil lagi nanti.
```
method = environ.get('HTTP_X_HTTP_METHOD_OVERRIDE', '').upper()
if method in self.allowed_methods:
    environ['REQUEST_METHOD'] = method
```
Kode ini membaca nilai header, lalu mengubahnya jadi huruf besar. Kalau nilainya ada di daftar yang diizinkan, metode request diganti dengan nilai itu.
```
from flask import Flask
app = Flask(__name__)
```
Kode ini mengimpor Flask, lalu membuat objek aplikasinya.

```
app.wsgi_app = HTTPMethodOverrideMiddleware(app.wsgi_app)
```
Kode ini membungkus aplikasi dengan middleware, jadi metodenya bisa diganti sebelum request sampai ke Flask.

## Technical Summary
- Topik = Override metode HTTP
- Solusi = Middleware HTTP
- Header yang dipakai = X-HTTP-Method-Override

## Compability
Flask

## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/patterns/methodoverrides/
