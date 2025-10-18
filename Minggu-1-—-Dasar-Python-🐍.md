---

## 🗓️ Minggu 1 — Dasar Python

Selamat datang di minggu pertama pembelajaran Python! 🎉
Di minggu ini, kamu akan belajar **fondasi utama** dari bahasa Python — dasar yang wajib dikuasai sebelum lanjut ke percabangan, perulangan, dan struktur data.

---

### 📘 Materi Minggu Ini

1. Hello World — Program pertama di Python
2. Variabel dan tipe data
3. Operator aritmatika
4. Komentar dan input/output sederhana

---

## 🐍 1. Program Pertama: Hello World

```python
# Ini adalah komentar — tidak akan dijalankan oleh Python

# Program pertama kita
print("Hello, World!")  # Menampilkan teks ke layar
```

💡 **Penjelasan:**

* `print()` digunakan untuk menampilkan teks atau nilai.
* Teks diapit oleh tanda kutip (`"..."` atau `'...'`).
* Baris yang diawali dengan `#` adalah **komentar**, digunakan untuk memberi penjelasan pada kode.

---

## 🧠 2. Variabel dan Tipe Data

```python
# Variabel adalah tempat menyimpan data
nama = "Miyamura"
umur = 21
tinggi = 172.5
is_mahasiswa = True

# Menampilkan nilai variabel
print("Nama:", nama)
print("Umur:", umur)
print("Tinggi:", tinggi, "cm")
print("Mahasiswa:", is_mahasiswa)
```

💬 **Penjelasan:**

* Variabel dibuat dengan format: `nama_variabel = nilai`
* Python otomatis mengenali tipe datanya:

  * `str` → teks (contoh: `"Miyamura"`)
  * `int` → bilangan bulat
  * `float` → bilangan desimal
  * `bool` → nilai logika (`True` atau `False`)

---

## ➕ 3. Operator Aritmatika

```python
a = 10
b = 3

print("Penjumlahan:", a + b)
print("Pengurangan:", a - b)
print("Perkalian:", a * b)
print("Pembagian:", a / b)
print("Pembulatan:", a // b)
print("Sisa bagi:", a % b)
print("Pangkat:", a ** b)
```

🧩 **Operator dasar Python:**

| Operator | Fungsi              | Contoh   | Hasil |
| -------- | ------------------- | -------- | ----- |
| `+`      | Penjumlahan         | `2 + 3`  | `5`   |
| `-`      | Pengurangan         | `5 - 2`  | `3`   |
| `*`      | Perkalian           | `3 * 4`  | `12`  |
| `/`      | Pembagian           | `10 / 2` | `5.0` |
| `//`     | Pembulatan ke bawah | `7 // 2` | `3`   |
| `%`      | Sisa bagi           | `7 % 2`  | `1`   |
| `**`     | Pangkat             | `2 ** 3` | `8`   |

---

## 💬 4. Input dan Output

```python
# Input dari pengguna
nama = input("Masukkan nama kamu: ")
umur = input("Masukkan umur kamu: ")

# Output hasil input
print("Halo,", nama + "!")
print("Kamu berusia", umur, "tahun.")
```

🧩 **Penjelasan:**

* Fungsi `input()` meminta data dari pengguna.
* Data hasil input **selalu berupa string**, jadi jika ingin dipakai dalam perhitungan, ubah dulu ke `int`:

  ```python
  angka = int(input("Masukkan angka: "))
  print("Hasil kuadratnya:", angka ** 2)
  ```

---

## 🧩 Latihan Minggu 1

Coba buat program sederhana berikut:

1. Program menghitung luas persegi panjang.
2. Program menghitung keliling lingkaran (gunakan `π = 3.14`).
3. Program menampilkan biodata diri berdasarkan input pengguna.

> 💪 *Tantangan bonus:* Tambahkan warna ke teks output menggunakan `colorama` (install dengan `pip install colorama`).

---

## 📂 File yang Dipelajari Minggu Ini

| File                      | Deskripsi                                       |
| ------------------------- | ----------------------------------------------- |
| `pelajaran1.py`           | Program dasar (Hello World, variabel, operator) |
| `latihan_input_output.py` | Program latihan input dan output                |

---

## 🎯 Tujuan Pembelajaran

Setelah menyelesaikan minggu ini, kamu akan memahami:

* Cara menulis kode Python pertama
* Apa itu variabel dan tipe data
* Operator dasar dan fungsi `print()`
* Cara berinteraksi dengan pengguna lewat `input()`

---

💡 **Langkah Selanjutnya:**
➡️ Lanjut ke [Minggu 2 — Percabangan dan Perulangan](./Minggu-2)

---
