---
date: 2026-12-29T09:11:08+07:00
title: "HTML Escaping"
group: "Phython"
sorts: 3
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan HTML Escaping yang ada flask"
---

## General
Saat mengembalikan HTML (jenis respons bawaan di Flask), setiap nilai dari pengguna yang ditampilkan pada output wajib di-escape untuk mencegah serangan injeksi. Template HTML yang dirender dengan Jinja, yang akan diperkenalkan nanti, melakukan hal ini secara otomatis. Fungsi escape() juga dapat digunakan secara manual. Fungsi ini tidak disertakan di sebagian besar contoh agar lebih ringkas, tetapi kita harus selalu memperhatikan cara Anda menggunakan data yang tidak tepercaya.

## Attribute
- Fungsi: escape()
- Route pada contoh: /hello
- Parameter URL: name

## Example
```
from flask import request
```
from markupsafe import escape
Untuk mengambil request dari Flask dan escape dari MarkupSafe.

```
@app.route("/hello")
def hello():
```
Untuk membuat halaman yang bisa diakses lewat alamat /hello.

```
name = request.args.get("name", "Flask")
```

Untuk mengambil nilai name dari URL. Jika tidak ada, nilai yang dipakai adalah Flask.

## Technical Summary
- Jenis respons bawaan Flask =	HTML
- Fungsi pengaman	= escape()
- Escaping otomatis	= Template Jinja
- Tujuan	Mencegah = serangan injeksi

## Compability
- Flask
- MarkupSafe
- Jinja
- HTML
- Browser

## Reference

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
