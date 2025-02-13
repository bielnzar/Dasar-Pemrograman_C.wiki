# Percabangan

## Apa itu percabangan?
Buat yang belum pernah belajar tentang algoritma dan flowchart, mungkin ini istilah yang baru pertama kamu dengar.

Istilah ini sebenarnya untuk menggambarkan alur program yang bercabang.

Pada flow chart, logika `“jika.. maka”` digambarkan dalam bentuk cabang.

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/1-1.png)

Karena itu, ini disebut percabangan.

Percabangan akan mampu membuat program berpikir dan menentukan tindakan sesuai dengan logika/kondisi yang kita berikan.

Bisa juga di artikan sebagai alur program yang bercabang untuk menjalankan suatu instruksi berdasarkan logika/kondisi yang ditetapkan.

# Macam Percabangan Bahasa C

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/1-2.png)

1.	Percabangan IF
2.	Percabangan if/else
3.	Percabangan if/else/if
4.	Percabangan Switch/Case
5.	Percabangan dengan Operator Ternary
6.	Percabangan Bersarang (Nested)

Kita akan bedah satu persatu

## Percabangan If

Percabangan `if` merupakan percabangan yang paling sederhana karena hanya memiliki satu blok pilihan saat kondisi bernilai benar.

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/1-3.png)

Sintaks yang digunakan dalam percabangan menggunakan `if` adalah sebagai berikut.

```C
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar (TRUE)
  
}
```

Cara kerja percabangan `if` yaitu memeriksa dan mengevaluasi suatu kondisi untuk menentukan apakah instruksi selanjutnya dalam bracket akan dijalankan atau tidak oleh program.

Jika kondisi tersebut benar/bernilai `TRUE (1)`, kode yang di dalam bracket akan dieksekusi.
Sebaliknya jika kondisi tersebut salah/bernilai `FALSE (0)`, kode yang di dalam bracket tidak akan dieksekusi.

Contoh :

Sebagai contoh, di dashboard mobil terdapat indikator bahan bakar yang akan menyala jika bahan bakar yang tersisa kurang dari level tertentu (misal kurang dari 10 liter) dengan kondisi “Apakah bahan bakar kurang dari 10 liter?”.

Pada kasus ini terdapat kondisi

- Jika bahan bakar kurang dari 10 liter maka nyalakan lampu indikator.

Program :
```c
#include <stdio.h>

int main()
{
    int gasoline = 0;
    gasoline = 3;
    if (gasoline < 10) //jika bahan bakar kurang dari 10 liter
    {
        // Apa yang perlu dilakukan ketika kondisi terpenuhi?
        printf("Lampu Indikator menyala!\n");
    }
}
```
Output :

```
Lampu Indikator menyala!
```

## Percabangan If-Else

Percabangan if/else merupakan percabangan yang memiliki dua blok pilihan.

Blok pilihan pertama untuk kondisi benar, dan pilihan kedua untuk kondisi salah (else).

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/1-4.png)

Sintaks yang digunakan dalam percabangan menggunakan if-else adalah sebagai berikut.

```C
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

} 
else {

    // Kode yang akan dieksekusi jika kondisi tersebut salah

}
```
Cara kerja percabangan if-else yaitu memeriksa kondisi dalam if.

Jika kondisi tersebut bernilai TRUE (1), Program akan menjalankan kode di dalam bracket if.
Sebaliknya jika kondisi tersebut bernilai FALSE (0), kode di bawah else lah yang akan dijalankan.

Contoh :
Pada kasus ini terdapat contoh teman, ketika kuotanya kurang dari 100 MB, akan meminta hotspot dari orang sekitarnya, namun Ketika kuota diatas 100 MB. Teman tersebut akan konfirmasi bahwa “Kuota Masih Ada”.

- Dalam kode ini, kondisi didefinisikan kuota = 200;

```C
#include <stdio.h>

int main()
{
    int kuota = 200;

    if (kuota > 100) { // Jika kuota lebih dari 100
        printf("Kuota Masih Ada");
    }
    else {
        printf("Hotspot Donk!");
    }
    return 0;
}
```

```
Kuota Masih Ada
```

