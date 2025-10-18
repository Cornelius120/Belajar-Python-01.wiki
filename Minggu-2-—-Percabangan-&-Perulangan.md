<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧠 Minggu 2 — Percabangan &amp; Perulangan</h1>
<p>Pada minggu kedua ini, kita mulai masuk ke konsep logika pemrograman Python yang lebih dinamis — bagaimana program <strong>membuat keputusan (percabangan)</strong> dan <strong>mengulang instruksi (perulangan)</strong>.</p>
<hr>
<h2>🎯 Tujuan Pembelajaran</h2>
<ol>
<li>
<p>Memahami cara kerja <strong>percabangan (if, elif, else)</strong>.</p>
</li>
<li>
<p>Memahami konsep <strong>operator perbandingan dan logika</strong>.</p>
</li>
<li>
<p>Mampu membuat <strong>program dengan perulangan</strong> menggunakan <code inline="">for</code> dan <code inline="">while</code>.</p>
</li>
<li>
<p>Mengetahui cara <strong>menghentikan</strong> atau <strong>melanjutkan</strong> perulangan dengan <code inline="">break</code> dan <code inline="">continue</code>.</p>
</li>
</ol>
<hr>
<h2>🧩 Materi 1 — Percabangan (if, elif, else)</h2>
<p>Percabangan digunakan untuk membuat keputusan berdasarkan kondisi tertentu.</p>
<pre><code class="language-python"># Contoh 1: Percabangan sederhana
umur = 18
if umur &gt;= 17:
    print("Kamu sudah cukup umur untuk membuat KTP.")
else:
    print("Kamu belum cukup umur.")

# Contoh 2: Percabangan bertingkat
nilai = 85
if nilai &gt;= 90:
    print("Nilai kamu A")
elif nilai &gt;= 80:
    print("Nilai kamu B")
elif nilai &gt;= 70:
    print("Nilai kamu C")
else:
    print("Nilai kamu D")
</code></pre>
<h3>🔍 Penjelasan</h3>
<ul>
<li>
<p><code inline="">if</code> digunakan untuk memeriksa kondisi pertama.</p>
</li>
<li>
<p><code inline="">elif</code> digunakan jika ada kondisi tambahan.</p>
</li>
<li>
<p><code inline="">else</code> digunakan jika semua kondisi sebelumnya salah.</p>
</li>
</ul>
<hr>
<h2>🧮 Materi 2 — Operator Perbandingan &amp; Logika</h2>

Operator | Arti | Contoh
-- | -- | --
== | Sama dengan | x == y
!= | Tidak sama dengan | x != y
> | Lebih besar | x > y
< | Lebih kecil | x < y
>= | Lebih besar sama dengan | x >= y
<= | Lebih kecil sama dengan | x <= y


<hr>
<h2>🔁 Materi 3 — Perulangan (for dan while)</h2>
<p>Perulangan digunakan untuk menjalankan kode secara berulang.</p>
<h3><code inline="">for loop</code></h3>
<pre><code class="language-python"># Contoh 1: Perulangan dengan for
for i in range(5):
    print("Perulangan ke-", i)

# Contoh 2: Perulangan pada list
buah = ["apel", "jeruk", "mangga"]
for item in buah:
    print("Saya suka", item)
</code></pre>
<h3><code inline="">while loop</code></h3>
<pre><code class="language-python"># Contoh 3: Perulangan dengan while
angka = 1
while angka &lt;= 5:
    print("Angka:", angka)
    angka += 1
</code></pre>
<hr>
<h2>⏹️ Materi 4 — Break dan Continue</h2>
<p><code inline="">break</code> digunakan untuk <strong>menghentikan perulangan</strong> sepenuhnya.<br>
<code inline="">continue</code> digunakan untuk <strong>melewati satu iterasi</strong>, lalu lanjut ke iterasi berikutnya.</p>
<pre><code class="language-python"># Contoh penggunaan break dan continue
for i in range(1, 10):
    if i == 5:
        print("Berhenti di angka 5!")
        break  # hentikan loop
    elif i % 2 == 0:
        continue  # lewati angka genap
    print("Angka:", i)
</code></pre>
<hr>
<h2>🎓 Tugas Praktek</h2>
<p>Buat program interaktif yang meminta input pengguna dan menentukan kategori umur:</p>
<pre><code class="language-python">"""
Program: Kategori Umur
Deskripsi: Menentukan apakah seseorang termasuk anak-anak, remaja, dewasa, atau lansia.
"""

try:
    umur = int(input("Masukkan umur kamu: "))
    if umur &lt; 0:
        print("Umur tidak valid!")
    elif umur &lt;= 12:
        print("Kamu masih anak-anak.")
    elif umur &lt;= 17:
        print("Kamu remaja.")
    elif umur &lt;= 59:
        print("Kamu dewasa.")
    else:
        print("Kamu lansia.")
except ValueError:
    print("Masukkan angka yang valid!")
</code></pre>
<hr>
<h2>💡 Tantangan Tambahan</h2>
<ol>
<li>
<p>Buat program untuk menghitung <strong>nilai rata-rata siswa</strong> dan menentukan <strong>kelulusan (lulus/tidak)</strong>.</p>
</li>
<li>
<p>Buat program <strong>menu interaktif sederhana</strong> dengan pilihan:</p>
<ul>
<li>
<ol>
<li>
<p>Hitung luas persegi</p>
</li>
</ol>
</li>
<li>
<ol start="2">
<li>
<p>Hitung luas lingkaran</p>
</li>
</ol>
</li>
<li>
<ol start="3">
<li>
<p>Keluar dari program</p>
</li>
</ol>
</li>
</ul>
</li>
</ol>
<p>Gunakan <code inline="">while</code> agar program bisa berjalan terus sampai user memilih keluar.</p>
<hr>
<h2>📂 File Referensi</h2>
<ul>
<li>
<p><code inline="">percabangan.py</code></p>
</li>
<li>
<p><code inline="">perulangan.py</code></p>
</li>
<li>
<p><code inline="">break_continue.py</code></p>
</li>
<li>
<p><code inline="">tugas_kategori_umur.py</code></p>
</li>
</ul>
<hr>
<h2>🧭 Next Step</h2>
<p>➡️ <strong>Minggu 3 — Fungsi &amp; Struktur Data Lanjutan</strong>: kita akan belajar membuat fungsi sendiri, memahami parameter, return value, dan mulai bermain dengan struktur data seperti list dan dictionary!</p></body></html><!--EndFragment-->
</body>
</html>