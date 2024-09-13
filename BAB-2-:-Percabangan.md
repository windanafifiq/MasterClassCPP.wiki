# DAFTAR ISI

* [Percabangan](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-2-%3A-Percabangan#percabangan)
  * [Percabangan if](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-2-%3A-Percabangan#percabangan-if)
  * [Percabangan if-else](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-2-%3A-Percabangan#percabangan-if-else)
  * [Percabangan if-else if](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-2-%3A-Percabangan#percabangan-if-else-if)
  * [Percabangan switch-case](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-2-%3A-Percabangan#percabangan-switch-case)
  * [Operator Kondisional ( ?: )](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-2-%3A-Percabangan#operator-kondisional--)
* [Latihan Soal](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-2-%3A-Percabangan/#latihan-soal)
  
# Percabangan

Pada bab sebelumnya, kita sudah belajar mengenai operasi perbandingan dari matematika seperti contohnya : 

* Kurang dari = `a < b`
* Kurang dari sama dengan = `a <= b`
* Lebih dari = `a > b`
* Lebih dari sama dengan = `a >= b`
* Sama dengan = `a == b`
* Tidak sama dengan = `a != b`

Kondisi-kondisi di atas dapat digunakan untuk melakukan tindakan yang berbeda untuk keputusan yang berbeda.

Pada C++ sendiri memiliki beberapa kondisi percabangan yaitu `if`, `if-else`, `if-else if`, dan `switch-case`

## Percabangan if

Syntax dari percabangan `if` :

```c
if (condition) {
   // blok kode yang akan dieksekusi jika kondisinya benar
}
```

Percabangan `if` digunakan untuk menentukan blok kode C++ yang akan dieksekusi jika suatu kondisi bernilai benar. Atau singkatnya, statement/perintah yang ada di dalam bracket jika bernilai **TRUE (1)** akan dieksekusi. Sebaliknya jika bernilai **FALSE (0)** statement/perintah dalam bracket tidak akan dieksekusi.

Contoh : 
```c
#include <iostream>
using namespace std;

int main() {
    
    int x = 18;
    int y = 11;

    if (x > y) {
       cout << "x lebih besar dari y";
    }

    return 0; 
}
```

Maka dia akan mengeluarkan output : 

```
x lebih besar dari y
```

## Percabangan If-Else

Syntax dari percabangan `if-else` : 

```c
if (condition) {
  // blok kode yang akan dieksekusi jika kondisinya benar
} 
else {
  // blok kode yang akan dieksekusi jika kondisinya salah
}
```

Cara kerja percabangan `if-else` yaitu memeriksa kondisi di dalam `if`.
1. Jika kondisi bernilai **TRUE (1)** maka program akan menjalankan statement/perintah yang berada di dalam bracket `if`.
2. Jika kondisi bernilai **FALSE (0)** maka program akan menjalankan statement/perintah yang berada di dalam bracket `else`.

Contoh : 
```c
#include <iostream>
using namespace std;

int main() {
    int bilangan = 5;
    if (bilangan % 2 == 1) {
       cout << "Bilangan tersebut adalah ganjil";
    }
    else {
       cout << "Bilangan tersebut adalah genap";
    }

return 0;
}
```

Maka kode/program tersebut akan mengeluarkan output : 
```
Bilangan tersebut adalah ganjil
```

## Percabangan `if-else if`

Syntax dari percabangan `if-else if` : 

```c
if (condition1) {
  // blok kode yang akan dieksekusi jika kondisi 1 bernilai benar
} 
else if (condition2) {
  // blok kode yang akan dieksekusi jika kondisi 1 bernilai salah dan kondisi 2 bernilai benar
} 
else {
  // blok kode yang akan dieksekusi jika kondisi 1 dan kondisi 2 bernilai salah
}
```

Cara kerja percabangan `if-else` yaitu memeriksa kondisi di dalam `if`.
1. Jika kondisi bernilai **TRUE (1)** maka program akan menjalankan statement/perintah yang berada di dalam bracket `if`.
2. Jika kondisi pertama tidak memenuhi, maka program akan memeriksa kondisi di dalam `else-if`, dan apabila bernilai **TRUE (1)**, maka ia akan menjalankan statement/perintah di dalam bracket `if-else`.
3. Jika kondisi `if` dan juga `if-else` bernilai **FALSE (0)** maka program akan menjalankan statement/perintah yang berada di dalam bracket `else`.

Contoh : 
```c
#include <iostream>
using namespace std;

int main(){
    int waktu = 7;
    if (waktu < 7) {
       cout << "Kamu kepagian tauu";
    }
    else if (waktu == 7) {
       cout << "Bagus! Kamu tepat waktu";
    }
    else {
       cout << "OH NO!! Kamu telat";
    }

return 0;
}
```

Maka kode/program tersebut akan mengeluarkan output : 
```
Bagus! Kamu tepat waktu
```

## Percabangan `Switch-Case`

Kondisi pada statemen switch berisi ekspresi yang dapat menggunakan sebuah variable tunggal bertipe int atau char yang akan diperiksa nilainya di setiap blok case.

Syntax dari percabangan `Switch-Case` : 

```c
switch(ekspresi) {
  case x:
    // statement/perintah
    break;
  case y:
    // statement/perintah
    break;
  default:
    // statement/perintah
}
```

Setiap blok, case harus ditambahkan statement break, karena apabila tidak maka ia akan tetap menjalankan blok case di bawahnya hingga bertemu break lain atau pada akhir blok switch.

Contoh : 

```c
#include <iostream>
using namespace std;

int main() {
    int hari = 5;
    switch (hari) {
        case 1:
            cout << "Senin";
            break;
        case 2:
            cout << "Selasa";
            break;
        case 3:
            cout << "Rabu";
            break;
        case 4:
            cout << "Kamis";
            break;
        case 5:
            cout << "Jum'at";
            break;
        case 6:
            cout << "Sabtu";
            break;
        case 7:
            cout << "Minggu";
            break;
        default:
            cout << "Mana ada hari lebih dari tujuh kocak";
    }
    return 0;
}
```
Outputnya yaitu : 
```
Jum'at
```

## Operator Kondisional (`? :`)

Operator kondisional mempunyai bentuk sintaks sebagai berikut:

```c
(ekspresi/kondisi) ? (ekspresi jika TRUE) : (ekspresi jika FALSE);
```

Operator kondisional adalah satu-satunya operator ternary dalam bahasa C. Operator kondisional bertingkah seperti layaknya percabangan if - else. Ekspresi/kondisi yang akan dievaluasi diletakkan sebelum tanda tanya (?). Apabila menghasilkan **TRUE**, maka program akan mengeksekusi bagian di kiri tanda titik dua. Jika **FALSE**, akan mengeksekusi bagian di kanan tanda titik dua.

Contoh : 

```c
#include <iostream>
using namespace std;

int main() {
    int bilangan = 5;
    string hasil = (bilangan % 2 == 1) ? "Bilangan tersebut adalah ganjil" : "Bilangan tersebut adalah genap";
    cout << hasil;

return 0;
}
```

# Latihan Soal

Pak Haechan adalah seorang guru muda yang penuh semangat di salah satu sekolah SMA di kota Surabaya. Sebagai lulusan Institut Teknologi ternama, Pak Haechan tidak hanya ingin mengajar dengan cara biasa, Ia ingin membuat pembelajaran lebih modern dengan teknologi yang ia kuasai.

Suatu hari Pak Haechan mendapatkan ide brilian, Ia ingin membuat program yang dapat membantu menilai pekerjaan siswa dengan cepat dan akurat. Tujuannya adalah agar setiap kali Pak Haechan memasukkan nilai ujian siswa, program tersebut secara otomatis menampilkan indeks nilai seperti A, B, C, D, atau E.

Pak Haechan ingin indeks nilai diberikan berdasarkan kriteria berikut:

A = 85 - 100

B = 70 - 84

C = 55 - 69

D = 40 - 54

E = < 40

Namun, ada satu masalah yaitu Pak Haechan belum sempat membuat program ini karena dia masih memiliki pekerjaan yang sangat menumpuk dan harus dikerjakan secepatnya. Sebagai seorang murid yang memiliki minat terhadap hal-hal yang berbau programming, kamu yang mendengar kabar tersebut ingin sekali membantu Pak Haechan (siapa tahu dapat nilai tambahan dari Pak Haechan kan). Bantulah Pak Haechan membuat programnya bisa berjalan dengan baik!!

Contoh Input 1
```
92
```

Contoh Output 1
```
A
```

Contoh Output 2
```
23
```

Contoh Output 2
```
E
```