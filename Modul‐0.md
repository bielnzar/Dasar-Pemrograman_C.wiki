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

# Variabel

## Apa itu Variabel dan Tipe Data?

Variabel adalah sebuah tempat menyimpan sebuah nilai. Sementara tipe data adalah jenis nilai yang akan tersimpan dalam variabel.

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/0-1.png)

## Aturan Penulisan Variabel pada C

Ada beberapa aturan penulisan variabel yang harus kamu ketahui :

1. Nama variabel tidak boleh didahului dengan simbol dan angka.
2. Nama variabel tidak boleh menggunakan kata kunci yang sudah ada pada bahasa C, contoh: `if, int, void, dll.`
3. Nama variabel bersifat case sensitive, artinya huruf besar dan kecil dibedakan, contoh: `nama dan Nama` adalah dua variabel yang berbeda.
4. Disarankan menggunakan underscore untuk nama variabel yang terdiri dari dua suku kata, contoh: `nama_lengkap`.

## Deklarasi dan Definisi Variabel

Pada bahasa C, variabel harus dideklarasikan terlebih dahulu sebelum bisa digunakan. Seperti halnya gelas tadi, gelas tersebut harus ada terlebih dahulu sebelum bisa digunakan.
Untuk mendeklarasikan sebuah variabel, sintaksnya adalah sebagai berikut :

```c
<tipe_data> <identifier>
```

Misalkan, potongan kode berikut mendeklarasikan variabel x yang bertipe int.
`int x`
Jika ingin mendeklarasikan lebih dari satu variabel dengan tipe yang sama, bisa menggunakan operator koma (,).

```c
<tipe_data> <variabel1>, <variabel2>, ... dst;
```

contoh :

```c
int x, y;
```

## Pengisian Nilai Pada Variabel

Setelah dideklarasikan, variabel dapat diisi oleh sebuah nilai. Untuk melakukannya, gunakan operator assignment `(simbol =)`.

`identifier_variabel = <nilai yang bersesuaian>`

```c
int x, y;
x = 10;
y = -2;
```

Dalam hal ini, variabel x dan y akan mempunyai nilai masing-masing 10 dan -2.

## Inisialisasi Variabel

Deklarasi dan pengisian nilai pada variabel dapat dilakukan dalam satu instruksi sekaligus. Hal ini disebut dengan inisialisasi. Dengan melakukan inisialisasi variabel, berarti kita memberikan nilai awal pada variabel tersebut.

`tipe_data identifier_variabel = <nilai yang bersesuaian>;`

```c
int x = 10;
```

Contoh Program dengan Variabel :

```c
#include <stdio.h>

int main(){
    // membuat variabel dengan tipe data integer
    int berat;
    // membuat variabel dan langsung mengisinya
    int tinggi = 178;

    // mengisi nilai ke variabel
    berat = 54;

    return 0;
}
```

# Tipe Data

## Tipe Data Dasar pada C

Sesuai namanya, tipe data dasar adalah tipe data yang paling dasar dalam bahasa pemrograman C.

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/0-2.png)

1. **Char** : adalah tipe data yang berisi 1 huruf atau 1 karakter. contoh: `'A', 'a', '3'`
2. **Integer** : adalah tipe data yang berupa angka. contoh: `32, 1, 4`
3. **Float** : adalah tipe data yang berupa bilangan pecahan. contoh: `4.3, 2.2, 6.0`
4. **Double** : adalah tipe data sama seperti float, namun double memiliki ukuran penyimpanan yang lebih besar dibandingkan float. contoh: `4.2, 4.22, 3.2`

> Format penulisan koma untuk tipe data float dan double menggunakan tanda titik, mengikuti format internasional.
>
> Jika kamu menulis seperti ini 2,5 maka akan salah. Penulisan yang benar adalah 2.5.
>
> Lalu untuk penulisan tipe data char harus diapit dengan tanda petik.
>
> Mengapa?
> Karena kalau misalnya karakter itu adalah spasi tanpa tanda petik kita tidak akan bisa mengisinya dengan karakter spasi.

### Tipe Bilangan Bulat (integer)

|     Type Data      | Format Specifier |
| :----------------: | :--------------: |
|       short        |       %hi        |
|   unsigned short   |       %hu        |
|        int         |        %d        |
|    unsigned int    |        %u        |
|        long        |       %ld        |
|   unsigned long    |       %lu        |
|     long long      |       %lld       |
| unsigned long long |       %llu       |

