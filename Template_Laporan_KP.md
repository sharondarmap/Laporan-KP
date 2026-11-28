Pengembangan Laporan Kerja Praktik
di PT Sistem dan Teknologi Informasi

Laporan ini disusun untuk memenuhi tugas mata kuliah
II4090 Kerja Praktik

Oleh

John Doe
18299000

PROGRAM STUDI SISTEM DAN TEKNOLOGI INFORMASI
SEKOLAH TEKNIK ELEKTRO DAN INFORMATIKA
INSTITUT TEKNOLOGI BANDUNG
Agustus 2026

ii

LEMBAR PENGESAHAN

Pengembangan Laporan Kerja Praktik
di PT Sistem dan Teknologi Informasi

Laporan Kerja Praktik

Oleh

John Doe
18299000

Program Studi Sistem dan Teknologi Informasi
Sekolah Teknik Elektro dan Informatika
Institut Teknologi Bandung

Laporan Kerja Praktik ini telah disetujui dan disahkan
di Bandung, pada tanggal 4 Agustus 2026

Pembimbing

Dr. Ir. John Doe, M.T.

NIP. 123456789

iii

iv

LEMBAR PERNYATAAN

Saya yang bertanda tangan di bawah ini menyatakan dengan sesungguhnya bahwa:

1. Laporan kerja praktik ini adalah hasil karya saya sendiri yang dibuat dengan

sebenar-benarnya sesuai dengan kaidah ilmiah dan etika akademik.

2. Semua sumber rujukan dan data yang saya gunakan dalam penyusunan lapor-
an kerja praktik ini, baik yang berupa kutipan langsung maupun tidak lang-
sung, telah saya cantumkan sumbernya dengan baik dan benar sesuai dengan
ketentuan penulisan laporan kerja praktik.

3. Isi laporan ini belum pernah diajukan pada program pendidikan di institusi

mana pun.

Apabila di kemudian hari terbukti bahwa laporan ini melanggar hal-hal di atas, saya
bersedia menerima sanksi sesuai dengan peraturan yang berlaku di Institut Teknolo-
gi Bandung.

Bandung, 4 Agustus 2026

John Doe
NIM: 18299000

v

vi

ABSTRAK

Pengembangan Laporan Kerja Praktik
di PT Sistem dan Teknologi Informasi

oleh

John Doe
123456789

Tuliskan abstrak laporan hasil kerja praktik Anda dalam bentuk extended abstrak
dengan batasan maksimal satu halaman dan ditulis hanya dalam satu paragraf sa-
ja. Abstrak adalah miniatur sebuah karangan yang menggambarkan seluruh isi ka-
rangan. Oleh karena itu, abstrak paling tidak mencakup latar belakang, rumusan
masalah, dan tujuan kerja praktik yang dilakukan. Tuliskan juga metodologi atau
tahapan yang dilakukan dalam pelaksanaan kerja praktik. Jelaskan apa yang dila-
kukan dalam kerja praktik dan hasil serta analisisnya. Pada bagian akhir abstrak
agar dilengkapi dengan minimal 3 (tiga) kata kunci, yang di antaranya adalah kata
kunci dalam bidang sistem dan teknologi informasi.

Kata kunci: sistem informasi, proses bisnis, keamanan informasi, metode kriptogra-
fi.

vii

viii

KATA PENGANTAR

Puji syukur kami panjatkan ke hadirat Tuhan Yang Maha Esa karena atas rahmat
dan karunia-Nya, saya dapat menyelesaikan penulisan Laporan Kerja Praktik yang
berjudul ”Pengembangan Laporan Kerja Praktik di PT Sistem dan Teknologi Infor-
masi”. Laporan ini disusun sebagai salah satu syarat untuk menyelesaikan mata
kuliah II4090 Kerja Praktik di Program Studi Sistem dan Teknologi Informasi.

Bandung, 20 Mei 2026
Penulis

John Doe

ix

x

DAFTAR ISI

.

.

.

.

. .

iii
LEMBAR PENGESAHAN . . . . . . . . . . . . . . . . . . . . . . . . . . .
v
LEMBAR PERNYATAAN . . . . . . . . . . . . . . . . . . . . . . . . . . .
. . . . . . . . . . . . . . . . . . . . . . . . . . . vii
.
ABSTRAK . .
.
ix
. . . . . . . . . . . . . . . . . . . . . . . . . . .
.
KATA PENGANTAR . .
. . . . . . . . . . . . . . . . . . . . . . . . . . .
xi
.
DAFTAR ISI
.
.
. . . . . . . . . . . . . . . . . . . . . . . . . . . xiii
DAFTAR GAMBAR . .
DAFTAR TABEL .
. . . . . . . . . . . . . . . . . . . . . . . . . . . . xv
.
DAFTAR ALGORITMA . . . . . . . . . . . . . . . . . . . . . . . . . . . . xvii
DAFTAR KODE PROGRAM . . . . . . . . . . . . . . . . . . . . . . . . . xix
DAFTAR SINGKATAN . . . . . . . . . . . . . . . . . . . . . . . . . . . . xxi
. . . . . . . . . . . . . . . . . . . . . . . . . . . xxiii
DAFTAR SIMBOL . .

