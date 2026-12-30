<!-- title: Optimasi Penarikan Thumbnail Android: Dari Error Syntax ke Parallel Export -->
<!-- excerpt: Belajar cara mengatasi IllegalArgumentException pada MediaStore Android dan mempercepat penarikan thumbnail menggunakan xargs parallel di device shell. -->
<!-- image: https://raw.githubusercontent.com/Daffathan-Labs/Articles/main/articles/optimizing-android-media-extraction/hero.jpg -->
<!-- date: 2026-12-28 -->
<!-- posting_date: 2026-12-28 -->
<!-- tags: Android, ADB, MediaStore, xargs, Performance -->

# Optimasi Penarikan Thumbnail Android: Dari Error Syntax ke Parallel Export

<img width="800" alt="Optimasi Penarikan Thumbnail Android: Dari Error Syntax ke Parallel Export" src="https://raw.githubusercontent.com/Daffathan-Labs/Articles/main/articles/optimizing-android-media-extraction/hero.jpg" />

Aku sempat mengalami kendala waktu mencoba mengambil metadata video dari Android menggunakan ADB *content query*. Rencananya sederhana: aku ingin mengambil thumbnail video dari MediaStore, tapi ternyata kenyataannya tidak semulus itu.

Awalnya, aku mencoba melakukan *query* ke *provider* MediaStore untuk mendapatkan data video. Tapi, bukannya dapat daftar video, aku malah kena `IllegalArgumentException`. Masalahnya ada di bagian `WHERE clause` yang aku gunakan; ada kesalahan format token yang bikin *provider*-nya bingung. Efeknya fatal, aku malah mendapatkan ID yang kosong. Karena ID-nya kosong, saat aku mencoba membaca thumbnail-nya, hasilnya bukan file gambar JPEG, melainkan file teks ASCII yang isinya tidak berguna.

## Masalah Syntax dan Thumbnail "Palsu"

Kalian mungkin bertanya, kenapa hal sepele seperti format token bisa bikin error `IllegalArgumentException`? Jadi, MediaStore di Android itu bekerja seperti database yang punya aturan ketat soal bagaimana kita meminta data. Kalau kita mengirimkan *query* dengan *syntax* yang tidak sesuai dengan apa yang diharapkan oleh *provider*-nya, sistem tidak akan mencoba "menebak" maksud kita, tapi langsung melempar *exception*.

Dalam kasusku, token di `WHERE clause` itu tidak ter-*parse* dengan benar. Karena *query*-nya gagal tapi tidak langsung menghentikan proses secara total, aku malah mendapatkan hasil yang tidak valid. Inilah kenapa thumbnail yang aku tarik isinya cuma teks ASCII—karena sistem mencoba membaca URI yang tidak ada ID-nya.

Untuk membereskannya, aku mencoba pendekatan yang lebih simpel. Aku hapus filter `WHERE` yang bermasalah itu. Hasilnya? Berhasil. Aku bisa menarik 294 *record* video dari MediaStore tanpa ada error. Setelah ID-nya benar, aku tes lagi menggunakan `adb exec-out content read` pada URI thumbnail video tersebut, dan akhirnya aku mendapatkan file JPEG yang valid dengan resolusi 304x540.

## Drama xargs di Android Shell

Setelah masalah *query* selesai, aku menghadapi masalah baru: kecepatan. Aku punya sebuah script Python yang tugasnya menarik thumbnail satu per satu secara *sequential* (berurutan). Masalahnya, proses ini lambat sekali. Aku tidak mau menunggu selamanya hanya untuk mengambil beberapa ratus gambar.

Ideku adalah memindahkan proses ekstraksi thumbnail-nya langsung ke dalam *shell* Android. Aku berpikir, "Kenapa tidak pakai `xargs` saja supaya bisa jalan paralel?"

Aku mencoba menjalankan `xargs` dengan *flag* `-I` untuk mempassing argumen. Tapi ternyata, Android tidak menggunakan GNU `xargs` yang lengkap, melainkan menggunakan `toybox`. Di lingkungan `toybox` ini, aku mendapatkan error `Unknown option 'I{}'`. Ternyata, implementasi `xargs` di Android jauh lebih terbatas daripada yang ada di Linux desktop yang biasa kita pakai.

