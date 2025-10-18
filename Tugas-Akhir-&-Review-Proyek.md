<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🎓 Tugas Akhir &amp; Review Proyek</h1>
<p>Selamat datang di tahap terakhir pembelajaran Python! 🐍<br>
Di sini kamu akan menggabungkan semua kemampuan yang telah dipelajari dari <strong>Minggu 1 hingga Minggu 7</strong> menjadi satu <strong>proyek akhir</strong> yang fungsional dan bermanfaat.</p>
<hr>
<h2>🎯 Tujuan Tugas Akhir</h2>
<p>Setelah menyelesaikan proyek ini, kamu akan bisa:</p>
<ul>
<li>
<p>Membuat aplikasi Python sederhana dengan alur logika yang rapi.</p>
</li>
<li>
<p>Menggunakan <strong>OOP (Object-Oriented Programming)</strong> untuk memisahkan fungsi dan data.</p>
</li>
<li>
<p>Menyimpan dan membaca data dalam format <strong>JSON</strong> atau <strong>CSV</strong>.</p>
</li>
<li>
<p>Menggunakan <strong>modul eksternal</strong> seperti <code inline="">requests</code> untuk mengambil data dari API.</p>
</li>
<li>
<p>Mengatasi error umum dengan <code inline="">try/except</code>.</p>
</li>
</ul>
<hr>
<h2>💡 Deskripsi Proyek: "Aplikasi Manajemen Data Pribadi"</h2>
<p>Kamu akan membuat aplikasi berbasis terminal dengan fitur berikut:</p>
<h3>📋 Fitur Utama</h3>
<ol>
<li>
<p><strong>Tambah Data</strong>  → pengguna bisa menambahkan data (nama, umur, email, hobi, dll.)</p>
</li>
<li>
<p><strong>Lihat Data</strong> → menampilkan daftar semua data yang tersimpan.</p>
</li>
<li>
<p><strong>Simpan ke JSON/CSV</strong> → menyimpan semua data ke file.</p>
</li>
<li>
<p><strong>Muat Data dari JSON/CSV</strong> → memuat data saat program dibuka kembali.</p>
</li>
<li>
<p><strong>Ambil Kutipan Acak dari API</strong> (opsional, menggunakan <code inline="">requests</code>).</p>
</li>
<li>
<p><strong>Keluar Program.</strong></p>
</li>
</ol>
<h3>💻 Contoh Tampilan</h3>
<pre><code>=== APLIKASI MANAJEMEN DATA PRIBADI ===
1. Tambah Data
2. Lihat Data
3. Simpan ke File JSON
4. Muat Data dari File JSON
5. Ambil Kutipan Inspiratif (Online)
6. Keluar
Pilihan: _
</code></pre>
<hr>
<h2>🧩 Contoh Implementasi Kode (Struktur Sederhana)</h2>
<pre><code class="language-python">"""
Tugas Akhir: Aplikasi Manajemen Data Pribadi
Modul eksternal yang perlu diinstall: requests
pip install requests
"""

import json
import requests

class ManajemenData:
    def __init__(self):
        self.data = []

    def tambah_data(self):
        nama = input("Masukkan nama: ")
        umur = input("Masukkan umur: ")
        email = input("Masukkan email: ")
        hobi = input("Masukkan hobi: ")
        self.data.append({"nama": nama, "umur": umur, "email": email, "hobi": hobi})
        print(f"Data untuk {nama} berhasil ditambahkan!")

    def tampilkan_data(self):
        if not self.data:
            print("Belum ada data tersimpan.")
            return
        for i, d in enumerate(self.data, 1):
            print(f"{i}. {d['nama']} ({d['umur']} th) - {d['email']} | Hobi: {d['hobi']}")

    def simpan_json(self, filename="data.json"):
        with open(filename, "w") as f:
            json.dump(self.data, f, indent=4)
        print(f"Data berhasil disimpan ke {filename}.")

    def muat_json(self, filename="data.json"):
        try:
            with open(filename, "r") as f:
                self.data = json.load(f)
            print("Data berhasil dimuat!")
        except FileNotFoundError:
            print("File tidak ditemukan!")

    def ambil_kutipan(self):
        try:
            res = requests.get("https://api.quotable.io/random")
            if res.status_code == 200:
                quote = res.json()
                print(f"\n✨ Kutipan: '{quote['content']}' — {quote['author']} ✨\n")
            else:
                print("Gagal mengambil kutipan.")
        except Exception as e:
            print("Terjadi kesalahan:", e)


def menu():
    app = ManajemenData()
    while True:
        print("\n=== MENU UTAMA ===")
        print("1. Tambah Data")
        print("2. Lihat Data")
        print("3. Simpan ke File JSON")
        print("4. Muat Data dari File JSON")
        print("5. Ambil Kutipan Inspiratif (Online)")
        print("6. Keluar")
        pilihan = input("Pilih menu: ")

        if pilihan == "1":
            app.tambah_data()
        elif pilihan == "2":
            app.tampilkan_data()
        elif pilihan == "3":
            app.simpan_json()
        elif pilihan == "4":
            app.muat_json()
        elif pilihan == "5":
            app.ambil_kutipan()
        elif pilihan == "6":
            print("Terima kasih! Sampai jumpa.")
            break
        else:
            print("Pilihan tidak valid!")

if __name__ == "__main__":
    menu()
</code></pre>
<hr>
<h2>✅ Tantangan Opsional (Bonus)</h2>
<ol>
<li>
<p>Tambahkan <strong>fitur pencarian data</strong> berdasarkan nama/email.</p>
</li>
<li>
<p>Gunakan <strong>CSV</strong> sebagai format alternatif penyimpanan.</p>
</li>
<li>
<p>Tambahkan sistem login sederhana (username + password).</p>
</li>
<li>
<p>Buat kelas turunan <code inline="">UserData</code> yang mewarisi dari <code inline="">ManajemenData</code>.</p>
</li>
</ol>
<hr>
<h2>🔍 Review Proyek (Self Assessment)</h2>
<p>Setelah menyelesaikan proyek:</p>

Aspek | Pertanyaan | Sudah / Belum
-- | -- | --
Struktur Kode | Apakah kodenya terorganisir dengan baik (fungsi & kelas)? |  
Error Handling | Apakah program tidak crash saat input salah? |  
OOP | Apakah kamu menggunakan class dan method dengan benar? |  
File Handling | Apakah data bisa disimpan & dibaca kembali? |  
Eksternal Module | Apakah kamu bisa menggunakan requests dengan benar? |  


<p>Isi tabel di atas untuk menilai sendiri progres kamu.</p>
<hr>
<h2>🎓 Penutup</h2>
<p>Selamat! Kamu telah menuntaskan seluruh perjalanan dari <strong>Beginner ➜ Intermediate ➜ Advanced</strong>.</p>
<p>Python bukan sekadar bahasa, tapi alat untuk berkreasi tanpa batas — entah kamu ingin membuat game, web app, atau AI di masa depan.</p>
<blockquote>
<p>🧠 "Code today, create tomorrow."</p>
</blockquote>
<p>💪 Tetap semangat, terus eksperimen, dan jangan ragu untuk berbagi hasil belajarmu di komunitas open source!</p></body></html><!--EndFragment-->
</body>
</html>