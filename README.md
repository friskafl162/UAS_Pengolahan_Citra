# UAS_Pengolahan_Citra

## Latar Belakang
karena penyakit pada tanaman sering kali sulit dikenali secara cepat oleh masyarakat. Jika penyakit terlambat diketahui, maka kualitas dan hasil panen dapat menurun. Oleh karena itu, dibuatlah sistem yang dapat membantu mendeteksi penyakit pada daun tanaman secara otomatis melalui gambar daun.

## Tujuan
Tujuan dari proyek ini adalah untuk mengimplementasikan konsep pengolahan citra digital dan deep learning ke dalam sebuah aplikasi yang dapat digunakan untuk mengenali penyakit pada daun tanaman.

## Alur Kerja
Alur kerja sistem yang saya buat dimulai dari pengguna mengunggah gambar daun melalui aplikasi. Setelah gambar diunggah, sistem melakukan tahap preprocessing dengan mengubah ukuran gambar menjadi 128 × 128 piksel agar sesuai dengan ukuran input yang dibutuhkan oleh model.

Selanjutnya, gambar diproses oleh model Convolutional Neural Network atau CNN yang telah dilatih sebelumnya menggunakan dataset Plant Disease. Dataset ini terdiri dari sekitar 87 ribu gambar daun sehat dan daun yang terinfeksi penyakit, serta terbagi ke dalam 38 kelas.

Setelah proses klasifikasi selesai, sistem akan menampilkan hasil prediksi berupa nama penyakit yang terdeteksi pada daun.

Untuk antarmuka atau GUI, saya menggunakan framework Streamlit. Pada halaman utama terdapat menu Home, About, dan Disease Recognition. Pengguna dapat mengunggah gambar, melakukan prediksi, dan melihat hasil deteksi secara langsung.

## Fitur Tambahan
Sebagai pengembangan dari aplikasi, saya juga menambahkan beberapa fitur tambahan, yaitu:

1. Perbaikan tampilan GUI agar lebih rapi dan nyaman digunakan.
2. Penambahan ikon dan tampilan halaman yang lebih interaktif.
3. Penambahan informasi tingkat keyakinan atau confidence dari model terhadap hasil prediksi.

## Demonstrasi
Berdasarkan pengujian yang telah dilakukan, sistem dapat mengidentifikasi berbagai jenis penyakit pada daun tanaman secara otomatis. Namun, hasil prediksi masih dipengaruhi oleh kualitas gambar, pencahayaan, dan kesesuaian gambar dengan data yang digunakan saat pelatihan model.

## Kesimpulan
Kesimpulannya, proyek ini berhasil mengimplementasikan teknologi pengolahan citra digital dan deep learning untuk mendeteksi penyakit pada daun tanaman melalui gambar yang diunggah pengguna.

## Pengembangan Lanjutan
Untuk pengembangan ke depannya, sistem dapat ditingkatkan dengan menambahkan jumlah dataset, meningkatkan akurasi model, serta menambahkan fitur informasi mengenai penyebab dan penanganan penyakit tanaman.
