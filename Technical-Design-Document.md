Welcome to the Firebase-Implementation wiki!

***
# Technical Design Document

# [Incremental Game]

**Content Version History**

| Time| Ver| Author| Changes|
| ------------- |:-------------:| -----:|---|
| 3 Oktober 2021     | 0.1 | Muhamad Hariyanto| create document |

## **1. Intorduction**
Incremental Game adalah game yang biasa juga disebut clicker game. Pada game ini player diharuskan untuk memainkan game dengan cara sederhana yaitu dengan _tap_ pada _coin_ yang tersedia untuk mengumpulkan score sebanyak-banyaknya. Game ini sudah mengimplementasikan firebase, jadi progress dari player akan tersimpan.
### 1.1 Purpose & Objective
Incremental Game berupa game casual, game ini targetkan pada player yang ingin bermain game pada waktu-waktu luang. 
Tujuan utama dalam game ini adalah mengumpulkan score sebanyak-banyaknya dengan cara tap pada layar untuk mendapatkan score dan player dapat mengupgrade score yang didapat dengan unlock dan menaikan level resource yang ada.
### 1.2 Project Scope
Game Incremental ini mengimplementasikan fitur-fitur berikut :
* Terdapat Auto Collect-System
* Fitur Upgrade level
* Fitur Unlock resource
* Fitur achievement
* Fitur penyimpanan local dan cloud

## **2. Technical Overview**
### 2.1 Target System Requirements
Platform/OS: Android 4.1 API level 16

RAM: 512MB
### 2.2 Tools Used
| Users| Tools| Ver|
| ------------- |:-------------:| -----:|
| Prog     | Unity| ver 2018.3.3f1 |
| Prog      | Java SDK      |   ver 1.8.0_152 |
| Prog | Firebase      |    ver 8.3 |

### 2.3 Engines & Middleware
Game ini akan dibuat menggunakan Unity2D game engine. Selanjutnya untuk membuatnya menjadi cloud storage, akan menggunakan layanan Firebase.

### 2.4 File Format
| File Types       | Extension           | Description  |
| ------------- |:-------------:| -----:|
| Assets      | .png | Image used in game |
| Code Script      | .cs     |   Game Script |

### 2.5 Technical Code
**2.5.1 Technical Specification**
| Platform:        | Android Mobile |
| ------------- |:-------------:|
| Programming-Language     | C# |

## 3. Technical Feature
### 3.1 Auto Collect-System
Setiap detiknya pemain akan mendapatkan sejumlah gold yang jumlahnya terdapat pada gold / second.

**3.1.1 Pembuatan fungsi CollectPerSecond()**
: Pada GameManager akan dibuat fungsi CollectPerSecond(), yang mana akan menambahkan jumlah variabel gold yang telah dideklarasikan sebagai variabel double kemudian menampilkannya. Fungsi ini dipanggil pada saat update() agar selalu terpanggil setiap saat.

**3.1.2 Solution 2 - PlayerPref dan IEnumerator**
: Variabel dideklarasikan dengan PlayerPref kemudian membuat fungsi dengan IEnumerator yield wait 1 second. Kemudian panggil fungsi ini pada fungsi update.

**3.1.3 Selected Implementation**
: Fungsi CollectPerSecond() akan digunakan pada game. Pada GameManager fungsi ini akan dipanggil setiap satu detik, untuk menambahkan sejumlah gold pada jumlah gold milik pemain.

### 3.2 Upgrade Level
Upgrade Level agar player dapat mendapatkan jumlah gold yang didapatkan setiap detiknya.

**3.2.1 Menyediakan button untuk Upgrade Level**
: Membuat button, kemudian buat fungsi untuk memeriksa apakah jumlah gold mencukupi untuk upgrade level. Dan jika jumlah cukup, maka saat button diclick akan upgrade level.

