---

## 📘 Minggu 6 — Error Fixing & Menu Utama (Integrasi Fungsi)

### 🎯 Tujuan Pembelajaran

Pada minggu ini, kamu akan belajar:

* Memperbaiki bug pada program Python sebelumnya.
* Mengintegrasikan semua fungsi menjadi satu menu utama.
* Menerapkan **error handling (try/except)** agar program lebih stabil dan tidak mudah crash.
* Membuat alur kerja (flow program) yang lebih profesional dan user-friendly.

---

## 🧩 1. Konsep Integrasi Fungsi

Sebelumnya, kamu sudah membuat banyak fungsi — tapi belum dijalankan secara otomatis.
Di minggu ini, semua fungsi tersebut akan **dihubungkan ke dalam satu menu utama** yang bisa dipilih oleh pengguna.

### Contoh struktur program:

```python
"""
Program Utama Minggu 6
Tujuan: Mengintegrasikan semua fungsi dan menambahkan error handling.
"""

# --- Import Module ---
import math
import datetime

# --- Fungsi Matematika Sederhana ---
def hitung_luas_lingkaran():
    try:
        r = float(input("Masukkan jari-jari lingkaran: "))
        luas = math.pi * (r ** 2)
        print(f"Luas lingkaran: {luas:.2f}")
    except ValueError:
        print("Input harus berupa angka!")

# --- Fungsi Menghitung Umur ---
def hitung_umur():
    try:
        tahun_lahir = int(input("Masukkan tahun lahir kamu: "))
        tahun_sekarang = datetime.datetime.now().year
        umur = tahun_sekarang - tahun_lahir
        print(f"Umur kamu sekarang: {umur} tahun.")
    except ValueError:
        print("Tolong masukkan tahun lahir berupa angka!")

# --- Fungsi Menampilkan Waktu Sekarang ---
def tampilkan_waktu():
    sekarang = datetime.datetime.now()
    print("Waktu saat ini:", sekarang.strftime("%A, %d %B %Y - %H:%M:%S"))

# --- Menu Utama ---
def menu_utama():
    while True:
        print("\n=== MENU UTAMA ===")
        print("1. Hitung Luas Lingkaran")
        print("2. Hitung Umur")
        print("3. Tampilkan Waktu Sekarang")
        print("4. Keluar")
        
        pilihan = input("Pilih menu (1-4): ")

        if pilihan == "1":
            hitung_luas_lingkaran()
        elif pilihan == "2":
            hitung_umur()
        elif pilihan == "3":
            tampilkan_waktu()
        elif pilihan == "4":
            print("Terima kasih! Program selesai.")
            break
        else:
            print("Pilihan tidak valid, coba lagi!")

# --- Jalankan Program ---
if __name__ == "__main__":
    menu_utama()
```

---

## 💡 Penjelasan Kode

| Bagian         | Fungsi         | Penjelasan                                   |
| -------------- | -------------- | -------------------------------------------- |
| `try/except`   | Error Handling | Mencegah crash akibat input yang salah       |
| `math`         | Modul internal | Digunakan untuk menghitung luas lingkaran    |
| `datetime`     | Modul internal | Menampilkan waktu dan menghitung umur        |
| `menu_utama()` | Integrator     | Menyediakan pilihan interaktif bagi pengguna |

---

## 🧠 Tips Debugging

1. **Coba semua menu satu per satu.**
   Pastikan tidak ada error saat input salah.
2. **Uji dengan berbagai tipe input.**
   Misal: huruf, angka negatif, spasi.
3. **Tambahkan warna atau teks pemisah.**
   Agar tampilan terminal lebih nyaman dibaca.

---

## 💼 Mini Project: “Aplikasi Utilitas Pribadi”

Gabungkan semua fungsi yang kamu buat sejak Minggu 2 hingga 5, contohnya:

* Fungsi menghitung luas & volume.
* Fungsi menampilkan data dari file.
* Fungsi kalkulasi tanggal (umur, selisih hari).
* Buat menu utama dengan kategori:

  ```
  1. Kalkulator
  2. File & Data
  3. Waktu & Tanggal
  4. Keluar
  ```

> 🎯 Tujuannya adalah membuat satu **program utama** yang dapat menjalankan seluruh kemampuan yang sudah kamu pelajari sejauh ini.

---

## 🧩 Modul yang Digunakan

* `math` (bawaan Python)
* `datetime` (bawaan Python)
* Tidak perlu instalasi tambahan.

---
