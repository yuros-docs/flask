---
date: 2026-12-29T11:08:00+07:00
title: "Routing"
group: "Phyton"
sorts: 4
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan Perutean (Routing) yang ada flask"
---

## General
Aplikasi web modern menggunakan URL yang bermakna untuk membantu pengguna. Pengguna cenderung lebih menyukai sebuah halaman dan kembali lagi jika halaman tersebut menggunakan URL bermakna yang bisa mereka ingat dan gunakan untuk mengunjungi halaman itu secara langsung. Gunakan decorator route() untuk mengikat sebuah fungsi ke sebuah URL. Anda bisa melakukan lebih banyak lagi! Anda bisa membuat bagian dari URL menjadi dinamis dan memasang beberapa aturan pada satu fungsi.

## Attribute
- Decorator: route()
- URL pada contoh: / dan /hello
- Fungsi pada contoh: index() dan hello()

## Example
```
@app.route('/hello')
def hello():
    return 'Hello, World'
```
Untuk menghubungkan URL /hello dengan fungsi hello.    
   
## Security and Privacy
Routing perlu diperhatikan dari sisi keamanan karena setiap URL dapat memberikan akses ke fungsi tertentu dalam aplikasi. Oleh karena itu, halaman yang berisi informasi pribadi atau fitur khusus perlu diberikan pembatasan akses agar tidak dapat dibuka oleh pengguna yang tidak berwenang.

## Technical Summary
- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: URL Routing.
- Decorator: @app.route().
- Fungsi: Menghubungkan URL dengan fungsi aplikasi.
- Output: Halaman web berdasarkan URL.

## Compability
Routing Flask dapat digunakan bersama HTML, CSS, JavaScript, dan template Jinja untuk membangun halaman web yang lebih interaktif.

## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
