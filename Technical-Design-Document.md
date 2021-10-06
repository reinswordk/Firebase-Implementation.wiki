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



