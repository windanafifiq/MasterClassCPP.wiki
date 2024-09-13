#  DAFTAR ISI
* [Intermezzo](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#intermezzo)
* [Perulangan](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#perulangan)
  * [Perulangan While](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#perulangan-while)
  * [Perulangan Do-While](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#perulangan-do-while)
  * [Perulangan For](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#perulangan-for)
  * [Perulangan Bersarang](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#perulangan-bersarang)
* [Break dan Continue](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#break-dan-continue)
   * [Break](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#break)
   * [Continue](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#continue)
* [Infinite Loop](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#infinite-loop)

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

## Perulangan Do-While

Berikut merupakan syntax dari perulangan `do-while`
```c
do {
  // perintah/statement yang akan dieksekusi
}
while (kondisi);
```

Cara kerja dari perulangan `do – while` mirip dengan perulangan `while`. Hanya saja, pada perulangan `do – while`, potongan kode dijamin akan dieksekusi tepat satu kali sebelum mengevaluasi kondisi.

Contoh :
```c
#include <iostream>
using namespace std;

int main() {
    int i = 0;
    do {
       cout << "Ryomen Sukuna Ganteng" << endl;
       i++;
    }
    while (i < 5);
    return 0;
}
```

Terus bedanya sama perulangan `while` apa dongg?

Coba simak kode berikut : 
```c
#include <iostream>
using namespace std;

int main() {
    int listrik = 10;
    
    while (listrik > 0) {
        cout << "Masih ada listrik, nyalakan lampu!" << endl;
        listrik--;
    }

    do {
        cout << "Nyalakan lampu!" << endl;
        listrik--;
    }
    while (listrik > 0);
}
```

Outputnya akan jadi seperti ini : 
```
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Masih ada listrik, nyalakan lampu!
Nyalakan lampu!
```

Udah paham belum perbedaannya? 

Oke jadii program di atas melakukan perulangan `while` terlebih dahulu hingga listrik = 0 karena decrement. Setelahnya baru mengeksekusi perulangan `do-while`. Program mencetak **Nyalakan lampu!** terlebih dahulu baru mengecek kondisi lampu. Telah kita ketahui bahwa jumlah lampu sudah menjadi 0 karena telah melakukan perulangan `while` dan kesimpulannya dia tidak memenuhi kondisi dari perulangan `do-while` akhirnya perulangan pun berhenti.

## Perulangan For

Berikut merupakan syntax dari perulangan `for` : 

```c
for (statement 1; statement 2; statement 3) {
  // statement/perintah yang ingin dieksekusi
}
```

* Statement 1 dieksekusi (satu kali) sebelum eksekusi blok kode.

* Statement 2 mendefinisikan kondisi untuk mengeksekusi blok kode.

* Statement 3 dieksekusi (setiap kali) setelah blok kode dieksekusi.

Contoh kode : 

```c
#include <iostream>
using namespace std;

int main() {
    for (int i = 0; i < 5; i++) {
       cout << "Absen Bang" << "\n";
    }
}
```

* Statement 1 menetapkan sebuah variabel sebelum perulangan dimulai (int i = 0).

* Statement 2 mendefinisikan kondisi agar perulangan dapat berjalan (i harus kurang dari 5). Jika kondisinya benar, perulangan akan dimulai dari awal lagi, jika salah, perulangan akan berakhir.

* Statement 3 menambah nilai (i++) setiap kali blok kode dalam perulangan dieksekusi.

## Perulangan Bersarang

```c
#include <iostream>
using namespace std;

int main() {
    // Looping Terluar
    for (int i = 1; i <= 2; ++i) {
         cout << "x: " << i << "\n"; // Executes 2 kali

  // Looping Dalam
         for (int j = 1; j <= 3; ++j) {
              cout << " y: " << j << "\n"; // Executes 6 kali (2 * 3)
         }
     }
}
```

# Break dan Continue

Keyword `break` dan `continue` digunakan untuk mengendalikan (kontrol) alur pada perulangan. Berikut penjelasannya.

## Break

Perintah break digunakan untuk menghentikan perulangan (secara paksa). Apabila perintah break pada suatu perulangan dijalankan, maka perulangan tersebut akan dihentikan (secara paksa) dari titik dimana perintah break muncul.

Contoh : 

```c
#include <iostream>
using namespace std;

int main() {
    int i;
    for (i = 1; i <= 10; i++) {
        cout << i << "\n";
        if (i == 3) {
           break;
        }
    }
    return 0;
}
```

## Continue 

Kebalikan dari perintah break, perintah `continue` digunakan untuk melanjutkan perulangan. Pada perulangan, apabila menemui perintah `continue`, maka perintah-perintah dibawah continue akan diabaikan dan kembali akan mengevaluasi ekspresi/kondisi. Sedangkan pada perulangan for akan langsung mengekekusi bagian end_statement kemudian mengevaluasi ekspresi/kondisi.

```c
#include <iostream>
using namespace std;

int main() {
    int i;
    for (i = 1; i <= 10; i++) {
        if (i == 3) {
           continue;
        }
        cout << i << "\n";
    }
    return 0;
}
```

## Infinite Loop
Infinite loop adalah kasus di mana perulangan tidak akan pernah berhenti. Hal ini terjadi karena perulangan tidak akan pernah menemui kondisi yang membuatnya berhenti. Contoh di bawah akan menghasilkan infinite loop.

```c
#include <iostream>
using namespace std;

int main()
{
    int i;
    for (i = 1; i <= 100; i--) {
        // Perulangan tak akan pernah berhenti
    }
}
```
