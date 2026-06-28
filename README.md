# 🎓 Pemrograman Berorientasi Objek (Object-Oriented Programming)

Repositori ini berisi kumpulan kode sumber, tugas, proyek, dan materi kuliah untuk mata kuliah **Pemrograman Berorientasi Objek (PBO)** semester [Isi Semester, misal: Ganjil 2026/2027].

---

## 📌 Informasi Kuliah
* **Nama Mata Kuliah:** Pemrograman Berorientasi Objek
* **Kode MK:** [Isi Kode MK, misal: IF-1234]
* **Dosen Pengampu:** [Nama Dosen Pengampu]
* **Program Studi:** [Nama Prodi, misal: Teknik Informatika]
* **Bahasa Pemrograman:** [Isi Bahasa, misal: Java / C++ / Python]

---

## 🎯 Tujuan Pembelajaran
Mata kuliah ini bertujuan untuk membekali mahasiswa dengan pemahaman mendalam tentang paradigma pemrograman berbasis objek. Fokus utamanya adalah bagaimana merancang perangkat lunak yang *reusable*, *maintainable*, dan *scalable* menggunakan pilar-pilar OOP.

---

## 📑 Materi Utama (Konsep PBO)
Di dalam repositori ini, kamu akan menemukan implementasi dari konsep-konsep inti OOP berikut:

1. **Class & Object**: Representasi cetak biru (blueprint) dan instansiasinya.
2. **Encapsulation (Enkapsulasi)**: Pembatasan akses data menggunakan *access modifiers* (`private`, `protected`, `public`) serta *getter* dan *setter*.
3. **Inheritance (Pewarisan)**: Mekanisme penurunan sifat dari *superclass* ke *subclass*.
4. **Polymorphism (Polimorfisme)**: Kemampuan objek mengambil banyak bentuk melalui *method overloading* dan *method overriding*.
5. **Abstraction (Abstraksi)**: Penyembunyian detail implementasi menggunakan *Abstract Class* dan *Interface*.

---

## 📂 Struktur Direktori

```text
├── 01-Dasar-PBO/           # Pengenalan Class, Object, & Atribut
├── 02-Enkapsulasi/         # Implementasi Setter, Getter, & Constructor
├── 03-Pewarisan/           # Contoh Inheritance (Is-A Relationship)
├── 04-Polimorfisme/        # Contoh Overloading & Overriding
├── 05-Abstraksi/           # Penggunaan Abstract Class & Interface
├── Tugas/                  # Kumpulan Tugas Mingguan
│   ├── Tugas-1/
│   └── Tugas-2/
└── Proyek-Akhir/           # Source code untuk Project Akhir / UAS

---

## 📝 Daftar Tugas & Praktikum Mingguan

Berikut adalah rincian materi dan tugas yang dikerjakan pada setiap pertemuan, sesuai dengan struktur folder di repositori ini:

### 📁 [Pertemuan_2](Pertemuan_2/) - Pengenalan Class & Object
* **Topik:** Membuat class pertama, instansiasi objek, dan penggunaan atribut dasar.
* **Tugas/Praktikum:** Membuat sistem *blueprint* sederhana (misal: Class `Mahasiswa` atau `Mobil`) lengkap dengan method cetak data.
* *Catatan:* Folder ini menyertakan konfigurasi `venv` (Virtual Environment).

### 📁 [Pertemuan_3](Pertemuan_3/) - Method & Constructor
* **Topik:** Implementasi constructor (`__init__` pada Python) untuk inisialisasi objek dan manipulasi data lewat method.
* **Tugas/Praktikum:** Membuat simulasi akun bank sederhana dengan fitur simpan dan tarik tunai.

### 📁 [Pertemuan_4](Pertemuan_4/) - Enkapsulasi (Encapsulation)
* **Topik:** Menyembunyikan data menggunakan *private/protected attributes* serta membuat fungsi *getter* dan *setter*.
* **Tugas/Praktikum:** Membatasi akses langsung pada variabel sensitif (seperti password atau saldo) agar tidak bisa diubah sembarangan dari luar class.

### 📁 [Pertemuan_5](Pertemuan_5/) - Pewarisan (Inheritance)
* **Topik:** Menurunkan sifat dan perilaku dari *Parent Class* ke *Child Class* untuk efisiensi kode.
* **Tugas/Praktikum:** Membuat sistem hierarki kendaraan (Parent: `Kendaraan`, Child: `Mobil` dan `SepedaMotor`).

### 📁 [Pertemuan_6](Pertemuan_6/) - Polimorfisme (Polymorphism)
* **Topik:** Menggunakan method dengan nama yang sama namun memiliki perilaku yang berbeda (*Method Overriding*).
* **Tugas/Praktikum:** Membuat sistem perhitungan luas/keliling untuk berbagai bentuk geometri (Lingkaran, Persegi, Segitiga) menggunakan satu fungsi pemicu yang sama.

### 📁 [Pertemuan_7](Pertemuan_7/) - Abstraksi (Abstraction)
* **Topik:** Membuat *Abstract Class* dan *Abstract Method* sebagai kerangka kerja wajib bagi class turunan.
* **Tugas/Praktikum:** Implementasi sistem pembayaran (Metode: `TransferBank`, `E-Wallet`) yang wajib mengimplementasikan method `proses_pembayaran()`.
