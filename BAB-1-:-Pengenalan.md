## DAFTAR ISI

* [Pengenalan Bahasa C](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-:-Pengenalan#pengenalan-bahasa-c)
    * [Program "Hello, Barunmasters!"](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#program-hello-barunmasters)
    * [Struktur Program](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#struktur-program)
      * [Header File](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#header-file)
      * [Fungsi `main()`](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#fungsi-main)
      * [Statement](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#statement)
* Variabel
    * Pengenalan Variabel
    * Deklarasi dan Definisi Variabel
    * Pengisian Nilai Variabel
    * Inisialisasi Variabel
    * Mendefinisikan Variabel Konstan
    * Menggunakan #define
* Tipe Data Dasar
    * Tipe Bilangan Bulat (integer)
    * Tipe Bilangan Real (floating)
    * Tipe Karakter
* Input dan Output Dasar
    * Output Dasar
       * Fungsi `cout`
    * Input Dasar
       * Fungsi `cin`
* Operator
    * Operator Assignment
    * Operator Aritmatika
    * Operator Incerement dan Decrement
    * Operator Relasional
    * Operator Logika
    * Operator Gabungan

# Pengenalan Bahasa C++

## Program "Hello, Barunmasters!"

Mari kita membuat program sederhana bahasa C++, yaitu program yang dapat menampilkan tulisan "Hello, Barunmasters!" pada layar. Berikut adalah kode program tersebut.

```c
#include <iostream>
using namespace std;

int main() {
  cout << "Hello Barunmasters!";
  return 0;
}
```

Coba salin kode di atas kemudian compile dan jalankan. Maka akan mengeluarkan output sebagai berikut.

```
Hello, Barunmasters! 
```

## Struktur Program
Untuk menjelaskan cara kerja program di atas, mari kita pisahkan bagian-bagian kode satu per satu.

### Header File
Baris 1: `#include <iostream>` adalah pustaka file header yang memungkinkan kita bekerja dengan objek input dan output, seperti `cout` (digunakan pada baris 5). File header menambahkan fungsionalitas pada program C++.

Baris 2: menggunakan `namespace std` berarti kita bisa menggunakan nama untuk objek dan variabel dari pustaka standar.

### Fungsi `main()`
Fungsi `main()` pada kode tersebut ditunjukkan pada baris 4 sampai 7

```c
int main() {
  cout << "Hello Barunmasters!";
  return 0;
}
```
Dalam bahasa C++, fungsi `main()` adalah fungsi utama. Hal ini dikarenakan eksekusi kode akan dimulai dari awal fungsi `main()`

* Baris 4 menunjukkan nama dari fungsi dan tipe return dari fungsi tersebut. int merupakan tipe return dari fungsi yang bernama `main()`. Kemudian terdapat tanda `{` yang menandakan awal pembuka dari fungsi `main()`.
* Baris 5-6 merupakan tubuh dari fungsi `main()`.
* Baris 7 terdapat tanda `}` yang menandakan akhir dari fungsi `main()`. Pada dasarnya, tubuh dari sebuah fungsi berada di antara tanda `{ }`.

### Statement
Di dalam fungsi `main()`, terdapat dua statement yang ditunjukkan pada baris 5 dan 6. Sebagian besar statement diakhiri oleh tanda titik-koma (`;`).

```c
cout << "Hello Barunmasters!";
return 0;
```

Statement pada baris 5 : `cout` (dibaca “see-out”) adalah sebuah objek yang digunakan bersama dengan operator penyisipan (`<<`) untuk menampilkan/mencetak teks. Dalam contoh kita, ini akan mengeluarkan “Hello Barunmasers!”.

Statement pada baris 6 : `return 0` ; untuk mengakhiri program.