.

.

.

.

.

.

.

I

.

. . . . . . . . . . . . . . . . . . . . . . . . . . .
PENDAHULUAN .
Latar Belakang . . . . . . . . . . . . . . . . . . . . . . . . . . . .
I.1
Tempat dan Waktu Pelaksanaan . . . . . . . . . . . . . . . . . . .
I.2
I.3 Ruang Lingkup Kerja Praktik . . . . . . . . . . . . . . . . . . . .
Sistematika Penulisan . . . . . . . . . . . . . . . . . . . . . . . .
I.4

II ORGANISASI ATAU LINGKUNGAN KERJA PRAKTIK . . . . . .
II.1 Profil Perusahaan . . . . . . . . . . . . . . . . . . . . . . . . . .
II.2 Struktur Organisasi . . . . . . . . . . . . . . . . . . . . . . . . . .
. . . . . . . . . . . . . . . . . . . . . . . . . . .
II.3 Unit Kerja . .
II.4 Lingkungan Kerja . . . . . . . . . . . . . . . . . . . . . . . . . .

.

III JUDUL PEKERJAAN . . . . . . . . . . . . . . . . . . . . . . . . . .
III.1 Penulisan referensi . . . . . . . . . . . . . . . . . . . . . . . . . .
III.2 Penulisan Gambar, Tabel, Rumus, dan Kode Program . . . . . . .
III.2.1 Penulisan Gambar
. . . . . . . . . . . . . . . . . . . . . .
III.2.2 Penulisan Tabel . . . . . . . . . . . . . . . . . . . . . . . .
III.2.2.1 Penulisan Tabel Pendek . . . . . . . . . . . . . . .
III.2.2.2 Mengimpor Tabel dari Berkas Eksternal
. . . . . .
III.2.2.3 Tabel yang Sangat Panjang . . . . . . . . . . . . .
III.2.3 Penulisan Rumus atau Persamaan Matematika Menggunak-

1
1
1
1
1

3
3
3
3
3

5
6
6
6
8
8
9
9

an LATEX dan Penomorannya . . . . . . . . . . . . . . . . . 12
III.2.4 Penulisan Kode Program, Script atau Pseudocode . . . . . . 13
III.2.5 Penulisan Algoritma . . . . . . . . . . . . . . . . . . . . . 13

IV PENUTUP .

.

.

.

. .

. . . . . . . . . . . . . . . . . . . . . . . . . . . 17
IV.1 Rangkuman Pelaksanaan Pekerjaan . . . . . . . . . . . . . . . . . 17
IV.2 Rangkuman Hasil Pekerjaan . . . . . . . . . . . . . . . . . . . . . 17
. . . . . . . . . . . . . . . . . . . . . . . . . . . 17
IV.3 Evaluasi Diri .
IV.4 Saran .
. . . . . . . . . . . . . . . . . . . . . . . . . . . 17
.
IV.5 Ucapan Terima Kasih . . . . . . . . . . . . . . . . . . . . . . . . 17

. .

.
.

.

Lampiran A SOURCE CODE . . . . . . . . . . . . . . . . . . . . . . . . 21

xi

A.1 Perangkat Lunak untuk Akuisisi Data dari Sensor Ultrasonik . . . 21
A.2 Perangkat Lunak untuk Pengolahan Data Akuisisi dan Visualisasi

Hasil Pengukuran Jarak . . . . . . . . . . . . . . . . . . . . . . . 22

Lampiran B HASIL SURVEI LAPANGAN . . . . . . . . . . . . . . . . 23
B.1 Foto Survei Lokasi 1 . . . . . . . . . . . . . . . . . . . . . . . . . 23
B.2 Foto Survei Lokasi 2 . . . . . . . . . . . . . . . . . . . . . . . . . 23
. . . . . . . . . . . . . 23
B.3 Transkrip Wawancara dengan Narasumber

xii

DAFTAR GAMBAR

III.1 Contoh peletakan gambar di bagian atas halaman . . . . . . . . . .
III.2 Contoh peletakan gambar dengan judul yang panjang sehingga ditu-
lis dalam beberapa baris . . . . . . . . . . . . . . . . . . . . . . . .

7

8

xiii

xiv

DAFTAR TABEL

III.1 Contoh tabel yang menggunakan tabularx untuk mengatur lebar

kolom secara fleksibel. Selain itu, tabel ini juga menggunakan threeparttable
untuk menambahkan catatan kaki pada tabel dan opsi X agar lebar
kolom fleksibel menyesuaikan lebar tabel.

9
. . . . . . . . . . . . . .
III.2 Tabel yang menggunakan format standar | l | c | r | . . . . .
9
III.3 Tabel yang lebar kolomnya dibuat tetap . . . . . . . . . . . . . . . 10
. . . . . . . . . . . . . . . . . . . . . . . 10
III.4 Tabel harga bahan tertier
III.5 Tabel panjang lintas halaman . . . . . . . . . . . . . . . . . . . . . 10

