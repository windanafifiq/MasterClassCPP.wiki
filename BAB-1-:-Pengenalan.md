# DAFTAR ISI

* [Pengenalan Bahasa C](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-:-Pengenalan#pengenalan-bahasa-c)
    * [Program "Hello, Barunmasters!"](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#program-hello-barunmasters)
    * [Struktur Program](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#struktur-program)
      * [Header File](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#header-file)
      * [Fungsi `main()`](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#fungsi-main)
      * [Statement](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#statement)
* [Variabel dan Konstanta](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#variabel)
    * [Pengenalan Variabel](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-:-Pengenalan#pengenalan-variabel)
    * [Deklarasi dan Definisi Variabel](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-:-Pengenalan#deklarasi-dan-definisi-variabel)
    * [Pengisian Nilai Variabel](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-:-Pengenalan#pengisian-nilai-variabel)
    * [Mendefinisikan Variabel Konstan](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-:-Pengenalan#mendefinisikan-variabel-konstan)
    * [Menggunakan #define](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-:-Pengenalan#menggunakan-define)
* [Tipe Data Dasar](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#tipe-data-dasar)
* [Input dan Output Dasar](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#input-dan-output-dasar)
    * [Output Dasar](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#output-dasar)
    * [Input Dasar](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#input-dasar)
* [Operator](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#operator)
    * [Operator Aritmatika](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#operator-aritmatika)
    * [Operator Assignment](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#operator-assignment)
    * [Operator Perbandingan](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan#operator-perbandingan)
    * [Operator Logika](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-1-%3A-Pengenalan/_edit#operator-logika)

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
<br><br>
**Funfact dikit, kalian bisa loh menulis kode tanpa harus menggunakan `using namespace std`, berikut kodenya :** 

```c
#include <iostream>

int main() {
  std::cout << "Hello Barunmasters!";
  return 0;
}
```
# Variabel dan Konstanta

## Pengenalan Variabel

Variabel adalah suatu tempat yang digunakan untuk menampung data atau nilai pada memori yang mempunyai nilai yang dapat berubah–ubah selama proses program. Dalam bahasa C++, variabel menyimpan data/nilai dengan tipe data tertentu. Seperti halnya variabel yang menyimpan suatu angka yang termasuk bilangan bulat (integer).

## Deklarasi dan Definisi Variabel

Untuk mendeklarasikan sebuah variabel syntaxnya sebagai berikut.

```
<tipe_data> <identifier>
```

Contoh

```
int x
```

Jika ingin mendeklarasikan lebih dari satu variabel dengan tipe yang sama bisa menggunakan separator koma (`,`).

```
int x, y;
```

## Pengisian Nilai Variabel

Setelah dideklarasikan, variabel dapat diisi oleh sebuah nilai. Untuk melakukannya, gunakan operator assignment (`simbol =`).
```
identifier_variabel = <nilai yang bersesuaian>
```

Contoh:

```c
int a, b; 
a = 1; 
b = 4; 
```

Maka dapat diperoleh, variabel x dan y akan mempunyai nilai masing-masing `1` dan `4`.

## Mendefinisikan Variabel Konstan

Variabel juga dapat dibuat konstan nilainya agar tidak dapat berubah/diubah selama program berjalan. Variabel konstan dibuat dengan menambahkan keyword const saat pendefinisian variabel.

```c
const tipe_data nama_var = <nilai yang bersesuaian>
```

Perlu diperhatikan bahwa definisi variabel konstan harus disertai inisialisasinya. Contoh:

```c
const int    konstInt = 10;  
const double konstDouble = 10.05;
```
Segala bentuk perubahan yang dilakukan terhadap variabel konstan akan menghasilkan error.

```c
const int konstInt = 10;  
konsInt = 2; // Error
```

## Menggunakan #define

Cara lainnya yaitu bisa dengan menggunakan `define`, berikut syntaxnya :

```
#define nama <nilai yang bersesuaian>
```

Contoh : 

```c
#define konstInt    10  
#define konstDouble 10.05  
  
int main()  
{  
    int    x = konstInt;  
    double y = konstDouble;  
}  
```

# Tipe Data Dasar

Berikut merupakan tipe-tipe data dasar yang ada dalam C++

| Tipe Data | Size        | Deskripsi                                             |
|-----------|-------------|-------------------------------------------------------|
| boolean   | 1 byte      | Menyimpan Value True or False                         |
| char      | 1 byte      | Menyimpan Value karakter/huruf/angka atau ASCII values|
| int       | 2 or 4 bytes| Menyimpan bilangan tanpa koma                         |
| float     | 4 bytes | Menyimpan angka pecahan, yang mengandung satu desimal atau lebih. Cukup untuk menyimpan 6-7 digit desimal|
| double    | 8 bytes |Menyimpan angka pecahan, yang mengandung satu desimal atau lebih. Cukup untuk menyimpan 15 digit desimal|

Contoh Penerapan : 

```c
int a = 5;               // Integer (whole number)
float b = 5.99;     // Floating point number
double c = 9.98;   // Floating point number
char d = 'D';         // Character
bool e = true;       // Boolean
string f = "Hello";     // String
```

# Input dan Output Dasar

## Output Dasar

Seperti yang sudah kita ketahui di subbab sebelumnya, untuk mencetak output pada layar/konsol, bisa menggunakan `cout` yang diikuti oleh operator `<<`.

```c
#include <iostream>
using namespace std;

int main() {
  cout << "Hello Barunmasters!";
  return 0;
}
```

Maka outputnya : 

```
Hello, Barunmasters! 
```

Untuk menambah baris/newline kalian bisa menggunakan `\n`

```c
#include <iostream>
using namespace std;

int main() {
  cout << "Hello Barunmasters! \n";
  cout << "We learning C++";
  return 0;
}
```

Atau bisa juga menggunakan manipulator `endl`

```c
#include <iostream>
using namespace std;

int main() {
  cout << "Hello Barunmasters!" << endl;
  cout << "We learning C++";
  return 0;
}
```

## Input Dasar

Umumnya kita melakukan input untuk menerima data/nilai dari user. Kemudian, data/nilai tersebut akan dimasukkan pada variabel yang akan diproses kemudian. Untuk melakukan input dari keyboard fungsi yang digunakan adalah fungsi `cin` yang diikuti oleh operator (`>>`)

Pada contoh berikut, user dapat memasukkan sebuah angka, yang disimpan dalam variabel x. Kemudian kita mencetak nilai x:

```c
#include <iostream>
using namespace std;

int main() {
  int x; 
  cout << "Ketikkan sebuah angka: "; //Ketikkan angka dan tekan enter
  cin >> x; // Mendapatkan input user dari keyboard
  cout << "Angka yang kamu ketikkan adalah: " << x; // Menampilkan value input dari user
}
```

# Operator 

## Operator Aritmatika

| Operator   | Nama        | Deskripsi          | Contoh   |
|:----------:|:-----------:|--------------------|:--------:|
|+         |Penjumlahan    |Menjumlahkan 2 value|   x + y    |
|-         |Pengurangan    |Mengurangi 1 value dari yang lain|   x - y    |
|*         |Perkalian    |Mengalikan 2 value |   x * y    |
|/         |Pembagian    |Membagi satu nilai dengan nilai lainnya |   x / y    |
|%         |Modulus    |Mengembalikan sisa pembagian |   x % y    |
|++         |Increment    |Meningkatkan nilai variabel sebesar 1 |   ++x   |
|--         |Decrement    |Mengurangi nilai variabel sebesar 1 |   --x   |


## Operator Assignment

| Operator   | Contoh        | Sama seperti     |
|:----------:|:-----------:|:--------------------:|
| =   | x = 5        | x = 5     |
| +=   | x += 5        | x = x + 5     |
| -=   | x -= 5        | x = x - 5     |
| *=   | x *= 5        | x = x * 5     |
| /=   | x /= 5        | x = x / 5     |
| %=   | x %= 5        | x = x % 5     |
| &=   | x &= 5        | x = x & 5     |
| ^=   | x ^= 5        | x = x ^ 5     |
| >>=   | x >>= 5        | x = x >> 5     |
| <<=   | x <<= 5        | x = x << 5     |

## Operator Perbandingan

| Operator   | Nama        | Contoh     |
|:----------:|:-----------:|:--------------------:|
| ==   | Sama Dengan        | x == y    |
| !=   | Bukan Sama Dengan        | x != y     |
| >   | Lebih Besar Dengan        | x > y     |
| <   | Lebih Kecil Dengan        | x < y     |
| >=   | Lebih Dari Sama Dengan       | x >= y     |
| <=   | Kurang Dari Sama Dengan        | x <= y     |

## Operator Logika

Operator Logika digunakan untuk melakukan tes pada kondisi/ekspresi, apakah kondisi tersebut benar atau salah. Operator logika hanya akan menghasilkan nilai TRUE (jika benar) atau FALSE (jika salah). TRUE direpresentasikan oleh angka 1, sedangkan FALSE oleh angka 0.

| Operator   | Simbol       | Deskripsi     | Nilai Kebenaran |
|:----------:|:-----------:|--------------------|:------:|
| Logical NOT   | !       | Operator NOT digunakan untuk membalikkan kondisi, TRUE menjadi FALSE dan FALSE menjadi TRUE.    | `!1 = 0` <br> `!0 = 1` |
| Logical AND   | &&       | Operator AND akan menghasilkan nilai TRUE jika kedua operan mempunyai nilai TRUE.    | `1 && 1 = 1` <br> `0 && 1 = 0` <br> `1 && 0 = 0` <br> `0 && 0 = 0` |
| Logical OR   |  \|\|     | Operator OR akan menghasilkan nilai TRUE jika salah satu operan mempunyai nilai TRUE.    | `1 \|\| 1 = 1` <br> `0 \|\| 1 = 1` <br> `1 \|\| 0 = 1` <br> `0 \|\| 0 = 0` |