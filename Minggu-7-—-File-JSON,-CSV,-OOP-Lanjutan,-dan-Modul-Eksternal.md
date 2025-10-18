<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Minggu 7 — File JSON, CSV, OOP Lanjutan, dan Modul Eksternal</h1>
<h2>🔮 Tujuan Pembelajaran</h2>
<p>Di minggu ini, kamu akan belajar bagaimana cara bekerja dengan <strong>format data populer (JSON dan CSV)</strong>, memperdalam <strong>OOP (Object-Oriented Programming)</strong> dengan konsep <strong>inheritance &amp; polymorphism lanjutan</strong>, serta mengenal <strong>modul eksternal</strong> yang sering digunakan oleh developer Python profesional.</p>
<hr>
<h2>🔧 1. Bekerja dengan File JSON</h2>
<p><strong>JSON (JavaScript Object Notation)</strong> adalah format pertukaran data yang ringan dan mudah dibaca. Banyak API dan sistem modern menggunakan JSON untuk komunikasi data.</p>
<h3>Contoh: Menyimpan dan Membaca File JSON</h3>
<pre><code class="language-python">"""
Modul: json (bawaan Python)
Tidak perlu instalasi tambahan.
"""
import json

# Data Python (dictionary)
data = {
    "nama": "Miyamura",
    "umur": 20,
    "hobi": ["Membaca", "Menonton Anime", "Coding"]
}

# --- Menyimpan ke file JSON ---
with open("data.json", "w") as file:
    json.dump(data, file, indent=4)

print("File JSON berhasil disimpan!\n")

# --- Membaca dari file JSON ---
with open("data.json", "r") as file:
    hasil = json.load(file)

print("Isi file JSON:")
print(hasil)
</code></pre>
<p><strong>Penjelasan:</strong></p>
<ul>
<li>
<p><code inline="">json.dump()</code> digunakan untuk menulis data ke file JSON.</p>
</li>
<li>
<p><code inline="">json.load()</code> digunakan untuk membaca file JSON.</p>
</li>
</ul>
<hr>
<h2>🔢 2. Bekerja dengan File CSV</h2>
<p><strong>CSV (Comma-Separated Values)</strong> biasa digunakan untuk menyimpan data tabel (misalnya Excel).</p>
<h3>Contoh: Menulis dan Membaca File CSV</h3>
<pre><code class="language-python">"""
Modul: csv (bawaan Python)
Tidak perlu instalasi tambahan.
"""
import csv

# --- Menulis CSV ---
data_mahasiswa = [
    ["Nama", "Umur", "Jurusan"],
    ["Miyamura", 20, "Informatika"],
    ["Izumi", 21, "Teknik Komputer"]
]

with open("mahasiswa.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(data_mahasiswa)

print("File CSV berhasil disimpan!\n")

# --- Membaca CSV ---
with open("mahasiswa.csv", "r") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
</code></pre>
<p><strong>Penjelasan:</strong></p>
<ul>
<li>
<p><code inline="">csv.writer()</code> digunakan untuk menulis data ke file CSV.</p>
</li>
<li>
<p><code inline="">csv.reader()</code> digunakan untuk membaca file CSV baris demi baris.</p>
</li>
</ul>
<hr>
<h2>🖥️ 3. OOP Lanjutan: Inheritance &amp; Polymorphism</h2>
<p>Mari kita kembangkan konsep <strong>class dan inheritance</strong> yang sudah kamu pelajari sebelumnya.</p>
<h3>Contoh: Pewarisan (Inheritance) dan Polymorphism</h3>
<pre><code class="language-python">class Hewan:
    def __init__(self, nama):
        self.nama = nama

    def suara(self):
        return "(tidak diketahui)"

class Kucing(Hewan):
    def suara(self):
        return "Meong!"

class Anjing(Hewan):
    def suara(self):
        return "Guk!"

# --- Polymorphism ---
daftar_hewan = [Kucing("Miko"), Anjing("Rex"), Hewan("Makhluk Misterius")]

for h in daftar_hewan:
    print(f"{h.nama} bersuara: {h.suara()}")
</code></pre>
<p><strong>Penjelasan:</strong></p>
<ul>
<li>
<p><code inline="">class Kucing(Hewan)</code> berarti <code inline="">Kucing</code> mewarisi semua atribut dari <code inline="">Hewan</code>.</p>
</li>
<li>
<p><code inline="">Polymorphism</code> memungkinkan objek berbeda menjalankan fungsi <code inline="">suara()</code> dengan hasil berbeda.</p>
</li>
</ul>
<hr>
<h2>🛠️ 4. Modul Eksternal (Harus Diinstal)</h2>
<p>Beberapa modul populer di Python <strong>tidak disertakan secara default</strong>, jadi perlu diinstal menggunakan <strong>pip</strong>.</p>
<h3>Contoh 1: Modul <code inline="">requests</code> untuk Mengambil Data API</h3>
<pre><code class="language-python">"""
Modul eksternal: requests
Perlu diinstal terlebih dahulu dengan perintah:
&gt; pip install requests
"""
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"
res = requests.get(url)

if res.status_code == 200:
    data = res.json()
    print("Judul:", data["title"])
else:
    print("Gagal mengambil data dari API!")
</code></pre>
<h3>Contoh 2: Modul <code inline="">pandas</code> untuk Analisis Data CSV</h3>
<pre><code class="language-python">"""
Modul eksternal: pandas
Perlu diinstal terlebih dahulu dengan perintah:
&gt; pip install pandas
"""
import pandas as pd

data = pd.read_csv("mahasiswa.csv")
print(data)
</code></pre>
<hr>
<h2>📊 5. Mini Project: Sistem Data Mahasiswa (JSON &amp; CSV)</h2>
<p>Buat program yang bisa menyimpan dan membaca data mahasiswa baik dalam <strong>JSON maupun CSV</strong>.</p>
<h3>Fitur yang bisa kamu buat:</h3>
<ul>
<li>
<p>Tambah data mahasiswa.</p>
</li>
<li>
<p>Simpan ke file JSON &amp; CSV.</p>
</li>
<li>
<p>Tampilkan data dari file.</p>
</li>
<li>
<p>Keluar program.</p>
</li>
</ul>
<hr>
<h2>📂 Rangkuman Minggu 7</h2>

Materi | Modul | Instalasi
-- | -- | --
JSON | json | Tidak perlu
CSV | csv | Tidak perlu
OOP Lanjutan | built-in | Tidak perlu
API Request | requests | pip install requests
Analisis Data | pandas | pip install pandas


<hr>
<h2>🔹 Tugas Praktek</h2>
<ol>
<li>
<p>Buat script untuk membaca file JSON yang berisi daftar anime dan menampilkannya dalam format tabel.</p>
</li>
<li>
<p>Simpan data hasil input pengguna ke file CSV.</p>
</li>
<li>
<p>Gunakan class untuk membuat objek data yang mewakili tiap anime (misalnya <code inline="">class Anime</code>).</p>
</li>
</ol>
<blockquote>
<p>💡 <em>Selamat! Minggu ke-7 ini kamu sudah mulai menyentuh level intermediate Python. Setelah ini, kamu siap membuat aplikasi kecil yang lebih kompleks!</em></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>