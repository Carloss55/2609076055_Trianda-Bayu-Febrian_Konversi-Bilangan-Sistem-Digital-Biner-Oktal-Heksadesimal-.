# 2609076055_Trianda-Bayu-Febrian_Konversi-Bilangan-Sistem-Digital-Biner-Oktal-Heksadesimal-.
Project UTS Algoritma Pemrograman (Java): konversi bilangan biner, oktal, dan heksadesimal berbasis menu, dengan validasi input dan cek paritas. Teknik Elektro, Universitas Mulawarman.

Studi kasus

Perkembangan teknologi digital membuat penggunaan sistem bilangan seperti desimal, biner, oktal, dan heksadesimal semakin penting, terutama dalam bidang Teknik Elektro dan komputer. Dalam kegiatan sehari-hari, bilangan desimal lebih sering digunakan oleh manusia, sedangkan komputer menggunakan sistem bilangan biner untuk mengolah data. Perbedaan sistem bilangan tersebut terkadang membuat proses perhitungan dan pemahaman data menjadi lebih sulit jika dilakukan secara manual.

Berdasarkan permasalahan tersebut, dibuat sebuah program Java yang dapat membantu proses konversi bilangan secara lebih mudah dan cepat. Program ini memiliki beberapa fitur, yaitu mengubah bilangan desimal ke biner, oktal, dan heksadesimal, mengubah biner dan heksadesimal ke desimal, melakukan konversi ke basis pilihan, serta mengecek paritas bilangan. Dengan adanya program ini, pengguna dapat memahami proses konversi sistem bilangan sekaligus mengurangi kesalahan dalam perhitungan manual.

Latar Belakang

Sistem bilangan merupakan salah satu materi dasar yang penting dalam bidang Teknik Elektro, terutama dalam memahami cara kerja komputer dan perangkat digital. Terdapat beberapa jenis sistem bilangan yang sering digunakan, seperti desimal, biner, oktal, dan heksadesimal. Setiap sistem bilangan memiliki basis yang berbeda sehingga diperlukan pemahaman mengenai cara mengubah suatu bilangan dari satu basis ke basis lainnya. Jika dilakukan secara manual, proses konversi membutuhkan ketelitian dan dapat memakan waktu, terutama ketika jumlah bilangan yang dihitung cukup banyak.

Seiring dengan perkembangan teknologi, pemanfaatan bahasa pemrograman dapat membantu menyelesaikan permasalahan tersebut. Salah satunya dengan menggunakan bahasa Java untuk membuat program konversi sistem bilangan. Program ini dirancang untuk melakukan konversi bilangan, menampilkan langkah perhitungan, serta melakukan pengecekan paritas. Melalui pembuatan program ini, diharapkan proses konversi bilangan menjadi lebih mudah dan dapat meningkatkan pemahaman mengenai penerapan algoritma pemrograman dalam bidang Teknik Elektro.

Flowchart




<img width="1000" height="1089" alt="image" src="https://github.com/user-attachments/assets/56343fd4-cbdb-4edd-a235-d43670ede859" />



Algoritma

1. Mulai.

2.Inisialisasi Scanner untuk membaca input dari pengguna.

3. Tentukan konstanta batas bilangan maksimum 65535, jumlah data maksimum 10, dan daftar digit heksadesimal.

4. Tampilkan menu utama yang terdiri dari 7 pilihan.

5. Masukkan pilihan menu.

6. Periksa pilihan menggunakan percabangan switch.

7. Jika memilih menu 1:

   a. Masukkan bilangan desimal.

   b. Periksa apakah bilangan berada pada rentang 0–65535.

   c. Konversikan bilangan ke basis 2, 8, dan 16 menggunakan pembagian berulang.

   d. Tampilkan langkah perhitungan dan hasil konversi.

   e. Tampilkan jumlah bit dan ukuran byte.

8. Jika memilih menu 2:

   a. Masukkan bilangan biner dengan panjang maksimal 16 digit.

   b. Periksa apakah input hanya terdiri dari angka 0 dan 1.

   c. Konversikan biner ke desimal menggunakan perhitungan bobot pangkat 2.

   d. Tampilkan hasil konversi.

9. Jika memilih menu 3:

   a. Masukkan bilangan heksadesimal dengan maksimal 4 karakter.

   b.  Periksa apakah karakter terdiri dari 0–9 dan A–F.

   c.  Konversikan heksadesimal ke desimal menggunakan perhitungan bobot pangkat 16.

   d.  Tampilkan hasil konversi.

10. Jika memilih menu 4:

    a. Masukkan basis tujuan antara 2–16.

    b. Masukkan jumlah bilangan antara 1–10.

    c. Masukkan setiap bilangan desimal.

    d. Konversikan setiap bilangan ke basis yang dipilih.

    e. Tampilkan hasil konversi.

11. Jika memilih menu 5:

    a. Masukkan bilangan desimal.

    b. Konversikan bilangan ke biner.

    c. Hitung jumlah bit 1.

    d. Tentukan paritas berdasarkan jumlah bit 1, yaitu genap atau ganjil.

    e. Tampilkan hasilnya.

12. Jika memilih menu 6, tampilkan informasi program.

13. Jika memilih menu 7, tampilkan pesan program selesai.

14. Jika pilihan tidak sesuai, tampilkan pesan kesalahan.

15. Jika pilihan bukan 7, tekan Enter untuk kembali ke menu utama.

16. Ulangi proses menu sampai pengguna memilih menu 7.

17. Selesai.