xv

xvi

DAFTAR ALGORITMA

III.1 Binary Search .

.

. . . . . . . . . . . . . . . . . . . . . . . . . . . 15

xvii

xviii

DAFTAR KODE PROGRAM

III.1 Iterative binary search in Python . . . . . . . . . . . . . . . . . . . 14
A.1 Binary search code . . . . . . . . . . . . . . . . . . . . . . . . . . 21

xix

xx

DAFTAR SINGKATAN

Singkatan Deskripsi

AI
CNN
GPU

Artificial Intelligence
Convolutional Neural Network
Graphics Processing Unit

Pemakaian
pertama kali

1
2
14

xxi

xxii

DAFTAR SIMBOL

Notasi

Deskripsi

Pemakaian
pertama kali

α

β

λ

θ
σ
µ
ϵ

∆
π
πt

∇ atau ∂
∑
∏
∫

argmax

∼
→

Koefisien bobot untuk loss function,
tingkat signifikansi statistik
Koefisien bobot untuk Binary
Cross-Entropy loss
Koefisien bobot untuk CTC loss,
parameter regularisasi
Parameter model neural network
Deviasi standar
Rata-rata (mean)
Token blank/kosong dalam CTC,
konstanta kecil untuk stabilitas
numerik
Delta (selisih/perubahan nilai)
Alignment path dalam CTC
Token pada timestep t dalam
alignment path
Operator gradien atau turunan parsial
Operator penjumlahan
Operator perkalian
Operator integral
Argumen yang memaksimalkan
fungsi
Terdistribusi menurut
Menuju atau konvergen ke

Fungsi loss (kerugian)
Total loss function

L
Ltotal
Ladversarial atau Ladv Adversarial loss
Lreconstruction
LL1
LL2
LCT C

Reconstruction loss
L1 loss (Mean Absolute Error)
L2 loss (Mean Squared Error)
CTC (Connectionist Temporal
Classification) loss
Perceptual loss

Lperceptual

xxiii

75

75

75

75
75
75
75

75
75
76

75
75
75
75
76

75
75

75
75
75
75
75
75
75

75

Lpixel
LBCE
LGAN
Lcycle

G
D
G(z)
D(x)

GA→B
GB→A
V (D, G)

x
y

z

E

pdata
pz
p(y|x)

pt(πt|x)

B

B−1

T

|x − G(y)|1

|x − G(y)|2

N × N

d
n
p

Pixel-wise loss
Binary Cross-Entropy loss
GAN loss
Cycle consistency loss

Generator dalam GAN
Discriminator dalam GAN
Output dari generator dengan input z
Output dari discriminator dengan
input x
Generator dari domain A ke B
Generator dari domain B ke A
Fungsi nilai (value function) dalam
GAN
Sampel data asli, input citra
Label atau ground truth, kondisi
dalam conditional GAN
Noise vector atau representasi laten

Ekspektasi atau nilai harapan
Distribusi data asli
Distribusi prior (noise)
Probabilitas bersyarat output y given
input x
Probabilitas token pada timestep t

Fungsi penciutan (collapse function)
dalam CTC
Fungsi invers penciutan dalam CTC
Jumlah timestep atau panjang
sequence
L1 distance antara ground truth dan
generated image
L2 distance antara ground truth dan
generated image
Ukuran patch dalam PatchGAN

Cohen’s d (effect size)
Jumlah sampel
p-value (nilai probabilitas statistik)

xxiv

75
75
75
75

75
75
75
75

75
75
75

75
75

75
75
75
75

75

75

75

75

75
75
75

r
R2

O(n)

O(n2)

Koefisien korelasi
Koefisien determinasi

Notasi Big-O untuk kompleksitas
linear
Notasi Big-O untuk kompleksitas
kuadratik

75

75

75

xxv

xxvi

BAB I

PENDAHULUAN

I.1 Latar Belakang

Tuliskanlah latar belakang dari pelaksanaan kerja praktik (KP) di perusahaan dan
substansi yang digeluti berkaitan dengan tujuan, misi, visi atau fungsi perusahaan.
Jelaskan pula alasan mengapa perusahaan tersebut dipilih sebagai tempat pelaksana-
an kerja praktik.

Untuk menuliskan paragraf berikutnya berikan jarak seperti contoh pada template
ini. Sebuah paragraf hendaknya mengandung satu pokok pikiran dan beberapa ka-
limat gagasan pendukung. Paragraf berikutnya dapat dituliskan di sini. Pastikan
setiap paragraf memiliki kesatuan ide yang jelas dan mendukung topik utama dari
latar belakang kerja praktik ini.

I.2 Tempat dan Waktu Pelaksanaan

Tuliskan nama perusahaan tempat pelaksanaan kerja praktik beserta alamat lengkap-
nya. Jelaskan juga periode pelaksanaan kerja praktik, termasuk tanggal mulai dan
tanggal selesai.

I.3 Ruang Lingkup Kerja Praktik