> Seperti namanya, tipe-tipe data di atas adalah tipe data yang digunakan untuk merepresentasikan bilangan bulat (positif dan negatif) dan bilangan 0. Misalnya, 0, -5, 12, -1, 200 dsb.

### Tipe Bilangan Real (floating)

| Type Data | Format Specifier |
| :-------: | :--------------: |
|   float   |        %f        |
|  double   |       %lf        |

> Tipe data di atas digunakan untuk menyimpan data berupa bilangan real (floating-point)/bilangan berkoma. Misalnya, 2.35, -12.246, 0.005 dsb.

### Tipe Karakter

|   Type Data   | Format Specifier |
| :-----------: | :--------------: |
|     char      |        %c        |
| unsigned char |        %c        |

> Penggunaan paling umum dari tipe data di atas adalah untuk merepresentasikan satu karakter. Misalnya, ‘A’, ‘-‘, dan sebagainya.

Contoh Program :

```c
#include <stdio.h>

int main(){
    int usia = 19;
    float berat = 65.3;
    double tinggi = 178.43;
    char jenis_kelamin = 'L';
}
```

# Input dan Output Dasar

## Output Dasar

Fungsi `printf()`
merupakan fungsi untuk menampilkan output ke layar komputer. Fungsi ini terdapat pada library `stdio.h`.
Oleh sebab itu, ketika kita diharuskan untuk menuliskan `#include <stdio.h>` di bagian atas program agar bisa menggunakan fungsi ini.

Berikut ini struktur dasar fungsi `printf()` :

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/0-3.png)

Mari kita lihat contohnya :

```c
#include <stdio.h>

int main(){
    int usia = 19;
    float berat = 65.3;
    double tinggi = 178.43;
    char jenis_kelamin = 'L';

    printf("Usia: %d tahun\n", usia);
    printf("Tinggi: %.2f cm\n", tinggi);
    printf("Berat: %.2f Kg\n", berat);
    printf("Jenis kelamin: %c\n", jenis_kelamin);

    return 0;
}
```

> \n adalah simbol untuk membuat baris baru (new line)

## Input Dasar

## Fungsi scanf()

adalah fungsi untuk mengambil input dari keyboard. Fungsi ini memiliki format seperti fungsi `printf()`.