## Percabangan if-else if

Percabangan `if/else/if` merupakan percabangan yang memiliki lebih dari dua blok pilihan.

Coba perhatikan flowchart berikut:

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/1-5.png)

Sintaks yang digunakan dalam percabangan menggunakan if-else if adalah sebagai berikut.

```C
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

}
else if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut salah

}
// Boleh menambahkan else{} apabila perlu
```

Cara kerja percabangan `if-else` yaitu memeriksa kondisi dalam `if` :
- Jika kondisi tersebut benar/bernilai `TRUE (1)`, Program akan menjalankan kode di dalam bracket if.
- Apabila kondisi pertama tidak memenuhi, maka ia akan memerika kondisi didalam `else-if`, apabila benar/bernilai `TRUE (1)`, maka ia akan menjalankan perintah dalam bracket tersebut, apabila tidak maka ia akan menjalankan sequence selanjutnya.
- Apabila kita menyediakan statement else diakhir, maka ketika seluruh kondisi if dan `else-if` salah/tidak memenuhi atau `FALSE (0)`, maka secara otomatis ia akan menjalankan perintah di dalam else tersebut. 

Contoh Program :

Program klasifikasi umur seseorang dibawah ini, menggunakan percabangan 
`If-else If`.
- didefinisikan umur pengguna 25 tahun :

```c
#include <stdio.h>

int main() {
    int age = 25; // Inisialisasi variabel age dengan nilai 25

    // Menentukan kategori usia berdasarkan nilai age
    if (age < 13) {
        printf("Kamu Anak-Anak\n");
    } else if (age >= 13 && age < 20) {
        printf("Kamu Remaja\n");
    } else if (age >= 20 && age < 65) {
        printf("Kamu sudah Dewasa\n");
    } else {
        printf("Kamu Sepuh\n");
    }

    return 0; // Mengembalikan nilai 0 untuk menandakan program berakhir dengan sukses
}
```

Output :
```
Kamu sudah Dewasa
```

## Percabangan Switch-Case
Selain penggunaan statement `if` untuk memilih diantara banyak alternatif, terdapat pula statement `switch` yang memiliki fungsi yang sama, untuk memilih diantara banyak alternatif berdasarkan sebuah kondisi. Kondisi pada statemen `switch` berisi ekspresi yang dapat menggunakan sebuah variable tunggal bertipe `int` atau `char` yang akan diperiksa nilainya di setiap blok case.

Sintaks untuk Switch-Case :
```c
switch(variabel){
    case <value>:
        // blok kode
        break;
    case <value>:
        // blok kode
        break;
    /* Anda bisa memiliki jumlah case sebanyak mungkin */

    /* blok kode Switch-Case diakhiri dengan "default", yaitu bagian 
kode yang akan dieksekusi jika tidak ada case yang memenuhi */    

    default:
        // blok kode
}
```

Pada `<value>`, kita bisa isi dengan nilai yang nanti akan dibandingkan dengan `variabel`.

Setiap case harus diakhiri dengan `break`. karena apabila tidak maka ia akan tetap menjalankan blok case di bawahnya hingga bertemu `break` lain atau pada akhir blok `switch`. Tapi khusus untuk default, tidak perlu diakhiri dengan `break` karena dia terletak di bagian akhir dan memang fungsinya untuk mengakhiri `switch`.

Agar lebih bisa memahami percabangan `Switch-Case `bisa lihat contoh program pada halaman selanjutnya.

```c
#include <stdio.h>

int main()
{
    char platNomor;
    printf("Masukkan huruf awal plat nomor anda: ");
    scanf("%c", &platNomor);

    switch(platNomor)
    {
        case 'L':
            printf("Surabaya");
            break;

        case 'B':
            printf("Jakarta");
            break;

        case 'D':
            printf("Bandung");
            break;

        case 'N':
            printf("Malang");
            break;

        default:
            printf("Karakter plat nomor tidak diketahui");
    } 
    return 0;
}
```

Dalam contoh di atas, ekspresi yang digunakan adalah PlatNomor, di mana case-case nya adalah, huruf plat nomor tersebut, L, B, D, N, dan sebagainya.