Tuliskan ruang lingkup kerja praktik yang dikerjakan di perusahaan, termasuk bi-
dang atau area kerja yang menjadi fokus utama selama pelaksanaan KP. Jelaskan
juga tugas-tugas atau proyek-proyek spesifik yang ditangani selama kerja praktik
berlangsung. Deskripsi pekerjaan yang lengkap dapat dijelaskan di Bab III.

I.4 Sistematika Penulisan

Tuliskan sistematika penulisan laporan kerja praktik ini. Jelaskan secara singkat
isi dari setiap bab yang ada dalam laporan ini, sehingga pembaca dapat memahami
struktur dan alur penyajian laporan kerja praktik secara keseluruhan. Misalnya:

• Bab I Pendahuluan: Berisi latar belakang, tempat dan waktu pelaksanaan, ru-

ang lingkup kerja praktik, dan sistematika penulisan laporan.

1

• Bab II Organisasi dan Lingkungan Kerja Praktik: Menjelaskan profil perusa-
haan, struktur organisasi, dan lingkungan kerja di perusahaan tempat pelaksa-
naan kerja praktik.

• Bab III Deskripsi Pekerjaan: Menguraikan tugas-tugas dan proyek yang di-

kerjakan selama kerja praktik.

• Bab IV Penutup: Menyajikan ringkasan hasil kerja praktik dan pengalaman

yang diperoleh.

• Lampiran: Berisi dokumen pendukung seperti foto, diagram, atau data lain

yang relevan dengan kerja praktik.

Pastikan setiap bab dijelaskan secara singkat namun jelas agar pembaca dapat me-
mahami isi laporan kerja praktik secara keseluruhan.

2

BAB II

ORGANISASI ATAU LINGKUNGAN KERJA PRAKTIK

II.1 Profil Perusahaan

Meskipun telah dibahas di dalam Bab I, profil perusahaan tempat pelaksanaan kerja
praktik perlu dijelaskan secara lebih rinci. Tuliskan profil singkat perusahaan tem-
pat pelaksanaan kerja praktik, termasuk sejarah singkat, bidang usaha, visi dan misi
perusahaan, serta produk atau layanan utama yang ditawarkan oleh perusahaan ter-
sebut. Deskripsikan juga posisi perusahaan dalam industri atau pasar yang relevan,
serta pencapaian atau penghargaan penting yang telah diraih oleh perusahaan. Infor-
masi ini dapat diperoleh dari situs web resmi perusahaan, brosur perusahaan, atau
sumber informasi lainnya yang terpercaya.

II.2 Struktur Organisasi

Perusahaan yang dibahas di Subbab II.1 memiliki struktur organisasi. Jelaskan struk-
tur organisasi perusahaan tempat pelaksanaan kerja praktik. Sertakan bagan struktur
organisasi yang menggambarkan hierarki dan hubungan antar departemen atau divi-
si dalam perusahaan. Deskripsikan juga peran dan tanggung jawab masing-masing
departemen atau divisi yang relevan dengan pelaksanaan kerja praktik. Jika me-
mungkinkan, jelaskan juga posisi penulis dalam struktur organisasi perusahaan se-
lama pelaksanaan kerja praktik.

II.3 Unit Kerja

Deskripsikan unit kerja atau departemen tempat penulis melaksanakan kerja praktik,
termasuk fungsi dan tugas utama unit kerja tersebut dalam perusahaan. Jelaskan
juga bagaimana unit kerja tersebut berkontribusi terhadap tujuan dan operasional
perusahaan secara keseluruhan. Jika ada, sertakan informasi tentang proyek atau
inisiatif khusus yang sedang dijalankan oleh unit kerja selama periode kerja praktik.

II.4 Lingkungan Kerja

Jelaskan lingkungan kerja di perusahaan tempat pelaksanaan kerja praktik, termasuk
budaya kerja, suasana kerja, dan interaksi antar karyawan. Deskripsikan juga fasi-

3

litas dan sumber daya yang tersedia bagi karyawan, seperti ruang kerja, peralatan,
dan teknologi yang digunakan dalam operasional sehari-hari. Jika relevan, jelaskan
juga tantangan atau peluang yang dihadapi dalam lingkungan kerja tersebut, serta
bagaimana penulis menyesuaikan diri dengan lingkungan kerja selama pelaksanaan
kerja praktik.

4

BAB III

JUDUL PEKERJAAN

Bab ini membahas tahapan dan dinamika pelaksanaan pekerjaan di tempat kerja
praktik. Ada beberapa jenis pekerjaan yang mungkin dilakukan oleh mahasiswa
pada saat KP, misalnya:

1. Pekerjaan penyelesaian suatu proyek atau pembuatan produk. Jenis pekerja-
an seperti ini biasanya diberikan oleh perusahaan. Proyek atau produk yang
dikerjakan dapat lebih dari satu macam. Untuk jenis pekerjaan seperti ini, ceri-
takan proses atau tahapan pekerjaan, kegiatan profesionalisme yang dilakuk-
an, kegiatan-kegiatan sampingan, masalah, tantangan, keputusan-keputusan
yang diambil, konflik, dan sebagainya selama proses penyelesaian proyek
atau produk.

