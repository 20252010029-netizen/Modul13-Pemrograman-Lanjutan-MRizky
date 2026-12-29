# Modul 13 - Pemrograman Lanjutan

Repository ini berisi kumpulan contoh program Python untuk mempelajari **variabel statis (class variable)** dan **variabel instance**. Materi ini dibuat sebagai tugas praktik Mata Kuliah Pemrograman Lanjutan.

## Informasi Pembuat

- **Nama:** M. Rizky Daemawan
- **Kelas:** Pemrograman Lanjutan
- **Materi:** Static Variable dan Instance Variable

## Tentang Project

Project ini memberikan contoh penggunaan:

- Variabel statis atau variabel milik kelas
- Variabel instance atau variabel milik objek
- Static method
- Class method
- Pembuatan dan pengelolaan objek
- Perhitungan statistik sederhana
- Input dan pilihan menu dari pengguna

## Struktur File

| Nama File | Penjelasan |
|---|---|
| `VariabelStatis.py` | Contoh dasar variabel statis pada class `Mobil` |
| `VariabelInstance.py` | Contoh variabel instance, yaitu data khusus untuk setiap objek |
| `AksesStaticVariable_InstanceVariable.py` | Contoh cara mengakses dan mengubah variabel statis serta variabel instance |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Contoh penggunaan static variable dan static method pada class `Kalkulator` |
| `Latihan.py` | Program sederhana untuk menambah buku dan menghitung jumlah serta rata-rata harga buku |
| `Tugas.py` | Sistem manajemen karyawan sederhana menggunakan class method |
| `StudiKasus.py` | Contoh penggunaan kelas, variabel statis, dan variabel instance pada data pegawai |

## Persyaratan

- Python versi 3
- Terminal atau Command Prompt
- Text editor, misalnya Visual Studio Code

Untuk memastikan Python sudah terpasang, buka terminal dan jalankan:

```bash
python --version
```

## Cara Menjalankan Program

1. Download atau clone repository ini.

```bash
git clone https://github.com/20252010029-netizen/Modul13-Pemrograman-Lanjutan-MRizky.git
```

2. Masuk ke folder project.

```bash
cd Modul13-Pemrograman-Lanjutan-MRizky
```

3. Jalankan salah satu file yang ingin dipelajari. Contoh:

```bash
python VariabelStatis.py
```

Atau jalankan file latihan dengan menu:

```bash
python Latihan.py
```

Untuk sistem manajemen karyawan:

```bash
python Tugas.py
```

## Konsep yang Dipelajari

### 1. Variabel Statis

Variabel statis adalah variabel milik class yang dibagikan oleh semua objek dari class tersebut.

```python
class Mobil:
    jumlah_roda = 4
```

Nilai `jumlah_roda` dapat digunakan oleh semua objek `Mobil`.

### 2. Variabel Instance

Variabel instance adalah variabel yang dimiliki secara khusus oleh setiap objek.

```python
def __init__(self, merek):
    self.merek = merek
```

Objek mobil yang satu dapat memiliki merek yang berbeda dengan objek mobil lainnya.

### 3. Static Method

Static method adalah method yang dapat dipanggil langsung melalui class tanpa membuat objek.

```python
@staticmethod
def hitung_luas_lingkaran(jari_jari):
    return Kalkulator.pi * jari_jari ** 2
```

### 4. Class Method

Class method bekerja pada class dan dapat mengubah variabel milik class.

```python
@classmethod
def tambah_karyawan(cls, karyawan):
    cls.jumlah_karyawan += 1
```

## Contoh Hasil

Contoh menjalankan `VariabelStatis.py`:

```text
4
4
```

Contoh menjalankan `Latihan.py`:

```text
Menu:
1. Tambah buku
2. Tampilkan statistik
3. Keluar
```

Program menampilkan menu dan menerima pilihan angka dari pengguna.

## Catatan untuk Pemula

- Jalankan file satu per satu agar lebih mudah memahami prosesnya.
- Perhatikan perbedaan antara `jumlah_buku` milik class dan `judul` milik objek.
- Penulisan nama class biasanya diawali huruf kapital.
- Perubahan pada variabel statis dapat memengaruhi semua objek.
- Perubahan pada variabel instance hanya memengaruhi objek tertentu.

## Lisensi

Project ini dibuat untuk tujuan pembelajaran dan praktik pemrograman.
