# Incremental Game

## Content version history

| Time       | Ver | Author | Changes          |
|------------|-----|--------|------------------|
| 02-12-2021 | 0.1 | Naufal | Initial Document |
| 05-12-2021 | 0.2 | Naufal | Added Technical Overview |
|            |     |        |                  |
|            |     |        |                  |
|            |     |        |                  |
|            |     |        |                  |
|            |     |        |                  |

## Table of Contents

[1. Introduction](#1-introduction)

[1.1 Purpose & Objective](#11-purpose--objective)

[1.2 Project Scope](#12-project-scope)

[2. Technical Overview](#2-technical-overview)

[2.1 Target System Requirements](#21-target-system-requirements)

[2.2 Tools Used](#22-tools-used)

[2.3 Engines & Middleware](#23-engines--middleware)

[2.4 File Format](#24-file-format)

[2.5 Technical Code](#25-technical-code)

## 1. Introduction

Incremental Game adalah sebuah game *idle-clicker* dimana pemain melakukan sebuah aksi yaitu *click* untuk mendapatkan resource berupa *gold*. *Gold* yang didapatkan pemain dapat digunakan untuk melakukan *upgrade* hingga memudahkan pemain untuk mengumpulkan *gold* lebih cepat. 

### 1.1 *Purpose & Objective*

Incremental Game ditujukan untuk pemain yang memiliki sedikit waktu luang namun ingin selalu memiliki *progress* dalam permainan tersebut. Tujuan utama permainan ini yaitu untuk mengumpulkan *gold* sebanyak-banyaknya. Dengan mengumpulkan cukup *gold*, pemain dapat membuka *upgrade* seperti menambah jumlah *gold* yang didapatkan per *click* dan *auto-clicker* agar mendapatkan sejumlah *gold* secara otomatis per selang waktu.

### 1.2 Project Scope

Pada game ini akan diimplementasikan fitur-fitur sebagai berikut:

- objek "Coin" yang clickable
- tombol *upgrade* menambah rate *gold* per *click*
- tombol *upgrade* auto-clicker
- local dan cloud save data

## 2. Technical Overview

### 2.1 Target System Requirements

- Platform/OS: *Android 4.1 API Level 16 or above*
- RAM: *512MB or greater*

### 2.2 Tools Used

| Users | Tool | Uses |
|------------|-----|----|
| Programmer | Java SDK |  |
| Programmer | Unity | 2018.3.3f1 |
| Programmer | Firebase | Storage |

### 2.3 Engines & Middleware

*Game* akan dibuat menggunakan Unity2D. Penyimpanan *cloud save* dan *event analytics* akan  menggunakan *API Firebase* dari *Google*.

### 2.4 File Format

| Assets | .png | In-game images |
|------------|-----|----|
| Scripts | .cs | Game scripts |

### 2.5 Technical Code

| Platform | Android |
|------------|-----|
| Programming Languages | C# |

## 3. Technical Feature

### Feature 1

### Feature 2

### Feature 3

## 4. Technical Design

### Class Diagram

insert image

### Activity Diagram

insert image

## 5. Administrative Data

### Database

## 6. Reusable Codes

## 7. Other Notes