2. Pekerjaan yang tidak tetap dan dapat berubah setiap hari atau setiap saat ter-
gantung kebutuhan saat itu. Laporkan kegiatan harian ini, termasuk tugas,
dinamika, masalah, dan solusi penyelesaian masalah harian tersebut. Bahkan,
jelaskan juga jika ada pekerjaan yang tidak berhubungan dengan bidang studi
sekalipun, seperti tugas administrasi, mengikuti rapat, hingga presentasi atau
studi.

3. Pekerjaan yang inisiasinya dari mahasiswa.Jelaskan semua proses pekerjaan

ini sejak inisiasi hingga penyelesaiannya, termasuk motivasi, masalah, keputusan-
keputusan profesional yang diambil, interaksi dengan pemangku kepentingan,
dan lain-lain.

4. Jenis pekerjaan lainnya yang relevan dengan konteks kerja praktik.

Dalam bab ini, jelaskan secara rinci mengenai pekerjaan yang dilakukan selama
kerja praktik. Mulailah dengan gambaran umum tentang jenis pekerjaan yang di-
lakukan, kemudian uraikan secara detail setiap tugas atau proyek yang dikerjakan.
Usahakan penjelasan disertai dengan ilustrasi atau foto agar pembaca memiliki gam-
baran tentang jenis pekerjaan yang dilakukan dan lingkungan kerjanya. Sampaikan
tindakan-tindakan profesional dan etika profesi yang dijalani saat KP. Pembagian
subbab dibebaskan, tidak kaku, tergantung kompleksitas penjelasan.

5

III.1 Penulisan referensi

Jika ada referensi yang digunakan dalam penulisan laporan ini, cantumkan referensi
tersebut dengan benar menggunakan biblatex sesuai dengan contoh penulisan ku-
tipan dan daftar pustaka yang telah disediakan dalam templat ini. Sebagai contoh,
pada paragraf berikut ini terdapat kutipan dari dua referensi yang berbeda (Laudon
& Laudon, 2020; Pressman, 2019). Ada dua format penulisan sitasi yang dapat digu-
nakan, yaitu format naratif dan format parentetik. Contoh penulisan kutipan dengan
format naratif adalah sebagai berikut:

Menurut Laudon dan Laudon (2020), sistem informasi adalah kombi-
nasi dari teknologi informasi dan aktivitas orang yang menggunakan
teknologi tersebut untuk mendukung operasi dan manajemen organisa-
si.

Contoh penulisan kutipan dengan format parentetik adalah sebagai berikut:

Sistem informasi merupakan kombinasi dari teknologi informasi dan
aktivitas orang yang menggunakan teknologi tersebut untuk mendukung
operasi dan manajemen organisasi (Laudon & Laudon, 2020).

III.2 Penulisan Gambar, Tabel, Rumus, dan Kode Program

Berikut adalah beberapa contoh penulisan gambar, tabel, rumus, dan kode program
yang sesuai dengan format penulisan tugas akhir.

III.2.1 Penulisan Gambar

Contoh gambar dapat dilihat pada Gambar III.1 dan Gambar III.2. Secara vertikal,
gambar biasanya diletakkan di bagian atas halaman (top) atau di bagian bawah ha-
laman (bottom). Gambar tidak harus diletakkan tepat di tempat gambar tersebut
disebutkan pertama kali dalam teks, tetapi dapat diletakkan di halaman berikutnya
jika tidak muat di halaman yang sama. Pada contoh ini, kedua gambar diletakkan di
bagian atas halaman menggunakan opsi [t] pada lingkungan figure, namun pada
halaman yang berbeda, meskipun disebutkan di halaman yang sama akibat ruang
yang terbatas.

Penyebutan judul gambar dalam teks menggunakan perintah ref, misalnya Gambar
ref{fig:jaringan}. Gunakan huruf kapital pada kata ”Gambar” saat menyebutk-
an gambar dalam teks.

Gambar, grafik, atau ilustrasi harus memiliki keterangan atau judul (caption) yang
menjelaskan isi gambar tersebut. Secara horisontal, gambar dan judulnya diposisik-

6

Gambar III.1 Contoh peletakan gambar di bagian atas halaman

an di tengah. Nomor gambar tidak diakhiri tanda baca. Judul gambar diletakkan di
bawah gambar dan ditulis dengan huruf kecil kecuali huruf pertama pada kalimat
judul. Kalimat judul yang panjang dapat ditulis dalam beberapa baris seperti pada
Gambar III.2.

Ukuran gambar yang ditampilkan dapat diatur dengan mengubah nilai width dalam
sintaks includegraphics. Gambar III.1 memiliki lebar 70% dari lebar teks, sedangk-
an Gambar III.2 memiliki lebar 90% dari lebar teks.

Pastikan gambar yang digunakan memiliki resolusi yang cukup tinggi agar tidak
pecah atau buram saat dicetak. Gambar umumnya tidak tajam dan tulisan tidak
jelas atau kabur jika gambar tersebut:

a. diperoleh dari hasil cropping pada suatu halaman buku atau situs web;
b. hasil pembesaran gambar yang gambar aslinya sebenarnya berukuran kecil;

