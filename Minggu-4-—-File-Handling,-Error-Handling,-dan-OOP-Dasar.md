# 💾 Minggu 4 — File Handling, Error Handling, dan OOP Dasar

Selamat datang di **Minggu 4** dari seri *Belajar Python 01*! 🎓
Pada minggu ini, kamu akan belajar bagaimana cara **membaca dan menulis file**, **menangani error dengan try/except**, serta **mengenal dasar-dasar Pemrograman Berorientasi Objek (OOP)** di Python.

---

## 🎯 Tujuan Pembelajaran

Setelah menyelesaikan minggu ini, kamu akan mampu:

* Membaca dan menulis file teks menggunakan Python.
* Menangani kesalahan tanpa membuat program crash.
* Membuat class dan object sederhana menggunakan konsep OOP.

---

## 📂 1. File Handling — Membaca & Menulis File

### Membuat dan Menulis File

```python
# Membuat file baru dan menulis teks
with open('data.txt', 'w') as file:
    file.write('Halo, ini adalah teks pertama saya di Python!')
print('File berhasil dibuat dan ditulis.')
```

### Membaca File

```python
# Membaca isi file
with open('data.txt', 'r') as file:
    isi = file.read()
    print('Isi file:', isi)
```

📘 **Penjelasan:**

* `open('nama_file', 'mode')` membuka file (mode: `'r'` baca, `'w'` tulis, `'a'` tambah).
* `with` memastikan file tertutup otomatis setelah digunakan.

---

## ⚙️ 2. Error Handling — Try, Except, dan Finally

```python
try:
    angka = int(input('Masukkan angka: '))
    hasil = 10 / angka
    print('Hasil pembagian:', hasil)
except ValueError:
    print('Input harus berupa angka!')
except ZeroDivisionError:
    print('Tidak bisa membagi dengan nol!')
finally:
    print('Program selesai dijalankan.')
```

📗 **Penjelasan:**

* `try`: Blok kode yang mungkin menyebabkan error.
* `except`: Menangani error jika terjadi.
* `finally`: Akan dijalankan selalu, bahkan jika terjadi error.

---

## 🧱 3. OOP Dasar — Class dan Object

Pemrograman Berorientasi Objek (OOP) membantu mengorganisir kode agar lebih rapi dan mudah dikembangkan.

```python
# Membuat class
class Mahasiswa:
    def __init__(self, nama, jurusan):
        self.nama = nama
        self.jurusan = jurusan

    def sapa(self):
        print(f"Halo, saya {self.nama} dari jurusan {self.jurusan}.")

# Membuat object
mhs1 = Mahasiswa("Miyamura", "Informatika")
mhs1.sapa()
```

📙 **Penjelasan:**

* `class` digunakan untuk membuat blueprint (rancangan) objek.
* `__init__()` adalah constructor yang dipanggil saat objek dibuat.
* `self` mewakili objek itu sendiri.

---

## 🧩 4. Contoh Mini Project — Catatan Harian

Program kecil untuk menyimpan dan membaca catatan dari file.

```python
def tulis_catatan():
    teks = input('Tulis catatan kamu: ')
    with open('catatan.txt', 'a') as file:
        file.write(teks + '\n')
    print('Catatan disimpan!')

def baca_catatan():
    try:
        with open('catatan.txt', 'r') as file:
            print('\n=== Daftar Catatan ===')
            print(file.read())
    except FileNotFoundError:
        print('Belum ada catatan disimpan.')

# Menu utama
while True:
    print('\n1. Tulis Catatan')
    print('2. Baca Catatan')
    print('3. Keluar')
    pilihan = input('Pilih menu: ')

    if pilihan == '1':
        tulis_catatan()
    elif pilihan == '2':
        baca_catatan()
    elif pilihan == '3':
        print('Keluar dari program.')
        break
    else:
        print('Pilihan tidak valid!')
```

📘 **Keterangan:**

* Program ini memanfaatkan file handling untuk menyimpan data catatan.
* Terdapat error handling jika file belum ada.
* Menggunakan perulangan untuk menu interaktif.

---

## 🧠 5. Tugas Praktek

1. Buat program yang mencatat pengeluaran harian dan menyimpannya di file `pengeluaran.txt`.
2. Tambahkan fitur pembacaan data dan total pengeluaran.
3. Buat class `Pengeluaran` yang menyimpan atribut `tanggal`, `keterangan`, dan `jumlah`.

---

## 💬 Kesimpulan

Pada minggu ini kamu telah belajar:

* 📂 Membaca dan menulis file dengan Python.
* ⚙️ Menangani kesalahan agar program tidak crash.
* 🧱 Membuat dan menggunakan class serta object dasar.

Selanjutnya, kita akan naik level ke **Minggu 5 — Inheritance, Modul, DateTime, dan Mini Project**. 🚀
