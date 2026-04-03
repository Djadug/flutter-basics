## Nama : Nico Djadug Apriliano
## NIM	: 231240001426

##  Tugas Latihan 1 - Flutter Basics

### 1. Cara membuat project Flutter menggunakan terminal/cmd

Gunakan perintah berikut:

```
flutter create nama_project
```

Contoh:

```
flutter create aplikasi_pertama
```

---

### 2. Aturan dalam memberikan nama project Flutter

* Menggunakan huruf kecil semua
* Tidak boleh menggunakan spasi
* Menggunakan underscore (_) jika lebih dari satu kata
* Tidak diawali dengan angka

Contoh:

```
aplikasi_kasir
```

---

### 3. Folder khusus untuk platform tertentu

Flutter menyediakan beberapa folder:

* `android/` → untuk Android
* `ios/` → untuk iOS
* `web/` → untuk Web
* `windows/`, `linux/`, `macos/` → untuk Desktop

---

### 4. Fungsi folder `.dart_tool` dan `.idea`

* `.dart_tool` → menyimpan cache dan konfigurasi Dart
* `.idea` → konfigurasi project untuk IDE (Android Studio / IntelliJ)

---

### 5. Cara membuka project Flutter di Visual Studio Code

* Buka VS Code
* Klik **File → Open Folder**
* Pilih folder project Flutter

Atau melalui terminal:

```
code .
```

---

### 6. Pentingnya Android SDK

Android SDK diperlukan untuk:

* Menjalankan aplikasi Flutter di Android
* Melakukan build aplikasi Android

---

### 7. Mengatasi "Android Toolchain error"

Langkah-langkah:

1. Install Android Studio
2. Install Android SDK
3. Jalankan:

```
flutter doctor
```

4. Setujui lisensi:

```
flutter doctor --android-licenses
```

---

### 8. Menambahkan Android SDK Command-line tools

* Buka Android Studio
* Masuk ke **SDK Manager**
* Pilih tab **SDK Tools**
* Centang **Android SDK Command-line Tools**
* Klik **Apply**

---

### 9. Fungsi file `.gitignore`

File `.gitignore` digunakan untuk:

* Mengabaikan file/folder yang tidak perlu di-upload ke GitHub

Contoh:

```
build/
.dart_tool/
```

---

### 10. Pentingnya file `pubspec.yaml`

File ini berfungsi untuk:

* Mengatur dependencies (library)
* Mengatur assets (gambar, font)
* Konfigurasi project Flutter

---

### 11. Pengertian Widget

Widget adalah komponen utama dalam Flutter yang digunakan untuk membangun tampilan (UI).

Contoh widget:

* Text
* Button
* Column
* Row

---

### 12. Pewarisan (Inheritance) pada Widget

Contoh penggunaan inheritance:

```dart
class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Text("Hello");
  }
}
```

---

### 13. Peran MaterialApp

`MaterialApp` berfungsi sebagai:

* Root aplikasi
* Mengatur tema, routing, dan navigasi

---

### 14. Fungsi runApp

Digunakan untuk menjalankan aplikasi Flutter.

Contoh:

```dart
void main() {
  runApp(MyApp());
}
```

---

### 15. Fungsi Scaffold

`Scaffold` digunakan sebagai kerangka dasar tampilan aplikasi (layout utama).

---

### 16. Menambahkan AppBar dan Body

```dart
Scaffold(
  appBar: AppBar(
    title: Text("Judul"),
  ),
  body: Center(
    child: Text("Hello Flutter"),
  ),
)
```

---

### 17. Perbedaan Stateless dan Stateful Widget

| Stateless Widget | Stateful Widget |
| ---------------- | --------------- |
| Tidak berubah    | Bisa berubah    |
| Static           | Dynamic         |

---

### 18. Alasan Stateful memiliki state internal

Karena dapat menyimpan data yang bisa berubah selama aplikasi berjalan.

---

### 19. Contoh Stateless Widget

```dart
class MyText extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Text("Hello Flutter");
  }
}
```

---

### 20. Contoh Stateful Widget

```dart
class Counter extends StatefulWidget {
  @override
  _CounterState createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;

  void tambah() {
    setState(() {
      count++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text("$count"),
        ElevatedButton(
          onPressed: tambah,
          child: Text("Tambah"),
        )
      ],
    );
  }
}
```

**Alasan menggunakan Stateful Widget:**
Karena data (`count`) dapat berubah saat tombol ditekan.

---
