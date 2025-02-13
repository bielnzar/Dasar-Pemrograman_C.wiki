# Perulangan

**Perulangan atau looping** memungkinkan kita untuk mengeksekusi potongan kode berulang-ulang hingga mencapai suatu kondisi. Ada 3 jenis perulangan dalam bahasa C, yaitu `fo`r, `while`, dan `do – while`.

Dalam merancang perulangan, kita setidaknya harus mengetahui 3 komponen :
1.	Kondisi awal perulangan.
2.	Kondisi pada saat perulangan.
3.	Kondisi yang harus dipenuhi agar perulangan berhenti.

## Perulangan For

Berikut format dasar struktur perulangan for dalam bahasa C :
```c
for (inialisasi_statement; kondisi/ekspresi; update_statement) {
    //  Potongan kode yang dieksekusi
    .
    .
}
```

Bagian `inialisasi_statement` digunakan untuk inisialisasi variabel yang akan digunakan dalam perulangan. Bagian ini hanya dijalankan sekali saja pada saat awal perulangan.

Selanjutnya `kondisi/ekspresi` akan dievaluasi. Jika menghasilkan `TRUE`, maka akan mengeksekusi potongan kode. Jika menghasilkan `FALSE`, maka perulangan berhenti.

Setelah potongan kode selesai dieksekusi, akan mengeksekusi bagian `update_statement`. Biasanya bagian ini digunakan sebagai `increment/decrement`.

Lalu akan mengevaluasi `ekspresi/kondisi` lagi, dan begitu seterusnya.

Agar lebih mudah dalam memahami perulangan `for`, perhatikan dengan seksama contoh code program perulangan `for` pada halaman berikutnya.

```c
#include <stdio.h>
int main()
{
    int i;
    //    init; condition; increment
    for (i = 0; i < 10  ; i++) {
        printf("Hello World!\n");
    }
}
```

1.	Awalnya i bernilai 0
2.	For statement akan memeriksa nilai i apakah kurang dari 10
3.	Apabila TRUE maka jalankan kode dalam for block, yakni print hello world
4.	Setelah command dalam block for selesai dijalankan, maka variabel i akan di-increment, dan diperiksa lagi.
5.	Apabila i kurang dari 10, maka command dalam block dieksekusi, apabila tidak maka for loop akan berhenti

> Apakah nama variabelnya harus selalu i ??
>
>Tidak.
>
>Kita juga bisa menggunakan nama lain.

## Perulangan While

Dalam perulangan `for`, ketiga syarat (kondisi awal perulangan, kondisi pada saat perulangan, dan kondisi akhir perulangan). ditulis dalam 1 baris perintah, 

contohnya : `for (i = 1; i < 5; i++)`. Di dalam perulangan While, ketiga kondisi ini saling terpisah.

```c
//initial value misal, i = 0
while (<Ekspresi/Kondisi>) {
    // Potongan kode yang ingin dieksekusi
    .
    .
    .
    // increment/decrement misalnya, i++
}
```

Cara kerja perulangan while mirip dengan `if`. Jika pada `if` potongan kode akan dieksekusi sekali saja apabila `ekspresi/kondisi` bernilai `TRUE`, pada while potongan kode akan terus dieksekusi hingga `ekspresi/kondisi` menghasilkan `FALSE`.

Contoh :
```c
#include <stdio.h>

int main()
{
    int i = 0;
    while (i < 10)
    {
        printf("Hello World! ke-%d \n",i);
        i++;
    }
    return 0;
}
```

Sehingga pada contoh di atas:

- Pada awalnya, variabel `i` bernilai `0`.
- Sequence selanjutnya adalah `while`, dan `i` bernilai kurang dari 10 (TRUE), maka kode didalam `while` akan dijalankan, yakni print Hello world ke-i.
- Setelah melakukan print hello world, variabel `i` akan di increment, dan kembali ke statement `while` untuk memeriksa apakah `i` masih kurang dari 10 setelah di-increment
- Karena setelah `i` di-increment nilainya masih 1 dan kurang dari 10, maka `while` akan dijalankan lagi hingga `i` bernilai 10 yang berarti tidak memenuhi kondisi `while`.

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/2-1.jpg)

## Perulangan Do-While

Sintaks dari perulangan do–while adalah sebagai berikut.
```C
do {
    // Potongan kode yang dieksekusi.
    .
    // increment/decrement
} while (<Ekspresi/Kondisi>)
```

Cara kerja dari perulangan `do–while` mirip dengan perulangan `while`. Hanya saja, pada perulangan `do–while`, potongan kode dijamin akan dieksekusi tepat satu kali sebelum mengevaluasi `ekspresi/kondisi`.

Jadi, Perulangan `do–while` akan melakukan perulangan sebanyak 1 kali terlebih dahulu, lalu mengecek kondisi yang ada di dalam kurung.

Jadi perbedaannya :\
**“Perulangan do/while akan mengecek kondisi di belakang (sesudah mengulang),  sedangkan while akan mengecek kondisi di depan atau awal (sebelum mengulang).”**

Contoh :
```C
#include <stdio.h>
int main()
{
    int num = 0;
    do
    {
        printf("Num sekarang adalah %d\n",num);
        printf("Masukkan bilangan integer positif (-1 untuk keluar ): ");
        scanf("%d", &num);
    } while (num != -1);
    return 0;
}
```

# Break and Continue

Keyword `break` dan `continue` digunakan untuk mengendalikan (kontrol) alur pada perulangan. Berikut penjelasannya.

## Break

Perintah `break` digunakan untuk menghentikan perulangan (secara paksa). Apabila perintah `break` pada suatu perulangan dijalankan, maka perulangan tersebut akan dihentikan (secara paksa) dari titik dimana perintah `break` muncul.

Contoh :
```c
#include <stdio.h>

int main()
{
    int i;
    for (i = 1; i <= 6; i++) {
        printf("%d\n", i);
        //   Jika i adalah 4, maka keluar dari perulangan
        if (i == 4) {
            break;
        }
    }
    return 0;
}
```

## Continue

Kebalikan dari perintah `break`, perintah `continue` digunakan untuk melanjutkan perulangan. Pada perulangan, apabila menemui perintah `continue`, maka perintah-perintah dibawah `continue` akan diabaikan dan kembali akan mengevaluasi **ekspresi/kondisi**. Sedangkan pada perulangan `for` akan langsung mengekekusi bagian **update_statement** kemudian mengevaluasi **ekspresi/kondisi**.

Contoh code:
```c
#include <stdio.h>

int main()
{
    int i;
    for (i = 1; i <= 6; i++) {
        // Jika i adalah 4, maka abaikan perintah printf()
        if (i == 4) {
            continue;
        }
        printf("%d\n",i);
    }
    return 0;
}
```

## Infinite Loop

**Infinite loop** adalah kasus di mana perulangan tidak akan pernah berhenti. Hal ini terjadi karena perulangan tidak akan pernah menemui kondisi yang membuatnya berhenti. 

Contoh di bawah akan menghasilkan **infinite loop**.

```c
#include <stdio.h>

int main()
{
    int i;
    for (i = 1; i <= 100; i--) {
        // Perulangan tak akan pernah berhenti
    }
}
```