# Review-M11-RiniLaraswati
Klasifikasi Citra Skala Besar Menggunakan Deep Residual Learning (ResNet)

1. Deskripsi Permasalahan

Dalam tugas pengenalan citra (image recognition), peningkatan kedalaman lapisan (layer) pada jaringan saraf tiruan konvolusional (Convolutional Neural Network / CNN) terbukti sangat krusial untuk mengekstraksi fitur visual yang kompleks. Namun, arsitektur jaringan yang terlalu dalam mengalami masalah degradasi (degradation problem): ketika kedalaman jaringan terus ditambah, akurasi justru mengalami saturasi lalu menurun drastis. Fenomena ini bukan disebabkan oleh overfitting, melainkan karena kesulitan optimasi yang membuat jaringan sulit memetakan fungsi identitas dasar serta rentan terhadap vanishing/exploding gradients selama proses backpropagation.

2. Ringkasan Metode ML/DL

Untuk mengatasi masalah degradasi tersebut, digunakan pendekatan Deep Residual Learning (ResNet) berbasis Deep Learning. Alih-alih memaksa tumpukan lapisan non-linear untuk langsung mempelajari pemetaan fungsi target \(H(x)\), arsitektur ini memformulasi ulang lapisan tersebut agar mempelajari fungsi residual \(F(x) = H(x) - x\), sehingga fungsi aslinya menjadi \(H(x) = F(x) + x\).

Mekanisme ini diimplementasikan melalui Shortcut Connections (Skip Connections) yang melompati satu atau lebih lapisan dan melakukan penjumlahan identitas secara langsung (element-wise addition) tanpa menambah parameter ekstra maupun kompleksitas komputasi.

3. Alur Proses

Pra-pemrosesan (Preprocessing):

Mengubah ukuran (resizing) sisi terpendek citra secara acak pada rentang piksel tertentu (scale augmentation) dan melakukan pemotongan acak (random crop) menjadi ukuran standar \(224 \times 224\) piksel.

Melakukan pembalikan citra secara horizontal (random horizontal flip) dan pengurangan nilai rata-rata piksel per kanal (per-pixel mean subtraction).

Menerapkan augmentasi warna standar (color augmentation) untuk memperkaya variasi data latih.

Pemodelan (Modeling):

Membangun arsitektur jaringan residual (seperti ResNet-50, ResNet-101, atau ResNet-152) yang tersusun atas residual blocks dengan desain bottleneck (konvolusi \(1\times1\), \(3\times3\), dan \(1\times1\)).

Menerapkan Batch Normalization (BN) tepat setelah setiap operasi konvolusi dan sebelum fungsi aktivasi ReLU untuk menjaga stabilitas distribusi aktivasi.

Menggunakan Global Average Pooling di akhir jaringan sebelum lapisan fully-connected 1000-kelas dengan aktivasi softmax, serta melatih model menggunakan Stochastic Gradient Descent (SGD) dengan momentum dan peluruhan laju pembelajaran (learning rate decay).

Evaluasi (Evaluation):

Mengukur performa klasifikasi pada dataset validasi/uji menggunakan metrik Top-1 Error Rate dan Top-5 Error Rate dengan teknik 10-crop testing maupun evaluasi multi-skala.

Membandingkan kurva training error antara jaringan konvensional (plain network) dan jaringan residual (ResNet) pada kedalaman lapisan yang sama untuk memverifikasi hilangnya masalah degradasi.

4. Kelebihan dan Keterbatasan

Kelebihan:

Kemudahan Optimasi: Shortcut connections menyediakan jalur aliran gradien yang langsung dan mulus selama backpropagation, sehingga jaringan dengan kedalaman hingga ratusan lapisan tetap mudah dilatih.

Efisiensi Komputasi: Meskipun memiliki kedalaman hingga 152 lapisan (\(8\times\) lebih dalam dari arsitektur VGG), ResNet memiliki kompleksitas komputasi (FLOPs) yang lebih rendah dan akurasi yang jauh lebih tinggi.

Generalisasi Tinggi: Representasi fitur yang dihasilkan sangat kuat dan efektif dijadikan backbone untuk tugas visi komputer lainnya seperti deteksi objek dan segmentasi semantik.

Keterbatasan:

Kebutuhan Komputasi Pelatihan: Melatih varian terdalam (seperti ResNet-152) dari awal (from scratch) tetap membutuhkan perangkat keras GPU berkapasitas besar dan waktu pelatihan yang panjang pada dataset berskala jutaan gambar.

Redundansi Lapisan: Pada kedalaman ekstrem (misalnya di atas 1.000 lapisan), peningkatan akurasi mulai melambat dan model cenderung lebih rentan mengalami overfitting jika tidak diimbangi dengan teknik regularisasi yang tepat.

5. Insight yang Diperoleh

Menambah kedalaman jaringan saraf tiruan tidak otomatis meningkatkan performa apabila arsitektur tidak dirancang untuk memudahkan aliran gradien; formulasi fungsi residual terbukti jauh lebih mudah dioptimasi daripada pemetaan langsung.

Skip connection tidak hanya berfungsi mencegah vanishing gradient, tetapi juga membuat jaringan berperilaku layaknya ensemble dari banyak sub-jaringan dengan kedalaman yang bervariasi, sehingga meningkatkan ketahanan (robustness) prediksi model.

6. Sumber Acuan

Judul Paper: Deep Residual Learning for Image Recognition (Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun - CVPR 2016)

DOI / Link Paper: 10.1109/CVPR.2016.90 | https://arxiv.org/abs/1512.03385

Link Repositori Acuan: https://github.com/KaimingHe/deep-residual-networks
