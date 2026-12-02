# Mini-CBIR dan berbagi rahasia citra dengan XOR

Panduan tanya jawab untuk [MatematikaDiskrit.ipynb](./MatematikaDiskrit.ipynb). Proyek memakai 30 foto sampah dari tiga kategori untuk mencari lima citra yang mirip, memulihkan piksel dari tiga share, dan menguji apakah histogram satu share masih memberi petunjuk tentang kategori sumber.

**Cara mencari baris saat presentasi.** Hitung hanya sel kode dari atas. Nomor baris dimulai dari 1 di setiap sel dan mencakup baris kosong. Misalnya, “sel 7, baris 10” adalah operasi `terakhir ^= acak`. Klik lokasi pada tabel untuk melihat salinan fungsi di README, atau cari nama fungsi dengan Ctrl+F di notebook.

<details open>
<summary><strong>Rujukan per fungsi untuk tanya jawab</strong></summary>

| Materi | Fungsi | Lokasi kode | Kegunaan dan arti baris penting |
|---|---|---|---|
| RGB → intensitas | `ke_grayscale()` | [Sel 2, baris 1–4](#kode-ke_grayscale) | Mengubah tiga kanal warna menjadi satu nilai terang–gelap per piksel. Baris 3 memberi bobot lebih besar pada hijau. Baris 4 membulatkan dan menghasilkan citra 8-bit. |
| Pemuatan citra | `muat_dataset()` | [Sel 2, baris 6–25](#kode-muat_dataset) | Membaca gambar menurut urutan nama file. Baris 17 menyimpan RGB resolusi sumber untuk XOR. Baris 18–20 menyiapkan salinan keabuan 256 × 256 untuk CBIR. Fungsi juga mengembalikan kategori dan nama file agar setiap hasil bisa ditelusuri. |
| Histogram ternormalisasi | `pmf()` | [Sel 2, baris 27–31](#kode-pmf) | Baris 29 memetakan intensitas 0–255 ke indeks bin memakai pembagian bulat. Konversi int64 menjaga perkalian agar tidak meluap. Baris 30 menghitung isi setiap bin dan baris 31 membagi dengan jumlah seluruh nilai. Hasilnya adalah vektor proporsi dengan jumlah 1. |
| Statistika diskret | `momen()` | [Sel 4, baris 1–9](#kode-momen) | Menggunakan titik tengah bin dan peluangnya untuk menghitung rerata, variansi, dan kemencengan. Pada baris 8 pangkat tiga mempertahankan arah penyimpangan. Kode menetapkan kemencengan 0 jika simpangan baku nol. |
| Jarak Euclid | `d_euclid()` | [Sel 5, baris 1–2](#kode-d_euclid) | Menerima dua PMF. Menguadratkan selisih per bin, menjumlahkan, lalu mengambil akar. Skor kecil mendapat peringkat lebih tinggi. |
| Jarak Chi-square | `d_chi2()` | [Sel 5, baris 4–7](#kode-d_chi2) | Menghitung jumlah selisih kuadrat berbobot 1/(p+q). Masker pada baris 6 melewati bin yang kosong pada kedua histogram agar pembagi selalu positif. |
| Irisan histogram | `irisan()` | [Sel 5, baris 9–10](#kode-irisan) | Menjumlahkan nilai terkecil dari tiap pasangan bin. Pada PMF identik, seluruh proporsi bertumpang tindih dan skor mencapai 1. |
| Pemeringkatan | `cari_top_k()` | [Sel 5, baris 17–22](#kode-cari_top_k) | Baris 20 menghasilkan pasangan skor dan indeks kandidat sambil melewati indeks kecuali. Baris 21 mengurutkan skor menaik untuk jarak dan menurun untuk irisan. Baris 22 mengembalikan indeks k foto teratas. |
| Evaluasi kategori | `presisi_at_k()` | [Sel 5, baris 24–25](#kode-presisi_at_k) | Membandingkan label setiap hasil dengan label query. Rata-rata nilai True/False merupakan proporsi hasil sekategori. Tiga hasil sekategori dari lima menghasilkan 0,60. |
| Koleksi fitur | `semua_pmf()` | [Sel 5, baris 27–28](#kode-semua_pmf) | Menghasilkan satu PMF untuk setiap foto keabuan dengan jumlah bin yang sama. Urutan PMF mengikuti urutan citra dan label. |
| Leave-one-out | `evaluasi()` | [Sel 5, baris 30–34](#kode-evaluasi) | Menjadikan setiap foto sebagai query. Parameter kecuali=i melewati foto itu sendiri. Fungsi mengembalikan satu presisi per query. Pemanggil menghitung rata-ratanya. |
| Pembagian rahasia | `bagi_xor()` | [Sel 7, baris 1–11](#kode-bagi_xor) | Untuk n=3, baris 7–9 menghasilkan dua masker independen berbentuk sama dengan citra. Baris 10 menerapkan XOR pada salinan citra untuk membentuk share ketiga. Keluaran berisi ketiga array. |
| Rekonstruksi | `gabung_xor()` | [Sel 7, baris 14–21](#kode-gabung_xor) | Menyalin share pertama lalu meng-XOR setiap bagian berikutnya pada posisi yang sama. Pemeriksaan bentuk dan tipe mencegah penggabungan array yang tidak sesuai. Seluruh share yang cocok dari foto dan eksekusi yang sama memulihkan citra. |
| Verifikasi berkas | `baca_share()` | [Sel 7, baris 24–26](#kode-baca_share) | Membaca kembali file PNG sebagai array agar pengujian rekonstruksi menggunakan nilai yang benar-benar tersimpan di Drive. |
| Galat piksel | `mse()` | [Sel 7, baris 29–30](#kode-mse) | Mengembalikan rata-rata kuadrat selisih dua array. Konversi float64 sebelum pengurangan memungkinkan selisih negatif terhitung benar. MSE nol berarti seluruh nilai piksel identik. |
| Simulasi gangguan | `balik_bit()` | [Sel 12, baris 1–5](#kode-balik_bit) | Baris 3 mengundi delapan bit gangguan secara independen per byte dengan peluang p. Baris 4 mengemas hasil menjadi satu byte masker. XOR pada baris 5 membalik posisi yang maskernya bernilai satu. |
| Gangguan satu share | `teori_A()` | [Sel 12, baris 7–8](#kode-teori_A) | Menghitung peluang minimal satu dari delapan bit piksel berubah. Peluang semua bit selamat adalah (1−p)⁸, sehingga peluang piksel salah adalah komplemennya. |
| Gangguan seluruh share | `teori_B()` | [Sel 12, baris 10–12](#kode-teori_B) | Baris 11 menghitung peluang q bahwa posisi bit mengalami sejumlah ganjil pembalikan di antara n share. Baris 12 mengubah q menjadi peluang sedikitnya satu bit salah dalam piksel 8-bit. |
| Pengujian teori | `simulasi_galat()` | [Sel 12, baris 14–27](#kode-simulasi_galat) | Membagi citra keabuan, memberi gangguan pada share pertama (A) atau semua share (B), lalu merekonstruksi gambar. Mengembalikan dua rerata dari seluruh citra dan ulangan, yaitu proporsi piksel yang berubah dan MSE. |
| Uji satu share | `korelasi()` | [Sel 13, baris 1–3](#kode-korelasi) | Meratakan dua array dan menghitung korelasi Pearson antarintensitas pada posisi bersesuaian. Nilai mendekati nol menandakan hubungan linear yang lemah pada data uji. |

</details>

## Bagian program di luar fungsi

| Sel kode | Baris | Apa yang terjadi di sini? |
|---|---|---|
| 1 | 2–3, 16, 20–39 | Mengatur folder input/output, menghubungkan Drive, menetapkan parameter, dan menyiapkan folder hasil baru. Baris 26 menetapkan tiga share. |
| 2 | 33–40 | Memuat seluruh citra dan menguji normalisasi PMF serta posisi bin untuk gambar berintensitas tunggal. |
| 3 | 3–9 | Memilih foto pertama dari setiap kategori untuk menampilkan contoh foto dan histogram. |
| 4 | 12–21 | Menguji momen pada PMF seragam dan menyimpan tabel statistik per foto, lalu menghitung rata-rata per kategori. |
| 5 | 13–15, 37–46 | Menetapkan arah pengurutan, memeriksa skor histogram identik, lalu membandingkan rata-rata presisi dengan acuan acak. |
| 6 | 4–13 | Memilih satu query per kategori untuk grafik. Baris 11 menentukan label “benar” jika kategori hasil sesuai dengan kategori query. |
| 7 | 1–30 | Mendefinisikan fungsi pembagian, penggabungan, pembacaan share, dan MSE. Fungsi dipakai untuk seluruh dataset pada sel 9. |
| 8 | 2–10 | Menguji delapan kombinasi bit S, R1, R2. Baris 5 membentuk S3, baris 6 memulihkan S, dan baris 10 memeriksa seluruh baris tabel. |
| 9 | 3–18, 20–38 | Menulis 30 × 3 PNG, membaca ulang, dan membandingkan RGB hasil rekonstruksi dengan sumber. Baris 16 menguji kondisi saat share terakhir hilang. Hasil per foto masuk ke CSV. |
| 10 | 1–13 | Percobaan jumlah bin. Setiap kombinasi jumlah bin dan ukuran kemiripan dievaluasi pada semua query dan diringkas dalam tabel serta grafik. |
| 11 | 2–7, 10–17 | Membandingkan tiga ukuran pada 32 bin. Matriks dibentuk dari seluruh hasil top-5 dengan Chi-square. Setiap baris dinormalisasi terhadap jumlah hasil untuk kategori query itu. |
| 12 | 29–39, 43–49 | Mengulang percobaan kerusakan bit untuk dua skenario dan lima nilai p. Grafik membandingkan titik simulasi dengan garis teori. |
| 13 | 5–26, 29–47 | Membandingkan query RGB asli dengan query share. Baris 17 mengecualikan sumber untuk Presisi@5. Baris 19–22 menyertakan sumber di antara 30 kandidat agar posisinya bisa diukur. |
| 14 | 1–16 | Merangkum konfigurasi terbaik, hasil XOR, galat bit, uji satu share, dan kategori yang sering tertukar. |

## Pertanyaan yang sering muncul saat membaca kode

**Kenapa foto kaleng yang ditampilkan selalu sama?** Sel 2 baris 12 mengurutkan file berdasarkan nama. Sel 6 baris 5 mengambil indeks pertama yang cocok dengan kategori. Untuk evaluasi, sel 5 baris 30–34 memakai seluruh 30 foto secara bergiliran.

**Kenapa hasil bertuliskan “kertas (salah)” padahal fotonya memang kertas?** Sel 6 baris 11 menjalankan `benar = label[j] == k`. Jika query adalah logam dan hasilnya kertas, perbandingan itu bernilai False. Nama “kertas” berasal dari folder foto hasil.

**Dari mana angka 31,03%?** Pada sel 5 baris 42–43, setelah query dikeluarkan, ada 9 kandidat sekategori di antara 29 foto yang tersisa. Jadi presisi yang diharapkan dari pilihan acak adalah 9/29.

**Mengapa baris 10 pada sel 7 bisa menyembunyikan citra sekaligus memungkinkan pemulihan?** `terakhir` berawal sebagai salinan S. Setelah dua iterasi, nilainya S ⊕ R₁ ⊕ R₂. Pada diagram slide nilai ini dinamai R₃, sedangkan tabel pada sel 8 menyebutnya S3. Ketika tiga share digabung, setiap masker muncul dua kali dan saling meniadakan.

**Apa bukti hasil tersimpan benar?** Pada sel 9 baris 12–15, program membaca PNG dari disk, melakukan XOR, lalu menjalankan `np.array_equal(rek, asli)` dan mengukur MSE. Keluaran notebook menunjukkan 30 dari 30 citra identik dengan MSE nol.

**Mengapa ada seed tetap tetapi share berubah?** Sel 12 baris 29 memakai seed 2029 untuk pola gangguan simulasi. Sel 7 baris 8 memakai `secrets.token_bytes` untuk membuat masker share baru setiap kali dipanggil.

**Kenapa pencarian citra asli menghasilkan 42,7% dan 44,0%?** Sel 5 memakai citra keabuan untuk evaluasi baku. Sel 13 baris 5–7 menghitung PMF seluruh nilai kanal RGB untuk pembanding pada uji share. Pada eksekusi tersimpan, satu share menghasilkan 30,67%, dekat dengan acuan 31,03%.

**Mengapa rangkuman memilih 8 bin padahal 16 bin juga mendapat 47,3%?** Sel 10 baris 2 membulatkan tabel ke tiga desimal. Sel 14 baris 1 mengambil kemunculan pertama nilai tertinggi dalam tabel tersebut.

## Potongan kode asli

Nama berkas dan nomor baris di atas mengacu pada notebook unggahan kelompok. Setiap potongan berikut dimulai pada nomor baris yang tercantum di judulnya.

<a id="kode-ke_grayscale"></a>

### `ke_grayscale()` · sel 2, baris 1–4

```python
def ke_grayscale(rgb):
    """rgb: array (H, W, 3) -> array (H, W) uint8 bernilai 0..255."""
    abu = 0.299 * rgb[..., 0] + 0.587 * rgb[..., 1] + 0.114 * rgb[..., 2]
    return np.clip(np.round(abu), 0, 255).astype(np.uint8)
```

<a id="kode-muat_dataset"></a>

### `muat_dataset()` · sel 2, baris 6–25

```python
def muat_dataset(folder, kategori, ukuran):
    sumber_rgb, citra, label, nama = [], [], [], []
    for k in kategori:
        subfolder = folder / k
        if not subfolder.is_dir():
            raise FileNotFoundError(f"Folder kategori belum ditemukan: {subfolder}")
        for path in sorted(subfolder.iterdir()):
            if not path.is_file() or path.suffix.lower() not in {".jpg", ".jpeg", ".png"}:
                continue
            with Image.open(path) as berkas:
                im = berkas.convert("RGB")
                sumber_rgb.append(np.array(im))
                if im.size != (ukuran, ukuran):
                    im = im.resize((ukuran, ukuran))
                citra.append(ke_grayscale(np.asarray(im, dtype=np.float64)))
            label.append(k)
            nama.append(path.name)
    if len(citra) < 20 or len(set(label)) < 3 or set(label) != set(kategori):
        raise ValueError("Perlu minimal 20 citra dan 3 kategori terisi. Periksa folder kategori.")
    return sumber_rgb, citra, np.array(label), nama
```

<a id="kode-pmf"></a>

### `pmf()` · sel 2, baris 27–31

```python
def pmf(img, bins=BIN_BAKU):
    """Histogram ternormalisasi dengan `bins` bin sama lebar pada rentang 0..255."""
    indeks = (img.astype(np.int64) * bins) // 256
    cacah = np.bincount(indeks.ravel(), minlength=bins)
    return cacah / cacah.sum()
```

<a id="kode-momen"></a>

### `momen()` · sel 4, baris 1–9

```python
def momen(p):
    """Kembalikan (mean, variansi, skewness) dari sebuah pmf."""
    bins = len(p)
    x = (np.arange(bins) + 0.5) * 256 / bins
    mu = (x * p).sum()
    var = (((x - mu) ** 2) * p).sum()
    sd = np.sqrt(var)
    skew = (((x - mu) ** 3) * p).sum() / sd ** 3 if sd > 0 else 0.0
    return mu, var, skew
```

<a id="kode-d_euclid"></a>

### `d_euclid()` · sel 5, baris 1–2

```python
def d_euclid(p, q):
    return float(np.sqrt(((p - q) ** 2).sum()))
```

<a id="kode-d_chi2"></a>

### `d_chi2()` · sel 5, baris 4–7

```python
def d_chi2(p, q):
    s = p + q
    m = s > 0
    return float((((p - q) ** 2)[m] / s[m]).sum())
```

<a id="kode-irisan"></a>

### `irisan()` · sel 5, baris 9–10

```python
def irisan(p, q):
    return float(np.minimum(p, q).sum())
```

<a id="kode-cari_top_k"></a>

### `cari_top_k()` · sel 5, baris 17–22

```python
def cari_top_k(p_query, basis_pmf, ukuran, k=K, kecuali=None):
    """Indeks k citra paling mirip dengan query (citra `kecuali` dilewati)."""
    fn, besar_mirip = UKURAN_KEMIRIPAN[ukuran]
    skor = [(fn(p_query, p), j) for j, p in enumerate(basis_pmf) if j != kecuali]
    skor.sort(key=lambda t: t[0], reverse=besar_mirip)
    return [j for _, j in skor[:k]]
```

<a id="kode-presisi_at_k"></a>

### `presisi_at_k()` · sel 5, baris 24–25

```python
def presisi_at_k(label_query, hasil, semua_label):
    return float(np.mean([semua_label[j] == label_query for j in hasil]))
```

<a id="kode-semua_pmf"></a>

### `semua_pmf()` · sel 5, baris 27–28

```python
def semua_pmf(bins):
    return [pmf(c, bins) for c in citra]
```

<a id="kode-evaluasi"></a>

### `evaluasi()` · sel 5, baris 30–34

```python
def evaluasi(bins, ukuran, k=K):
    """Presisi@k tiap citra (leave-one-out). Kembalikan array panjang N."""
    basis = semua_pmf(bins)
    return np.array([presisi_at_k(label[i], cari_top_k(basis[i], basis, ukuran, k, kecuali=i), label)
                     for i in range(N)])
```

<a id="kode-bagi_xor"></a>

### `bagi_xor()` · sel 7, baris 1–11

```python
def bagi_xor(img, n=N_SHARE):
    """Pilih n-1 array byte acak, lalu hitung share terakhir dari seluruh piksel."""
    if n < 3 or img.dtype != np.uint8:
        raise ValueError("Gunakan n >= 3 dan citra uint8.")
    share = []
    terakhir = img.copy()
    for _ in range(n - 1):
        acak = np.frombuffer(secrets.token_bytes(img.size), dtype=np.uint8).reshape(img.shape)
        share.append(acak)
        terakhir ^= acak
    return share + [terakhir]
```

<a id="kode-gabung_xor"></a>

### `gabung_xor()` · sel 7, baris 14–21

```python
def gabung_xor(daftar_share):
    """XOR elemen demi elemen untuk kumpulan share yang diberikan."""
    hasil = daftar_share[0].copy()
    for bagian in daftar_share[1:]:
        if bagian.shape != hasil.shape or bagian.dtype != hasil.dtype:
            raise ValueError("Ukuran atau tipe piksel share berbeda.")
        hasil ^= bagian
    return hasil
```

<a id="kode-baca_share"></a>

### `baca_share()` · sel 7, baris 24–26

```python
def baca_share(path):
    with Image.open(path) as im:
        return np.array(im)
```

<a id="kode-mse"></a>

### `mse()` · sel 7, baris 29–30

```python
def mse(a, b):
    return float(((a.astype(np.float64) - b.astype(np.float64)) ** 2).mean())
```

<a id="kode-balik_bit"></a>

### `balik_bit()` · sel 12, baris 1–5

```python
def balik_bit(share, p, rng):
    """Balik tiap bit pada array uint8 dengan peluang p (independen)."""
    topeng = rng.random(share.shape + (8,)) < p
    nilai = np.packbits(topeng, axis=-1, bitorder="little")[..., 0]
    return np.bitwise_xor(share, nilai)
```

<a id="kode-teori_A"></a>

### `teori_A()` · sel 12, baris 7–8

```python
def teori_A(p):
    return 1 - (1 - p) ** 8
```

<a id="kode-teori_B"></a>

### `teori_B()` · sel 12, baris 10–12

```python
def teori_B(p, n=N_SHARE):
    q = (1 - (1 - 2 * p) ** n) / 2
    return 1 - (1 - q) ** 8
```

<a id="kode-simulasi_galat"></a>

### `simulasi_galat()` · sel 12, baris 14–27

```python
def simulasi_galat(p, skenario, rng):
    salah, galat_mse = [], []
    for i in range(N):
        bagian_awal = bagi_xor(citra[i], N_SHARE)
        for _ in range(ULANGAN):
            sh = bagian_awal.copy()
            if skenario == "A":
                sh[0] = balik_bit(sh[0], p, rng)
            else:
                sh = [balik_bit(s, p, rng) for s in sh]
            rek = gabung_xor(sh)
            salah.append(np.mean(rek != citra[i]))
            galat_mse.append(mse(rek, citra[i]))
    return np.mean(salah), np.mean(galat_mse)
```

<a id="kode-korelasi"></a>

### `korelasi()` · sel 13, baris 1–3

```python
def korelasi(a, b):
    a = a.ravel().astype(np.float64); b = b.ravel().astype(np.float64)
    return float(((a - a.mean()) * (b - b.mean())).mean() / (a.std() * b.std()))
```
