#  Technical Design Document
#   [Incremental Game]

## Content version history
| Time            | Ver           | Author              | Changes                                                                      |
| -------------   |:-------------:|:-------------:      |--------------------------------------------------------------------------:   |
| 12-09-2021      | 0.0           | Adi Wibowo          | Implementasi Incremental Game                                                |
| 30-09-2021      | 1.1           | Adi Wibowo          | Implementasi Local Save                                                      |
| 01-09-2021      | 1.2           | Adi Wibowo          | Implementasi Cloud Save                                                      |

## 1	Introduction

Incremental Game merupakan sebuah clicker games di mana player melakukan tindakan sederhana seperti mengklik tap-area atau layar berulang kali dan memberikan reward kepada player seperti gold coin. Game ini mengimplementasikan konsep local save dan cloud save di Firebase.

### 1.1	Purpose & Objective

Incremental Game ditargetkan untuk pemain penggemar game clickers agar dapat dimainkan di sela-sela aktifitas para pemain. Target utama dalam game ini adalah untuk meng-upgrade resource pemain. Pemain hanya dapat meng-click button gold dan dapat meng-upgrade resource tersebut.

### 1.2	Project Scope

Pada game ini akan diimplementasikan fitur-fitur berikut: 
•	Tap-Area
•	Upgrade resource
•	Save/Load Data game dengan Firebase(cloud)

## 2	Technical Overview

### 2.1	Target System Requirements

Platform/OS: Android 4.1 API level 16

RAM: 512MB

### 2.2	Tools Used

| Users           | Tool               | Use          
| -------------   |:------------------:|:-------------:       |
| Adi Wibowo      | Java SDK           | JDK_v17 and JRE_v17  |       
| Adi Wibowo      | Unity              | 2018.4.36f1          |
| Adi Wibowo      | Firebase_Unity_SDK | 8.3.0                |

### 2.3	Engines & Middleware

Game ini dibuat menggunakan Unity2D Engine. Game ini memiliki beberapa komponen seperti button, tap area menggunakan fitur UI dan object pada unity untuk mempermudah pengerjaan.

### 2.4	File Format
|      -          |          -         |        - 
| -------------   |:------------------:|:-------------:       |
| Assets          | .png               | Gambar / Icon        |       
| Code Script     | .cs                | Script Game          |



### 2.5	Technical Code

**2.5.1	Technical specification**

|      -                   |          -         | 
| -------------            |:------------------:|
| Platform:                | Android            |       
| Programming Language     | Mobile             |

## 3	Technical Feature

### 3.1	Tap Area

Penjelasan fitur dan problem yang dihadapi, dan solusinya

Pada game incremental memiliki sebuah area yang dibuat untuk men-tap agar mendapatkan coin atau rewards.
**3.1.1	Solution 1 ** 

Dibuat sebuah panel khusus untuk menjadi tempat tap.

**3.1.2	Solution 2**

**3.1.3	Selected Implementation**

Membuat panel khusus sebagai tap area, nantinya panel ini akan disatukan dengan game object coin sebagai tempat tap-area

**3.2	Upgrade Resource**

Penjelasan fitur dan problem yang dihadapi, dan solusinya

Upgrade resource merupakan fitur untuk meng-upgrade resource player agar mendapatkan poin lebih saat di tap ataupun idle.

**3.2.1	Solution 1  **

Membuat panel untuk menyimpan tombol upgrade. Button ini dibuat dari fitur unity game object UI

**3.2.2	Solution 2**

**3.2.3	Selected Implementation**

Membuat panel baru untuk menyimpan tombol upgrade. Panel ini memiliki fungsi untuk memisahkan UI game seperti tap-area dan dan upgrade resource.

## 4	Technical Design

### 4.1	Class Diagram

![Class Diagram](https://github.com/adiwibowo03/Implementasi-Firebase-Sederhana/blob/save/load-user-progress-(local)-(step-1)/class.png)

### 4.2	Activity Diagram

![Activity Diagram](https://github.com/adiwibowo03/Implementasi-Firebase-Sederhana/blob/save/load-user-progress-(local)-(step-1)/Untitled%20Diagram.drawio%20(1).png)

## 5	Administrative Data

To Be Inform.....

## 6	Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada.

**6.1	User Data Manager**

**6.1.1	Description**

Modul ini digunakan untuk mengimplementasikan Save & load data. Jika player ingin keluar dari game maka akan ter-save, lalu jika player ingin memainkan ulang game tersebut maka data player akan diload sesuai dengan hasil save yang terakhir dimainkan.

Modul class tersebut Bernama UserDataManager.cs

**6.1.2	How to Use**

Jika ada class yang ingin men-save sebuah progress game yang dimainkannya maka class UserDataManager pada atrribute class tersebut akan terpanggil method save untuk melakukan saving pada progress game tersebut.


## 7	Other Notes

Notes lain yang perlu dicatat dalam project yang ada.