**3.2.2 Solution 2 - Button yang mucul hanya saat Gold cukup**
: Membuat fungsi untuk memeriksa apakah jumlah gold saat ini, kemudian jika jumlah gold mencukupi, maka akan menampilkan button upgrade level dengan cara GameObject.SetActive(True) dan GameObject.SetActive(False) saat jumlah gold < jumlah minimal gold untuk upgrade.

**3.2.3 Selected Implementation**
: Membuat button yang tersedia setiap saat dan dapat diclick saat jumlah mencukupi merupakan solusi yang tepat, karena lebih praktis dan lebih ramah secara UI kepada player.

### 3.3 Unlock Resource
Membuat config untuk menambahkan sistem Unlock ketika Resource UI diclick pada waktu resource belum di-unlock. 

**3.3.1 Menyediakan button untuk Upgrade Level**
: Pembuatan fungsi UnlockResource, untuk memeriksa apakah jumlah gold cukup melakukan unlock resource. Dengan menggunakan if, memeriksa jika TotalGold > UnlockCost. Kemudian menampilkan resource selanjutnya jika TotalGold menncukupi untuk unlock.

**3.3.2 Pembuatan if yang diletakan pada update()**
: Membuat fungsi if yang semua pemeriksaan apakah TotalGold > UnlockCost nya dilakukan semua pada fungsi update.

**3.3.3 Selected Implementation**
: Dengan penggunaan pembuatan function UnlockResource dirasa lebih praktis dan lebih baik, jadi code yang terdapat pada fungsi update() tidak terlalu padat.

### 3.4 Penyimpanan
Menyimpan jumlah gold, resource, dan level dari player.

**3.4.1 Penyimpanan secara cloud dengan firebase**
: Membuat project firebase pada console, merubah rules menjadi allow read, write; agar semua player dapat mengakses secara public. Import dengan using Firebase.Storage; , kemudian buat function untuk load data dari cloud dan function upload to cloud.

**3.4.2 Penyimpanan secara local dengan PlayerPref**
: Menyimpan variabel pada local dengan menggunakan PlayerPref dengan cara PlayerPref.SetInt(“ ”); , kemudian load variabel dari local dengan cara PlayerPref.GetInt(“ “);.

**3.4.3 Selected Implementation**
: Implementasi yang dipilih adalah penyimpanan secara cloud dengan firebase. Penyimpanan dengan cara ini lebih aman dan terjaga secara real-time. Sedangkan penyimpanan dengan penggunaan PlayerPref dapat dengan mudah dimanipulasi.

## 4. Technical Design
### 4.1 Class Diagram
![Class Diagram](https://i.ibb.co/NVbV7ZB/class-diagram.png)

### 4.2 Activity Diagram
![Activity Diagram](https://cdn.discordapp.com/attachments/879597420420431913/903540323823788082/unknown.png)

## 5. Administrative Data
### 5.1 Server

| Item        | Value | Note|
| ------------- |:-------------:| -----:|
| Host IP      | - | - |
| Domain name      | -      |   - |
| Username | -      |   - |
| Password | - | - |

### 5.2 Database

| Item        | Value | Note|
| ------------- |:-------------:| -----:|
| Host IP      | - | - |
| Domain name      | - | - |
| Server Username | - | - |
| Server Password | - | - |
| DB Username| - | - |
| DB Password | - | - |

### 5.3 Other
| Item        | Value | Note |
| ------------- |:-------------:| -----:|
| Google Firebase Account      | muhamadhariyanto.2019@student.uny.ac.id, mentordga@gmail.com | Roles: Owner, Editor |
| Project ID      | dilo-incrementalgamefirebase     | - |
| Server Username | com.dilo.incrementalgame      | - |

## 6. Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada.

### 6.1 Modul
**6.1.1 Description**
: Modul ini digunakan untuk mengimplementasikan.Modul ini terdiri dari class bernama

**6.1.2 How To Use**

##7. Other Notes