<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# eBuy: aplikasi e-commerce fashion

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

eBuy adalah antarmuka toko fashion dengan pengenalan, pendaftaran, beranda tren baru, daftar produk, pencarian dengan filter dan urutan harga, item tersimpan, serta area akun.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan produk contoh, bukan toko sungguhan.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Filter adalah bagian yang paling padat di aplikasi toko: merek, warna, potongan, gender, jenis produk, dan harga berebut ruang. Proyek ini melatih layar filter dan kerangka toko bertab di Flutter murni, tanpa paket tambahan.

## Fitur

**Belanja**
- Pengenalan dan pendaftaran.
- Beranda dengan tren baru.
- Daftar produk, pencarian, dan item tersimpan.

**Filter**
- Filter menurut merek, warna, potongan, gender, jenis produk, dan bahan.
- Rentang harga dan urutan dari termurah atau termahal.

**Akun**
- Data diri, buku alamat, pesanan, metode pembayaran, kartu hadiah, dan bantuan.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |

## Pengujian

Belum ada tes proyek.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/ebuy.git
cd ebuy
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
