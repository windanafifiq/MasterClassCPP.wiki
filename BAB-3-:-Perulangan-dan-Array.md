#  DAFTAR ISI
* Intermezzo
* [Perulangan](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#perulangan)
  * [Perulangan While](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#perulangan-while)
  * Perulangan Do-While
  * Perulangan For
  * Perulangan Bersarang
* Break dan Continue
* Infinite Loop
* Array

# Intermezzo
## Coba kalian buat sebuah program yang bisa mencetak nama kalian masing-masing sebanyak 5 kali.

```c
#include <iostream>
using namespace std;

int main() {
   cout << "Ryomen Sukuna" << endl;
   cout << "Ryomen Sukuna" << endl;
   cout << "Ryomen Sukuna" << endl;
   cout << "Ryomen Sukuna" << endl;
   cout << "Ryomen Sukuna" << endl;
   return 0;
}
```

Masih dikit ya? Coba bikin agar bisa nampilin 10 nama atau 100 nama, pasti kodenya bakal panjang banget kan? Nah oleh karenanya ada sebuah cara agar kodenya ga perlu panjang-panjang. Ada yang tau pakai apa??

# Perulangan
Perulangan atau Looping memungkinkan kita untuk mengeksekusi potongan kode berulang-ulang hingga mencapai suatu kondisi. Ada 3 jenis perulangan dalam C++ yaitu `while`, `do-while`, dan `for`.

## Perulangan While

Berikut syntax dari perulangan `while` : 

```c
while (kondisi) {
  // statement/perintah yang akan dieksekusi
}
```

Cara kerja dari perulangan while yaitu, apabila kondisi bernilai **TRUE (1)** maka statement di dalam bracket akan dieksekusi.

Contoh : 
```c
#include <iostream>
using namespace std;

int main() {
    int i = 0;
    while (i < 5) {
       cout << "Ryomen Sukuna Ganteng" << endl;
       i++;
    }
    return 0;
}
```

Sehingga pada contoh di atas:

* Pada awalnya, variabel i bernilai 0.
* Sequence selanjutnya adalah while, dan i bernilai kurang dari 5 (TRUE), maka kode di dalam while akan dijalankan, yakni print Ryomen Sukuna Ganteng ke-i.
* Setelah melakukan print Ryomen Sukuna Ganteng, variabel i akan di increment, dan kembali ke statement while untuk memeriksa apakah i masih kurang dari 5 setelah di-increment
* Karena setelah i di-increment nilainya masih 1 dan kurang dari 5, maka while akan dijalankan lagi hingga i bernilai 5 yang berarti tidak memenuhi kondisi while.