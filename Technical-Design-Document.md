# Incremental Game - Technical Design Document

## Changelog
| Time             | Ver   | Author | Changes                                                        |
|------------------|-------|--------|----------------------------------------------------------------|
| 5 November 2021  | 0.1.0 | Adrian | Initial Document                                               |
| 7 November 2021  | 0.1.0 | Adrian | Added Changelog, technical overview                            |
| 10 November 2021 | 0.1.0 | Adrian | Added technical feature, technical design, administrative data |

# 1. Introduction

Incremental game ini adalah sebuah casual idle game dimana player akan menumpulkan uang sebanyak mungkin. Player dapat menggunakan uang tersebut untuk membeli resources yang dapat digunakan untuk meng-generate uang lebih banyak.

## 1.1 Purpose & Objective

Incremental Game ini dibuat untuk pemain kasual yang tidak mempunyai waktu luang yang banyak, dikarenakan game ini dapat ditinggal untuk meng-generate uang.
Target utama dalam game ini lebih ke mengumpulkan uang sebanyak-banyaknya dan unlock achievement-achievement yang ada.

## 1.2 Project Scope

Pada game ini akan diimplementasikan sistem berikut:
- Sistem untuk collect uang menggunakan tap.
- Sistem untuk auto collect resource yang ada.
- Sistem untuk unlock dan upgrade resource.
- Sistem achievement untuk coin dan unlock resource.
- Sistem save ke local & cloud.
- Sistem analitik menggunakan firebase.

# 2. Technical Overview

## 2.1 Target System Requirements

**Platform/OS**: Android

**RAM**: 512 MB

## 2.2 Tools Used

| Users      | Tool     | Use                      |
|------------|----------|--------------------------|
| Programmer | Unity    | Unity Ver. 2018.3.3f1    |
| Programmer | Firebase | Firebase Unity SDK 8.5.0 |

## 2.3 Engines & Middleware

Game ini menggunakan Unity sebagai game engine dan firebase untuk cloud save dan juga analytic.

## 2.4 File Format

| Category | Format  | Use              |
|----------|---------|------------------|
| Sprites  | .png    | In-game sprites  |
| Script   | .cs     | Game script      |
| Prefab   | .prefab | Unity prefab     |
| Scene    | .unity  | Unity game scene |

## 2.5 Technical code

|                       |                |
|-----------------------|----------------|
| Platform:             | Android mobile |
| Programming Language: | C#             |

# 3. Technical Feature

## 3.1 Sistem tap collect & auto collect

Terdapat dua buah cara bagi player untuk mendapatkan uang, yaitu pertama dengan melalui tap screen dan kedua melalui passive income yang dihasilkan oleh resource. Jumlah uang yang didapat dari keduanya dapat berbeda.

### 3.1.1 Implementation 1

Terdapat satu value untuk tap collect, dan untuk auto collect sendiri output nya akan di hitung melalui output dari tap collect dikalikan dengan suatu multiplier.

### 3.1.2 Implementation 2

Terdapat dua value berbeda yang digunakan untuk tap dan auto collect. Setiap resource bisa menambahkan output ke salah satu collector saja, maupun keduanya langsung.

### 3.1.3 Selected Implementation

Implementasi yang diambil adalah implementasi 1 dikarenakan implementasi 1 lebih simple ketika dibandingkan dengan implementasi 2.

## 3.2 Sistem untuk achievement

Terdapat beberapa jenis achievement yang dapat dicapai oleh player. Saat ini terdapat dua tipe achievement, yaitu achievement ketika uang telah mencapai suatu value, dan achievement ketika player unlock suatu resource.

### 3.2.1 Implementation 1

Dalam modul achievement terdapat method yang dapat digunakan oleh modul lain untuk melakukan pengecekan achievement. Modul lain dapat memanggil method-method tersebut untuk mengecek apakah suatu achievement sudah terpenuhi.

### 3.2.2 Implementation 2

Setiap modul yang memberikan achievement akan memberikan signal berupa event yang akan dipanggil apabila modul tersebut telah melakukan suatu hal. Nantinya modul achievement akan mendengarkan dari event tersebut dan akan menentukan apakah achievement yang ada akan terpenuhi dari event tersebut.

### 3.2.3 Selected implementation

Implementasi yang diambil adalah implementasi 1 dikarenakan implementasi 1 lebih simple dibandingkan dengan implementasi 2.

# 4. Technical Design

## 4.1 Class diagram

![Class Diagram](https://i.ibb.co/dg099HM/Incremental-Game-Firebase-Class-Diagram-drawio.png)

## 4.2 Activity diagram

![Activity Diagram](https://i.ibb.co/cb9xqhQ/Incremental-Game-Firebase-Activity-Diagram-drawio.png)

# 5. Administrative data

## 5.3 Firebase & Git

| Item             | Value                       | Note                    |
|------------------|-----------------------------|-------------------------|
| Firebase Account | adriankaiser.rian@gmail.com | Firebase account mail   |
| Github           | Adrian Kaiser               | Github repository owner |

