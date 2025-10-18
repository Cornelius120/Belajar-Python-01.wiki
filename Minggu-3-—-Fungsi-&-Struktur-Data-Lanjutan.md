<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧠 Minggu 3 — Fungsi &amp; Struktur Data Lanjutan</h1>
<p>Selamat datang di <strong>Minggu 3</strong> dari seri <em>Belajar Python 01</em>! 🎉<br>
Pada minggu ini, kita akan membahas <strong>fungsi (function)</strong> dan <strong>struktur data</strong> lanjutan seperti <em>List, Tuple, Set,</em> dan <em>Dictionary</em>. Materi ini penting banget karena hampir semua program Python bergantung pada konsep ini.</p>
<hr>
<h2>🎯 Tujuan Pembelajaran</h2>
<p>Setelah menyelesaikan Minggu 3, kamu akan mampu:</p>
<ul>
<li>
<p>Membuat dan menggunakan <strong>fungsi dengan parameter &amp; nilai balik</strong>.</p>
</li>
<li>
<p>Memahami <strong>scope variabel (global &amp; lokal)</strong>.</p>
</li>
<li>
<p>Menggunakan <strong>struktur data Python</strong> untuk menyimpan dan memanipulasi data.</p>
</li>
<li>
<p>Menggunakan <strong>loop dan fungsi built-in</strong> untuk mengolah data secara efisien.</p>
</li>
</ul>
<hr>
<h2>🧩 1. Fungsi Dasar di Python</h2>
<p>Fungsi adalah blok kode yang hanya berjalan saat dipanggil.</p>
<pre><code class="language-python"># fungsi sederhana
def sapa():
    print("Halo, selamat datang di Belajar Python!")

# pemanggilan fungsi
sapa()
</code></pre>
<h3>Fungsi dengan Parameter dan Return</h3>
<pre><code class="language-python">def tambah(a, b):
    return a + b

hasil = tambah(10, 5)
print(f"Hasil penjumlahan: {hasil}")
</code></pre>
<p>📘 <strong>Penjelasan:</strong></p>
<ul>
<li>
<p><code inline="">def</code> digunakan untuk mendefinisikan fungsi.</p>
</li>
<li>
<p><code inline="">return</code> mengembalikan nilai ke pemanggil fungsi.</p>
</li>
<li>
<p>Fungsi bisa memiliki lebih dari satu parameter.</p>
</li>
</ul>
<hr>
<h2>🧭 2. Scope Variabel</h2>
<p>Scope menentukan di mana variabel bisa diakses.</p>
<pre><code class="language-python">x = 10  # variabel global

def ubah_nilai():
    x = 5  # variabel lokal
    print("Nilai di dalam fungsi:", x)

ubah_nilai()
print("Nilai di luar fungsi:", x)
</code></pre>
<p>📗 <strong>Catatan:</strong> Variabel lokal hanya berlaku di dalam fungsi tempat dia didefinisikan.</p>
<hr>
<h2>📚 3. Struktur Data Python</h2>
<h3>List</h3>
<pre><code class="language-python">buah = ["apel", "pisang", "ceri"]
buah.append("mangga")
print(buah)
</code></pre>
<h3>Tuple</h3>
<pre><code class="language-python">angka = (1, 2, 3, 4)
print(angka[0])
</code></pre>
<h3>Set</h3>
<pre><code class="language-python">warna = {"merah", "hijau", "biru"}
warna.add("kuning")
print(warna)
</code></pre>
<h3>Dictionary</h3>
<pre><code class="language-python">mahasiswa = {"nama": "Miyamura", "umur": 21, "jurusan": "Informatika"}
print(mahasiswa["nama"])
</code></pre>
<p>📙 <strong>Penjelasan:</strong></p>
<ul>
<li>
<p><strong>List</strong>: data berurutan, bisa diubah.</p>
</li>
<li>
<p><strong>Tuple</strong>: data berurutan, <em>tidak bisa diubah</em>.</p>
</li>
<li>
<p><strong>Set</strong>: kumpulan unik, tanpa urutan.</p>
</li>
<li>
<p><strong>Dictionary</strong>: pasangan <em>key-value</em>.</p>
</li>
</ul>
<hr>
<h2>🧮 4. Looping pada Struktur Data</h2>
<pre><code class="language-python">buah = ["apel", "pisang", "ceri"]
for item in buah:
    print("Saya suka", item)
</code></pre>
<pre><code class="language-python">angka = [1, 2, 3, 4, 5]
kubik = [x**3 for x in angka]  # list comprehension
print(kubik)
</code></pre>
<p>📘 <strong>List Comprehension</strong> adalah cara singkat membuat list dari iterasi.</p>
<hr>
<h2>🧠 5. Fungsi Built-in yang Sering Dipakai</h2>

Fungsi | Deskripsi
-- | --
len() | Menghitung panjang data
max() | Nilai maksimum
min() | Nilai minimum
sum() | Menjumlahkan isi list
sorted() | Mengurutkan data
type() | Mengetahui tipe data


<p>Contoh:</p>
<pre><code class="language-python">data = [5, 2, 9, 1]
print("Jumlah:", sum(data))
print("Data diurutkan:", sorted(data))
</code></pre>
<hr>
<h2>🧩 6. Tugas Praktek</h2>
<ol>
<li>
<p>Buat fungsi untuk mencari <strong>angka terbesar</strong> dari tiga bilangan.</p>
</li>
<li>
<p>Buat fungsi untuk menghitung <strong>rata-rata nilai siswa</strong> dari list.</p>
</li>
<li>
<p>Gunakan dictionary untuk menyimpan <strong>data mahasiswa</strong> dan tampilkan semua nilainya menggunakan loop.</p>
</li>
</ol>
<hr>
<h2>💬 Kesimpulan</h2>
<p>Pada minggu ini kamu telah belajar:</p>
<ul>
<li>
<p>Cara membuat dan menggunakan fungsi.</p>
</li>
<li>
<p>Perbedaan variabel lokal dan global.</p>
</li>
<li>
<p>Struktur data dasar Python: List, Tuple, Set, Dict.</p>
</li>
<li>
<p>Looping dan manipulasi data menggunakan comprehension.</p>
</li>
</ul>
<p>Selanjutnya, kita akan masuk ke <strong>Minggu 4 — File Handling &amp; Error Handling + OOP Dasar</strong>. 🚀</p></body></html><!--EndFragment-->
</body>
</html>