---
date: 2026-12-29T11:08:00+07:00
title: "Static files"
group: "Phython"
sorts: 9
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan file statis yang ada flask"
---

## General
Aplikasi web dinamis juga butuh berkas statis, dan biasanya dari situlah berkas CSS dan JavaScript berasal. Idealnya server web diatur untuk menyajikan berkas itu, tapi selama pengembangan, Flask juga bisa melakukannya. Tinggal buat folder bernama static di dalam package atau di sebelah modul, nanti folder itu tersedia di /static pada aplikasi.

## Attribute
- Nama folder = static
- Alamat pada aplikasi = /static
- Nama endpoint = 'static'
- Nama berkas pada contoh = style.css

## Example
```
url_for('static', filename='style.css')
```
Kode ini dipakai untuk membuat URL berkas style.css.
```
'static'
```
Ini nama endpoint khusus untuk membuat URL berkas statis.

```
static/style.css
```
Di sinilah berkas style.css harus disimpan dalam sistem berkas.

## Technical Summary
- Topik = Berkas statis
- Membuat URL = url_for() dengan endpoint 'static'
- Saat pengembangan = Flask bisa menyajikan berkas statis

## Spesifications
- Directory = static
- Endpoint = static
- Function = url_for()
- Parameter = filename
- Example File = style.css
- File Path = static/style.css

## Compability
- Flask
- CSS
- JavaScript

## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
