#  DAFTAR ISI
* Intermezzo
* [Perulangan](https://github.com/windanafifiq/MasterClassCPP/wiki/BAB-3-%3A-Perulangan-dan-Array#perulangan)
  * Perulangan While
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


