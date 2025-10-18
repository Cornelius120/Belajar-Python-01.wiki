# 🧩 Minggu 5 — Inheritance, Modul, DateTime, dan Mini Project

Selamat datang di **Minggu 5** dari seri *Belajar Python 01*! 🚀
Pada minggu ini, kamu akan belajar konsep **Inheritance (Pewarisan Kelas)**, cara membuat dan menggunakan **modul**, serta memanfaatkan modul **datetime** dan **random**. Di akhir, kamu akan mengerjakan **mini project** sederhana yang menggabungkan semua konsep ini.

---

## 🎯 Tujuan Pembelajaran

Setelah menyelesaikan minggu ini, kamu akan bisa:

* Membuat class turunan dengan konsep **Inheritance**.
* Menggunakan dan membuat **modul Python sendiri**.
* Memanfaatkan modul bawaan seperti **datetime** dan **random**.
* Menggabungkan konsep OOP & modul ke dalam proyek kecil.

---

## 🧱 1. Inheritance (Pewarisan Kelas)

Inheritance memungkinkan class baru mewarisi atribut dan method dari class lain.

```python
# Class induk
class Hewan:
    def __init__(self, nama):
        self.nama = nama

    def bersuara(self):
        print("Hewan ini bersuara...")

# Class turunan
class Kucing(Hewan):
    def bersuara(self):
        print(f"{self.nama} berkata: Meong!")

# Membuat object dari class turunan
kucing1 = Kucing("Mochi")
kucing1.bersuara()
```

📘 **Penjelasan:**

* Class `Kucing` mewarisi semua atribut & method dari `Hewan`.
* Method `bersuara()` di-*override* agar sesuai dengan perilaku kucing.

---

## 📦 2. Modul Python — Impor & Ekspor Fungsi

Modul adalah file `.py` berisi fungsi atau class yang bisa digunakan di file lain.

### Buat file `matematika.py`

```python
def tambah(a, b):
    return a + b

def kali(a, b):
    return a * b
```

### Gunakan di file utama `main.py`

```python
import matematika

print(matematika.tambah(3, 5))
print(matematika.kali(4, 6))
```

📗 **Penjelasan:**

* `import nama_modul` untuk memanggil modul yang ada di folder yang sama.
* Modul berguna untuk memecah program besar menjadi bagian kecil dan rapi.

---

## ⏰ 3. Modul DateTime

Modul `datetime` digunakan untuk bekerja dengan waktu dan tanggal.

```python
import datetime

hari_ini = datetime.date.today()
waktu_sekarang = datetime.datetime.now()

print("Tanggal hari ini:", hari_ini)
print("Waktu sekarang:", waktu_sekarang.strftime('%H:%M:%S'))
```

📙 **Penjelasan:**

* `datetime.date.today()` memberi tanggal saat ini.
* `strftime()` digunakan untuk memformat tanggal/waktu.

> 🧩 **Modul ini sudah bawaan Python**, jadi tidak perlu di-install.

---

## 🎲 4. Modul Random

Modul `random` digunakan untuk menghasilkan nilai acak.

```python
import random

angka_acak = random.randint(1, 10)
warna = random.choice(["merah", "hijau", "biru"])

print(f"Angka acak: {angka_acak}")
print(f"Warna pilihan: {warna}")
```

📗 **Penjelasan:**

* `randint(a, b)` → menghasilkan angka acak antara `a` dan `b`.
* `choice(list)` → memilih satu elemen acak dari list.

---

## 🧠 5. Mini Project — Generator Kode Voucher

Kita akan buat program untuk membuat dan menyimpan kode voucher acak ke file `.txt`.

```python
import random
import datetime

def buat_kode(jumlah):
    kode_list = []
    for _ in range(jumlah):
        kode = ''.join(random.choices('ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789', k=8))
        kode_list.append(kode)
    return kode_list

def simpan_kode(kode_list):
    tanggal = datetime.date.today()
    nama_file = f"voucher_{tanggal}.txt"
    with open(nama_file, 'w') as file:
        for kode in kode_list:
            file.write(kode + '\n')
    print(f"{len(kode_list)} kode voucher disimpan ke {nama_file}")

# Program utama
jumlah = int(input('Masukkan jumlah kode voucher yang ingin dibuat: '))
kode = buat_kode(jumlah)
simpan_kode(kode)
```

📘 **Penjelasan:**

* Program menggunakan `random` untuk membuat kode unik.
* File hasil disimpan dengan nama sesuai tanggal pembuatan.
* Program menggabungkan konsep `function`, `file handling`, dan `modul`.

---

## 🧩 6. Tugas Praktek

1. Buat modul `konversi.py` yang berisi fungsi:

   * `celcius_ke_fahrenheit(c)`
   * `fahrenheit_ke_celcius(f)`
2. Buat program utama `suhu.py` yang mengimpor modul tersebut dan meminta input dari user.
3. Tambahkan tanggal dan waktu saat hasil konversi ditampilkan menggunakan `datetime`.

---

## 💬 Kesimpulan

Pada minggu ini kamu telah belajar:

* 📘 Dasar pewarisan kelas (Inheritance).
* 📦 Cara membuat & menggunakan modul Python.
* ⏰ Penggunaan modul `datetime`.
* 🎲 Membuat nilai acak dengan modul `random`.
* 🧩 Membangun mini project berbasis file & fungsi.

Selanjutnya, kita akan lanjut ke **Minggu 6 — Proyek Intermediate (Menu App + Error Handling)** untuk mengasah logika dan struktur program yang lebih kompleks! 💪
