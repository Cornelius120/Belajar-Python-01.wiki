# ⚙️ Panduan Instalasi & Setup

Selamat datang di panduan instalasi dan setup proyek **Belajar Python 01**! 🎉
Panduan ini akan membantu kamu menyiapkan semua yang dibutuhkan untuk menjalankan dan memodifikasi kode di repositori ini.

---

## 🐍 1. Instal Python

### 🔹 Windows

1. Buka situs resmi Python: [https://www.python.org/downloads/](https://www.python.org/downloads/)
2. Pilih versi terbaru (disarankan **Python 3.8+**).
3. Jalankan installer, lalu **centang** opsi **“Add Python to PATH”** sebelum klik *Install Now*.
4. Setelah selesai, buka *Command Prompt (CMD)* dan ketik:

   ```bash
   python --version
   ```

   Jika muncul versi Python (contoh: `Python 3.11.5`), berarti instalasi berhasil.

### 🔹 macOS & Linux

Gunakan perintah terminal berikut:

```bash
sudo apt install python3 python3-pip   # untuk Ubuntu/Debian
brew install python                    # untuk macOS (pakai Homebrew)
```

Cek versi:

```bash
python3 --version
```

---

## 💻 2. Instal Visual Studio Code (VS Code)

1. Unduh VS Code dari [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. Instal seperti biasa.
3. Buka VS Code dan pasang ekstensi berikut:

   * **Python (by Microsoft)**
   * **Pylance** (untuk autocompletion & linting)
   * (Opsional) **Code Runner** agar bisa menjalankan file Python langsung dari editor.

> 💡 Tips: Aktifkan *Auto Save* dan *Format on Save* di Settings agar kode selalu rapi.

---

## 🔧 3. Instal Git

Git dibutuhkan untuk *clone*, *commit*, dan *push* kode ke GitHub.

1. Unduh Git di [https://git-scm.com/downloads](https://git-scm.com/downloads)
2. Instal dengan pengaturan default.
3. Cek instalasi lewat terminal / CMD:

   ```bash
   git --version
   ```
4. Jika muncul versi (misal `git version 2.45.1`), berarti sudah terpasang dengan benar.

---

## 📂 4. Clone Repositori Ini

Buka terminal (atau Git Bash), lalu jalankan:

```bash
git clone https://github.com/Cornelius120/Belajar-Python-01.git
```

Setelah itu masuk ke folder proyek:

```bash
cd Belajar-Python-01
```

---

## 🚀 5. Jalankan Program Pertama

Masuk ke salah satu folder minggu, contoh:

```bash
cd "Belajar Python/Minggu 1"
```

Lalu jalankan file Python:

```bash
python pelajaran1.py
```

Jika program menampilkan output seperti `Hello, World!`, berarti semua sudah siap! 🎉

---

## 🧩 6. Instal Modul Eksternal

Sebagian besar file di proyek ini hanya menggunakan **modul bawaan Python**.
Namun, beberapa kode (seperti Minggu 7) membutuhkan modul eksternal seperti `requests`.

Instal dengan perintah:

```bash
pip install requests
```

Untuk memastikan semua modul sudah terpasang:

```bash
pip list
```

> ⚠️ Jika perintah `pip` tidak dikenali, coba gunakan `python -m pip install requests`.

---

## 🧠 7. Struktur Folder Rekomendasi

Simpan semua latihanmu di struktur seperti ini agar rapi:

```
C:\Users\User\Downloads\Belajar Python\
├── Minggu 1
│   ├── pelajaran1.py
│   └── latihan_input_output.py
├── Minggu 2
│   ├── percabangan.py
│   └── perulangan.py
└── Minggu 3 ... dst
```

> 📁 Kamu bisa menambahkan folder baru jika ingin bereksperimen (misal `Eksperimen` atau `Project Tambahan`).

---

## 🧰 8. Menjalankan Program dengan VS Code Terminal

1. Buka VS Code.
2. Tekan **Ctrl + `** (backtick) untuk membuka terminal bawaan.
3. Pastikan terminal aktif di direktori file Python kamu.
4. Jalankan dengan:

   ```bash
   python nama_file.py
   ```

> 💡 Shortcut: Klik kanan di dalam editor → *Run Python File in Terminal*.

---

## 🌟 9. Tips Tambahan

* Gunakan komentar (`#`) untuk mencatat penjelasan di setiap kode.
* Jika program error, baca pesan error-nya dulu sebelum panik 😄.
* Simpan perubahan kode kamu secara berkala menggunakan Git.
* Gunakan `print()` untuk melakukan debugging cepat.

---

## ✅ Selesai!

Selamat, kamu sudah siap untuk mulai belajar Python di proyek ini. 🐍🎓
Lanjut ke halaman berikutnya 👉 **[[Minggu 1 — Dasar Python](https://github.com/Cornelius120/Belajar-Python-01/wiki/Minggu-1)](./Minggu-1)** untuk mulai menulis kode pertamamu!