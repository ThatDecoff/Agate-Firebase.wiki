# Incremental Game - Technical Design Document

## Changelog

| Time            | Ver   | Author | Changes                             |
|-----------------|-------|--------|-------------------------------------|
| 5 November 2021 | 0.1.0 | Adrian | Initial Document                    |
| 7 November 2021 | 0.1.0 | Adrian | Added Changelog, technical overview |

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

## 3.1 <Feature>

### 3.1.1 <Feature breakdown>

# 4. Technical Design

## 4.1 Class diagram

## 4.2 Activity diagram

# 5. Administrative data

