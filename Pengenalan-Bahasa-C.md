# Pengenalan Bahasa C

## Program "Hello, world."

Mari kita mulai dengan membuat program sederhana, yakni program untuk menampilkan kalimat `“Hello, world!”` pada layar (konsol).

Buatlah program baru dengan format penamaan `(nama_file).c`,

contoh : `hello.c`

kemudian isi dengan kode berikut :

```C
#include <stdio.h>

int main()
{
    printf("Hello, world!\n");
    return 0;
}
```

Salinlah kode di atas pada IDE, kemudian compile dan jalankan. Proses compilation akan menghasilkan output sebagai berikut.

```
Hello, World!
```

## Struktur Dasar Program C

Setiap kita ingin membuat program C, kita harus menuliskan struktur seperti berikut ini :

```c
#include <stdio.h>

int main(){
    // kode atau logika program kita di sini
    return 0;
}
```

Ini adalah struktur dasar yang wajib dipahami.

Kalau kita perhatikan, struktur program tersebut dibagi menjadi dua bagian utama:

1. Bagian Include
2. Blok Fungsi Main

Mari kita bahas lebih detail :

## Header File

Baris 1 pada kode di atas disebut dengan preprocessor directive. Preprocessor yang digunakan dalam hal ini adalah `#include`.

Preprocessor `#include` menjelaskan bahwa program tersebut menyertakan file header `<stdio.h>`. File header tersebut merupakan library bawaan C yang berisi fungsi-fungsi penting yang dibutuhkan oleh program, misalnya pada kasus diawal modul, program membutuhkan fungsi `printf()` untuk mencetak kalimat `“Hello, world!”.` Tanpa adanya library, program tersebut tidak akan bisa di-compile.

## Fungsi main()

Fungsi `main()` pada kode tersebut ditunjukan pada baris ke 3 hingga baris ke 7.

Apa itu Fungsi `main()`?
Fungsi `main()`adalah fungsi utama dalam program. Fungsi ini akan dieksekusi pertama kali saat program dijalankan.

Karena itu, kita harus menuliskan logika program di dalam fungsi ini.

## Whitespace

Dapat diperhatikan pada kode bahwa baris 2 dan 4 kosong (tidak terdapat karakter apapun). Ini disebut dengan whitespace. Whitespace adalah area kosong pada kode, dan biasanya dtujukan agar kode mudah dibaca.

Terdapat tiga jenis whitespace, yakni space, tab, dan new line. Baris 2 dan 4 adalah contoh dari new line.

## Penulisan Blok Kode

Blok kode adalah kumpulan statement atau ekspresi. Blok kode pada program C dibungkus dengan kurung kurawal `{ ... }`

## Penulisan Statement

Statemen adalah perintah-perintah atau fungsi untuk melakukan sesuatu.

Contoh : `printf("Hello World!")`

Artinya : kita menyuruh komputer untuk mencetak teks `Hello World!` ke console.

Perhatikan juga, setiap statement di dalam program C wajib diakhiri dengan titik koma `(;)`, kalau tidak maka program akan error.

## Penulisan Komentar

Komentar adalah bagian yang tidak akan dieksekusi oleh komputer. Komentar bisanya digunakan untuk membuat keterangan pada kode program.

Contoh Komentar :

```c
// ini adalah komentar
```

Kita bisa menggunakan garis miring ganda `(//)` untuk membuat komentar satu baris dan tanda `/**/` untuk membuat komentar beberapa baris.

Contoh :

```c
#include <stdio.h>

int main(){
    // ini adalah komentar satu baris
    printf("Hello World!");

    /*
        ini adalah komentar
        yang lebih
        dari satu baris
    */
    return 0;
}
```