![github-small](https://github.com/bielnzar/Dasar-Pemrograman_C/blob/main/images/0-4.png)

Contoh :

Program di bawah menerima input berupa bilangan bulat yang disimpan pada variabel n, kemudian mencetak nilai variabel n dengan format
`“n mempunyai nilai = n”`.

```C
#include <stdio.h>

int main()
{
    int n;
    scanf("%d", &n);
    printf("n mempunyai nilai = %d", n);
    return 0;
}
```

Input :
`3`

Output :

```c
n mempunyai nilai = 3
```

# Operator

Operator adalah sebuah simbol yang digunakan untuk melakukan operasi tertentu.

Dilihat dari kegunaannya, berikut adalah jenis-jenis operator pada bahasa C.

## Operator Assignment

Operator Assignment digunakan untuk mengisikan (assign) sebuah nilai ke variabel. Simbol yang biasa digunakan adalah tanda sama dengan `(=)`. Contohnya :

```c
int x, y;
x = 4;
y = 3;
x = x + y; // x = 7
y = x + x; // y = 14
```

## Operator Aritmatika

Seperti namanya, operator aritmatika melakukan operasi layaknya pada matematika seperti `penjumlahan, pengurangan, pembagian dsb.` Beberapa operator menggunakan simbol yang sama pada matematika (penjumlahan dengan simbol ‘+’, pengurangan dengan ‘-‘, dst.). Operator-operator aritmatika pada bahasa C adalah sebagai berikut.

| Simbol |                        Operasi                        | Contoh |
| :----: | :---------------------------------------------------: | :----: |
|   +    |              Penjumlahan pada dua operan              | a + b  |
|   -    |              Pengurangan pada dua operan              | a - b  |
|   \*   |               Perkalian pada dua operan               | a \* b |
|   /    |               Pembagian pada dua operan               | a / b  |
|   %    | Menghitung sisa pembagian dua operan (operasi modulo) | a % b  |

## Operator Increment dan Decrement

Operator `++` disebut dengan operator increment, sedangkan operator `--` merupakan operator decrement. Kedua operator ini digunakan untuk menambah (increment)/mengurangi (decrement) nilai dari suatu variabel sebanyak satu.

Untuk lebih jelasnya, perhatikan dan cermati code pada halaman berikutnya.

```c
#include <stdio.h>

int main() {
    int a = 5;
    int b = 5;

    // Increment
    b++;
    printf("b = %d\n", b);

    // Resetting value
    b = 5;

    // Decrement
    b--;
    printf("b = %d", b);

    return 0;
}
```

## Operator Relasional

Operator Relasional digunakan untuk memeriksa relasi dan membandingkan nilai dari dua operan. Jika benar akan menghasilkan nilai `TRUE` (direpresentasikan angka 1), jika salah maka akan menghasilkan nilai `FALSE`
(direpresentasikan angka 0).

|       Operator       | Simbol |                      Keterangan                      |       Contoh       |
|:--------------------:|:------:|:----------------------------------------------------:|:------------------:|
|     Sama dengan      |   ==   | Digunakan untuk memeriksa apakah kedua operan memiliki nilai yang sama. | 5 == 2 (FALSE) <br> 5 == 5 (TRUE) |
| Tidak Sama dengan    |   !=   | Digunakan untuk memeriksa apakah kedua operan memiliki nilai yang tidak sama. | 5 != 2 (TRUE) <br> 5 != 5 (FALSE) |
|     Lebih besar      |   >    | Digunakan untuk membandingkan apakah operan pertama lebih besar nilainya dari operan kedua. | 5 > 2 (TRUE) <br> 5 > 5 (FALSE) <br> 2 > 4 (FALSE) |
|     Lebih kecil      |   <    | Digunakan untuk membandingkan apakah operan pertama lebih kecil nilainya dari operan kedua. | 5 < 2 (FALSE) <br> 5 < 5 (FALSE) <br> 2 < 4 (TRUE) |
| Lebih besar sama dengan |  >=  | Digunakan untuk membandingkan apakah operan pertama lebih besar atau sama nilainya dari operan kedua. | 5 >= 2 (TRUE) <br> 5 >= 5 (TRUE) <br> 2 >= 4 (FALSE) |
| Lebih kecil sama dengan |  <=  | Digunakan untuk membandingkan apakah operan pertama lebih kecil atau sama nilainya dari operan kedua. | 5 <= 2 (FALSE) <br> 5 <= 5 (TRUE) <br> 2 <= 4 (TRUE) |

## Operator Logika

Operator Logika digunakan untuk melakukan tes pada kondisi/ekspresi, apakah kondisi tersebut benar atau salah. Operator logika hanya akan menghasilkan nilai `TRUE` (jika benar) atau `FALSE` (jika salah). `TRUE` direpresentasikan oleh angka 1, sedangkan `FALSE` oleh angka 0.

Operator-operator logika dalam bahasa C adalah sebagai berikut.

|    Operator    | Simbol |                      Keterangan                      |       Nilai Kebenaran       |
|:--------------:|:------:|:----------------------------------------------------:|:---------------------------:|
|  Logical NOT   |   !    | Operator NOT digunakan untuk membalikkan kondisi, TRUE menjadi FALSE dan FALSE menjadi TRUE. | !1 = 0 <br> !0 = 1 |
|  Logical AND   |  &&    | Operator AND akan menghasilkan nilai TRUE jika kedua operan mempunyai nilai TRUE. | 1 && 1 = 1 <br> 0 && 1 = 0 <br> 1 && 0 = 0 <br> 0 && 0 = 0 |
|  Logical OR    |  \|\|  | Operator OR akan menghasilkan nilai TRUE jika salah satu operan mempunyai nilai TRUE. | 1 \|\| 1 = 1 <br> 0 \|\| 1 = 1 <br> 1 \|\| 0 = 1 <br> 0 \|\| 0 = 0 |

Operator logika pada umumnya digunakan bersamaan dengan operator relasional untuk melakukan tes pada ekspresi yang berhubungan dengan kebenaran suatu kondisi. Penggunaan paling umum adalah untuk melakukan percabangan (akan dipelajari di bagian selanjutnya).

contoh :
```c
int a, b, c, d;  
a = 11;  
b = 24;  
c = 11;  
d = ((a == c) && (b > a));               // 1 (TRUE)  
d = ((a >= b) || (a < c));               // 0 (FALSE)  
d = ((b != b) || (b > c)) && (c == a);   // 1 (TRUE) 
```