atau

c. disimpan dalam resolusi kecil

Ketidakjelasan gambar ini dapat dilihat pada garis-garis diagram yang tidak tegas
dan tulisan-tulisan dalam gambar yang tampak kabur dan kurang jelas terbaca.

Untuk mendapatkan gambar yang tidak kabur (blur), langkah-langkah berikut dapat
digunakan:

(a) Hindari screenshot. Gambar yang didapat di suatu pustaka atau referensi se-
baiknya digambar ulang (tidak perlu sama persis), misalnya menggunakan
PowerPoint, Canva, Figma, draw.io, atau yang lainnya.

(b) Jika diagram atau ilustrasi digambar menggunakan draw.io, saat gambar di-

7

Gambar III.2 Contoh peletakan gambar dengan judul yang panjang sehingga ditulis

dalam beberapa baris

simpan ke format PNG atau JPG (export as), lakukan zoom ke minimal 300%
(the default value is 100%).

(c) Jika diagram digambar dengan menggunakan PowerPoint atau aplikasi yang
mengolah gambar vektor lainnya, gambar dapat langsung disimpan asalkan
resolusinya tinggi.

III.2.2 Penulisan Tabel

Format penulisan tabel hampir sama dengan format penulisan gambar. Bedanya ada-
lah judul tabel diletakkan di atas tabel, bukan di bawah tabel seperti pada gambar.
Ada tabel yang bisa dimuat dalam satu halaman (tabel pendek) dan ada tabel pan-
jang yang yang tidak muat dalam satu halaman. Kedua jenis tabel tersebut disusun
dengan cara yang berbeda. Jika tabel sangat panjang, gunakan paket longtable un-
tuk membuat tabel yang dapat terpotong ke halaman berikutnya. Namun, jika tabel
dapat dimuat dalam satu halaman, gunakan lingkungan table biasa, tidak menggu-
nakan longtable. Usahakan tabel dapat ditulis dalam satu halaman, tidak terpotong
ke halaman berikutnya, jika memungkinkan.

III.2.2.1 Penulisan Tabel Pendek

Contoh tabel pendek dapat dilihat pada Tabel III.1, III.2, dan III.3. Pada kedua
table ini, tabel dan judulnya diposisikan di tengah secara horisontal dan judul tabel
diletakkan di atas tabel. Secara vertikal, tabel sebaiknya diletakkan di bagian atas

8

Tabel III.1 Contoh tabel yang menggunakan tabularx untuk mengatur lebar
kolom secara fleksibel.
juga menggunakan
threeparttable untuk menambahkan catatan kaki pada tabel dan opsi
X agar lebar kolom fleksibel menyesuaikan lebar tabel.

Selain itu,

tabel

ini

No Nama
1
Buku
2 Komputer
Pensil
3

Satuan
Exemplar
Unit
Buah

Harga
25000
2500000
118900

1Tabel harga berdasarkan data tahun 2023.
2Sumber: https://www.example.com

Tabel III.2 Tabel yang menggunakan format standar | l | c | r |

Nama
Buku
Komputer
Pensil

Satuan
Exemplar
Unit
Buah

Harga
25000
2500000
118900

atau bawah halaman.

Penyebutan judul tabel dalam teks menggunakan perintah ref, misalnya Tabel III.1.
Gunakan huruf kapital pada kata ”Tabel” saat menyebutkan tabel dalam teks.

Tabel III.1 menggunakan paket tabularx untuk mengatur lebar kolom secara flek-
sibel. Selain itu, tabel ini juga menggunakan threeparttable untuk menambahkan
catatan kaki pada tabel dan opsi X agar lebar kolom fleksibel menyesuaikan lebar
tabel. Catatan kaki pada tabel ini menggunakan perintah tablenotes yang disedi-
akan oleh paket threeparttable. Catatan kaki pada tabel ini menggunakan perintah
\footnotemark dan \footnotetext untuk menambahkan catatan kaki pada tabel.

Tabel III.2 menggunakan format standar | l | c | r |. Tabel III.3 menggunakan
lebar kolom tetap (fixed width) menggunakan p{width}.

III.2.2.2 Mengimpor Tabel dari Berkas Eksternal

Untuk kerapian penulisan, tabel tidak harus ditulis di dokumen utama. Sebagai con-
toh, Tabel III.4 diimpor dari berkas eksternal table/tabel1.tex menggunakan
perintah input. Dengan demikian, jika tabel tersebut perlu diubah, cukup meng-
ubah pada berkas eksternal tersebut tanpa perlu mengubah pada berkas dokumen
utama ini.

III.2.2.3 Tabel yang Sangat Panjang

Jika tabel terlalu panjang sehingga tidak muat dalam satu halaman, gunakan paket
longtable untuk membuat tabel yang dapat terpotong ke halaman berikutnya, seperti

9

Tabel III.3 Tabel yang lebar kolomnya dibuat tetap

Nama
Buku
Komputer
Pensil

Satuan
Exemplar
Unit
Buah

