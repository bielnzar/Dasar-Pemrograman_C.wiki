# String

## Apa itu String?
- String adalah kumpulan karakter (huruf, angka, atau simbol) yang disimpan dalam bentuk array.
- Contoh: `"Arduino"` adalah string yang terdiri dari karakter `'A'`, `'r'`, `'d'`, `'u'`, `'i'`, `'n'`, `'o'`.
- Dalam bahasa C, string selalu diakhiri dengan karakter khusus `\0` (null terminator).

## Cara Membuat String

Ada beberapa cara untuk membuat string:

1. Dengan tanda kutip ganda :
```c
char pesan[] = "Halo Dunia";
```

2. Dengan array karakter eksplisit :
```c
char pesan[12] = {'H', 'a', 'l', 'o', ' ', 'D', 'u', 'n', 'i', 'a', '\0'};
```

# Fungsi

## Pengenalan Fungsi

Fungsi adalah sebuah **kumpulan statement** untuk melakukan tugas spesifik, yang bisa membutuhkan *input* ataupun tidak, untuk menghasilkan *output* yang sesuai.

Secara umum, fungsi dibedakan menjadi dua, yakni fungsi Standard Library dan fungsi yang dibuat pengguna. Fungsi Standard Library adalah fungsi bawaan yang telah disertakan dalam library standar, misal fungsi `printf()`, `scanf()` yang ada di dalam library `<stdio.h>`. Sedangkan fungsi yang dibuat oleh pengguna *(user-defined)* adalah fungsi yang sengaja dibuat oleh pengguna untuk memenuhi keperluan pengguna dalam membuat program.

## Mengapa Kita Perlu Fungsi?

Fungsi sangat penting karena:

1. **Menghindari Pengulangan Kode** : Jika ada tugas yang sering diulang, kita cukup menulisnya sekali dalam fungsi.
2. **Mempermudah Debugging** : Jika ada masalah, kita hanya perlu memeriksa fungsi tertentu tanpa harus membaca seluruh program.
3. **Modularitas** : Program menjadi lebih terstruktur dan mudah dibaca.

## Cara membuat fungsi

Sebelum fungsi dapat digunakan dan bisa dipanggil, perlu dilakukan pendefinisan terlebih dahulu. **Pendefinisian** ditujukan untuk mendefinisikan apa yang fungsi tersebut lakukan ketika fungsi tersebut dipanggil.

Berikut adalah sintaks untuk melakukan pendefinisan fungsi:
```c
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...) {
    // Kode yang akan dijalankan
}
```
`<return_type>`: Tipe data yang dikembalikan oleh fungsi (misalnya **int**, **float**, atau **void** jika tidak mengembalikan nilai).

`<nama_fungsi>`: Nama unik untuk fungsi tersebut.

`<parameter>`: Input yang diberikan ke fungsi (opsional).

Berikut adalah contoh fungsi untuk mencetak string **"Aku Sebuah Fungsi."**:
```c
void cetak()
{
    printf("Aku Sebuah Fungsi\n");
}
 
int main()
{
    cetak();
    return 0;
}
```

## Prototipe Fungsi

Selain mendefinisikan fungsi langsung, kita juga bisa mendeklarasikan fungsi terlebih dahulu sebelum mendefinisikannya. Ini disebut **prototipe fungsi**.

Untuk menuliskan prototipe fungsi, sintaksnya sebagai berikut:
```c
// Deklarasi
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...);
```

Contoh kode program menggunakan prototipe fungsi:
```c
// Prototipe Fungsi
void cetak();
 
int main()
{
    cetak();
    return 0;
}
 
// Definisi Fungsi cetak()
void cetak()
{
    printf("Aku Sebuah Fungsi\n");
}
```

## Parameter Fungsi

**Parameter** pada fungsi bersifat layaknya input yang diberikan kepada sebuah fungsi. Jumlah parameter pada sebuah fungsi bisa dibuat sebanyak-banyaknya sesuai kebutuhan.

Penulisan parameter fungsi sama dengan pendefinisian variabel dan tiap parameter dipisahkan oleh operator `(,)`.

```c
<tipe_data> <nama_parameter_1> , <tipe_data> <nama_parameter_2>, ...
```

Contoh:
```c
#include <stdio.h>

// Fungsi dengan parameter
void cetakPesan(char pesan[]) {
    printf("%s\n", pesan);
}

void tambahkan(int a, int b) {
    int hasil = a + b;
    printf("Hasil: %d\n", hasil);
}

int main() {
    cetakPesan("Halo, dunia!");
    tambahkan(5, 7);
    return 0;
}
```

## Pemanggilan Fungsi

Untuk memanggil fungsi, dilakukan dengan menulis nama fungsinya diikuti dengan tanda `()`. Apabila fungsi tersebut memiliki parameter maka di dalam tanda `()` dituliskan nilai/variabel/objek untuk dijadikan yang kita sebut dengan argumen dan dipisahkan tiap argumen dengan operator `,`. Argumen-argumen yang dimasukkan harus sesuai dengan tipe data parameter fungsinya.

Contoh pemanggilan fungsi:

```c
int main()
{
    cetak();
    tambahkan(2,5);
    cetak("Halo, dunia");
}
```

## Nilai *return* Fungsi

Jika kita menginginkan fungsi yang kita jalankan menghasilkan sebuah nilai atau sederhananya menghasilkan sebuah output, kita bisa menambahkan keyword `return` dan mendefinisikan return type dari fungsi tersebut. Fungsi yang memiliki return type bukan `void` pasti memiliki return value. Nilai yang dikembalikan oleh fungsi tersebut memiliki tipe data yang bersesuaian dengan return type-nya.

Saat menemui statement `return` pada fungsi, maka fungsi tersebut akan berhenti dari titik dimana `return` tersebut terdapat, kemudian kembali ke bagian kode yang memanggil fungsi tersebut.

Misal kita ingin mendapatkan hasil dari penjumlahan dua bilangan menggunakan fungsi bernama `jumlah()`.

```c
#include <stdio.h>
 
int jumlah(int a, int b);
 
int main()
{
    int x = 2, y = 3, hasil;
    hasil = jumlah(x, y);
    printf("%d\n", hasil);
    return 0;
}
 
int jumlah(int a, int b)
{
    int hasil = a;
    hasil += b;
    return hasil;
}
```