Aku tidak menyerah dan mencoba mencari pola penggunaan `xargs` yang didukung oleh `toybox`. Setelah eksperimen, aku menemukan bahwa aku bisa menggunakan kombinasi `-n 2` (untuk menentukan jumlah argumen per *command*) dan `-P 8` (untuk menjalankan 8 proses secara paralel).

Hasilnya sangat signifikan. Aku mencoba mengekspor beberapa thumbnail secara paralel di *shell* Android, dan prosesnya selesai dalam waktu 1.36 detik saja. Ini jauh lebih cepat daripada harus memanggil perintah ADB satu per satu dari komputer.

## Workflow Baru: Ekstraksi Paralel dan Bulk Pull

Setelah menemukan cara menjalankan `xargs` yang benar di *device*, aku memutuskan untuk merombak total cara kerja script Python-ku. Aku tidak mau lagi melakukan *loop* `content read` satu per satu dari Python karena *overhead* komunikasi ADB itu sangat mahal dan bikin lambat.

Berikut adalah langkah-langkah perubahan yang aku lakukan pada script-nya:

1.  **Batching Task List**: Alih-alih menjalankan *command* satu per satu, script sekarang membuat daftar semua thumbnail yang belum ditarik dan menyimpannya ke dalam satu file teks.
2.  **Push ke Device**: File daftar tugas tersebut dikirim ke Android menggunakan `adb push`.
3.  **Parallel Execution**: Aku menjalankan `xargs -P 8 -n 2` langsung di *shell* Android. Perintah ini membaca file daftar tugas tadi dan mengekstrak semua thumbnail secara simultan ke dalam sebuah folder di `/sdcard/Download/`.
4.  **Bulk Pull**: Setelah semua thumbnail selesai dibuat di dalam *device*, aku hanya perlu menjalankan satu kali perintah `adb pull` untuk mengambil seluruh folder tersebut kembali ke komputer dalam satu kali transfer besar.
5.  **Validation**: Terakhir, aku menambahkan pengecekan untuk memastikan file yang ditarik benar-benar file JPEG dengan memeriksa "magic bytes"-nya. Kalau ada file yang tidak valid, langsung dihapus.

Sebagai gambaran, perbandingannya seperti ini:

```bash
# Cara lama (Sangat Lambat)
# Python loop:
# adb shell content read --output /tmp/1.jpg content://media/external/video/media/1/thumbnail
# adb pull /tmp/1.jpg .
# (ulangi untuk 294 file)

# Cara baru (Sangat Cepat)
# 1. adb push task_list.txt /sdcard/task_list.txt
# 2. adb shell "xargs -P 8 -n 2 < /sdcard/task_list.txt"
# 3. adb pull /sdcard/Download/.catth .
```

## Apa yang Harus Dicek Lebih Dulu Lain Kali?

Kejadian ini memberiku beberapa pelajaran penting yang bisa kalian terapkan kalau sedang mengerjakan hal serupa. Kalau kalian mengalami masalah saat berinteraksi dengan *device* Android lewat ADB, coba cek hal-hal ini dulu:

Pertama, jangan berasumsi bahwa *syntax query* yang bekerja di satu tempat akan bekerja di MediaStore. Kalau kena `IllegalArgumentException`, kemungkinan besar ada masalah pada *formatting* token di `WHERE clause`. Coba sederhanakan *query*-nya dulu sampai berhasil, baru tambahkan filter satu per satu.

Kedua, ingat bahwa *shell* di Android (`toybox`/`busybox`) itu minimalis. Jangan langsung pakai *flag-flag* canggih seperti `-I` di `xargs` tanpa mengecek dokumentasi atau mengetesnya langsung di *shell device*. Selalu tes *command shell* kecil-kecilan sebelum memasukkannya ke dalam script otomatisasi.

Terakhir, kalau kalian harus memindahkan banyak file kecil, hindari melakukan *loop* `adb pull` atau `adb shell` berkali-kali. Komunikasi antara PC dan *device* itu lambat. Strategi terbaik adalah melakukan semua pemrosesan di dalam *device*, kumpulkan hasilnya di satu folder, baru tarik folder tersebut dalam satu kali operasi *bulk pull*.
