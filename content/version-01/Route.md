---
date: 2026-12-29T11:08:00+07:00
title: "Variabel rules"
group: "Phython"
sorts: 5
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan Variabel rules yang ada flask"
---

## General
Di URL, kita bisa bikin bagian yang isinya berubah-ubah. Caranya tinggal tandai bagian itu pakai `<variable_name>`, nanti nilainya diterima sama fungsi sebagai argumen kata kunci (*keyword argument*). Kalau mau tipe datanya ditentukan, bisa juga ditambah *converter*, jadi penulisannya `<converter:variable_name>`.

## Attribute
- string = (bawaan) menerima teks apa pun tanpa garis miring
- int = menerima bilangan bulat positif
- float = menerima nilai pecahan (floating point) positif
- path = seperti string, tetapi juga menerima garis miring
- uuid = menerima string UUID

## Example
```
@app.route('/user/<username>')
def show_user_profile(username):
    return f'User {escape(username)}'
 ```   
kode ini untuk menampilkan nama pengguna dari URL.
app = Flask(__name__)

```
@app.route('/post/<int:post_id>')
def show_post(post_id):
    return f'Post {post_id}'
```
kode ini Untuk menampilkan postingan berdasarkan ID berupa bilangan bulat.
```
@app.route('/path/<path:subpath>')
def show_subpath(subpath):
    return f'Subpath {escape(subpath)}'
```
kode ini Untuk menampilkan bagian URL setelah /path/.

```
<variable_name>
<converter:variable_name>
```
Untuk membuat bagian URL menjadi variabel, dengan atau tanpa converter.

## Technical Summary
- Topik = Aturan variabel pada URL
- Penanda variabel = <variable_name>
- Penentu tipe = <converter:variable_name>
- Tipe bawaan = string
## Reference
Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