Harga
25000
2500000
118900

Tabel III.4 Tabel harga bahan tertier

Nama
Buku
Komputer
Pensil
Pensil
Pensil
Pensil
Pensil

Satuan
Exemplar
Unit
Buah
Buah
Buah
Buah
Buah

Harga
25000
2500000
118900
118900
118900
118900
118900

pada Tabel III.5.

Tabel III.5 Tabel panjang lintas halaman

ID Value Description

1
2

3

4
5

6
7
8
9
10
11
12
13
14
15

125.5 This is the first entry in our table
234.7 Second entry with some descriptive

text

456.2 Third entry demonstrating the lo-

ngtable feature

789.1 Fourth entry in the dataset
321.8 Fifth entry with additional informa-

tion

654.3 Sixth entry continuing the pattern
987.6 Seventh entry in our long table
147.2 Eighth entry with more data
258.9 Ninth entry showing continuation
369.4 Tenth entry in the sequence
741.1 Eleventh entry
852.6 Twelfth entry
963.3 Thirteenth entry
159.8 Fourteenth entry
357.5 Fifteenth entry

Bersambung ke halaman berikutnya.

10

Tabel III.5 Tabel panjang lintas halaman (lanjutan)

ID Value Description

1
2

3

4
5

6
7
8
9
10
1
2

3

4
5

6
7
8
9
10
1
2

3

4
5

125.5 This is the first entry in our table
234.7 Second entry with some descriptive

text

456.2 Third entry demonstrating the lo-

ngtable feature

789.1 Fourth entry in the dataset
321.8 Fifth entry with additional informa-

tion

654.3 Sixth entry continuing the pattern
987.6 Seventh entry in our long table
147.2 Eighth entry with more data
258.9 Ninth entry showing continuation
369.4 Tenth entry in the sequence
125.5 This is the first entry in our table
234.7 Second entry with some descriptive

text

456.2 Third entry demonstrating the lo-

ngtable feature

789.1 Fourth entry in the dataset
321.8 Fifth entry with additional informa-

tion

654.3 Sixth entry continuing the pattern
987.6 Seventh entry in our long table
147.2 Eighth entry with more data
258.9 Ninth entry showing continuation
369.4 Tenth entry in the sequence
125.5 This is the first entry in our table
234.7 Second entry with some descriptive

text

456.2 Third entry demonstrating the lo-

ngtable feature

789.1 Fourth entry in the dataset
321.8 Fifth entry with additional informa-

tion

Bersambung ke halaman berikutnya.

11

Tabel III.5 Tabel panjang lintas halaman (lanjutan)

ID Value Description

6
7
8
9
10

654.3 Sixth entry continuing the pattern
987.6 Seventh entry in our long table
147.2 Eighth entry with more data
258.9 Ninth entry showing continuation
369.4 Tenth entry in the sequence

III.2.3 Penulisan Rumus atau Persamaan Matematika Menggunakan LATEX

dan Penomorannya

Contoh rumus matematika dapat ditulis seperti pada Persamaan III.1 di bawah ini.
Penomoran persamaan diletakkan di sebelah kanan, dan rumus ditulis dalam mode
display math.

E = mc2

(III.1)

Contoh lain penulisan rumus matematika yang lebih kompleks dapat ditulis seperti
pada Persamaan III.3.

f ′(x) =

f (x) = ax2 + bx + c
d
dx
= 2ax + b

(ax2 + bx + c)

(III.2)

(III.3)

Jika rumus terlalu panjang untuk ditulis dalam satu baris, gunakan lingkungan mult-
line seperti pada Persamaan III.4 di bawah ini.

y = a0 + a1x + a2x2 + a3x3 + a4x4 + a5x5 + a6x6 + a7x7

+ a8x8 + a9x9 + a10x10

(III.4)

Jika ada penurunan rumus yang terdiri dari beberapa baris, namun tidak memerlukan
penomoran pada setiap baris, gunakan lingkungan align*, misalnya:

12

S =

n∑

i=1

i2

= 12 + 22 + 32 + · · · + n2
n(n + 1)(2n + 1)
6

=

Contoh lainnya adalah rumus untuk mencari nilai rata-rata fungsi f (x) pada interval
[p, q]:

¯f =

=

=

=

∫

q

q

p

∫

1
q − p
1
q − p
1
q − p
a(q3 − p3)
3(q − p)

p
a
3

[

f (x) dx

(ax2 + bx + c) dx

x3 +

]

q

p

x2 + cx

b
2
b(q2 − p2)
2(q − p)

+

+ c

III.2.4 Penulisan Kode Program, Script atau Pseudocode

Contoh penulisan kode program, script, atau pseudocode dapat dilihat seperti pada
listing III.1. Gunakan paket listings untuk menulis source code dalam bahasa pem-
rograman tertentu. Kode seperti ini disebut dengan istilah listing. Kode program,
script, atau pseudocode yang relatif pendek dapat ditulis di dalam dokumen utama.
Namun, jika kode programnya sangat panjang, sebaiknya ditulis di berkas terpisah
dan diletakkan di lampiran.

III.2.5 Penulisan Algoritma

Contoh penulisan algoritma dapat dilihat pada Algoritma III.1. Ada beberapa paket
yang dapat digunakan untuk menulis algoritma, misalnya algorithm2e, algorithmic,
dan algpseudocode. Pada contoh ini digunakan paket algorithmic untuk menulis al-
goritma. Setiap paket memiliki sintaks yang berbeda-beda. Oleh karena itu, pelajari
dokumentasi paket yang digunakan untuk menulis algoritma.

13

Kode Program III.1 Iterative binary search in Python

1 def binary_search (arr , target ):

2

3

4

5

6

7

8

9

10

11

12

13

14

15

16

17

18

19

20

21

22

23

24

25

"""
Performs binary search on a sorted array .

Args:

arr: A sorted list of elements
target : The element to search for

Returns :

Index of target if found , -1 otherwise

"""
left = 0
right = len(arr) - 1

while left <= right:

mid = (left + right) // 2

if arr[mid] == target :

return mid

elif arr[mid] < target :
left = mid + 1

else:

right = mid - 1

return -1

14

mid ← ⌊(low + high)/2⌋
if A[mid] = x then
return mid

Algoritma III.1 Binary Search
Require: Sorted array A[1..n], target value x
Ensure: Index of x in A or −1 if not found
1: low ← 1
2: high ← n
3: while low ≤ high do
4:
5:
6:
7:
8:
9:
10:
end if
11:
12: end while
13: return −1

else if A[mid] < x then
low ← mid + 1

high ← mid − 1

else

15

16

BAB IV

PENUTUP

IV.1 Rangkuman Pelaksanaan Pekerjaan

Bagian ini menjelaskan rangkuman proses pelaksanaan pekerjaan yang telah dila-
kukan.

IV.2 Rangkuman Hasil Pekerjaan

Tuliskan rangkuman semua hasil pekerjaan, baik yang sudah maupun yang belum
diselesaikan. Sampaikan juga hasil pengembangan keprofesian, peningkatan kom-
petensi, atau keahlian yang diperoleh.

IV.3 Evaluasi Diri

Tuliskan secara jujur kesan, penilaian penerapan profesionalisme dan etika profesi
dalam pekerjaan, refleksi keberhasilan dan kegagalan, introspeksi diri, dan hal-hal
yang dapat diperbaiki pada diri Anda pada saat pelaksanaan kerja praktik untuk per-
baikan ke depan. Evaluasi diri ini ditulis dalam bentuk pernyataan-pernyataan yang
positif dan tidak subyektif berdasarkan hasil penilaian pada kinerja dan kemampuan
diri sendiri.

IV.4 Saran

Berikan saran-saran yang konstruktif untuk perusahaan tempat pelaksanaan kerja
praktik, baik yang berkaitan dengan proses pelaksanaan pekerjaan maupun hal-hal
lain yang relevan berdasarkan pengalaman selama pelaksanaan kerja praktik.

IV.5 Ucapan Terima Kasih

Sampaikan ucapakan terima kasih kepada pihak-pihak yang relevan dalam pelaksa-
naan kerja praktik.

17

18

DAFTAR PUSTAKA

Laudon, K. C., & Laudon, J. P. (2020). Sistem informasi manajemen. Pearson Edu-

cation.

Pressman, R. S. (2019). Rekayasa perangkat lunak: Pendekatan praktisi. McGraw-

Hill Education.

19

20

LAMPIRAN A

SOURCE CODE

A.1 Perangkat Lunak untuk Akuisisi Data dari Sensor Ultrasonik

1 % -- Example of pseudocode and source code listing --
2 % -- Gunakan minipage agar listing tidak terpotong ke halaman

berikutnya --

3

4

5

6 \begin{ minipage }{\ textwidth }
7 \begin{ lstlisting }[ caption ={ Iterative binary search in Python },

label ={ lst: binary_iter }, frame=single , captionpos =t, language =
Python ]

8 def binary_search (arr , target ):

9

10

11

12

13

14

15

16

17

18

19

20

21

22

23

24

25

26

27

28

29

30

"""
Performs binary search on a sorted array .

Args:

arr: A sorted list of elements
target : The element to search for

Returns :

Index of target if found , -1 otherwise

"""
left = 0
right = len(arr) - 1

while left <= right:

mid = (left + right) // 2

if arr[mid] == target :

return mid

elif arr[mid] < target :
left = mid + 1

else:

right = mid - 1

21

return -1

31

32

33

34

35 \end{ lstlisting }
36 \end{ minipage }

Kode Program A.1 Binary search code

A.2 Perangkat Lunak untuk Pengolahan Data Akuisisi dan Visualisasi Hasil

Pengukuran Jarak

asdjfkjashdkjfas

22

LAMPIRAN B

HASIL SURVEI LAPANGAN

B.1 Foto Survei Lokasi 1

Teks survei lokasi 1.

B.2 Foto Survei Lokasi 2

Teks survei lokasi 2.

B.3 Transkrip Wawancara dengan Narasumber

Teks transkrip wawancara.

23

24


