## INCREMENTAL GAME
### Conten Version History
|Time          |Ver.| Author	|Changes               |
---------------|----|-----------|----------------------|
|09 - 09 - 2021|0.0 | Aidil	|Initial Prototype Game|
|30 - 09 - 2021|0.1 | Aidil	|Implementasi Firebase |
|02 - 10 - 2021|0.2 | Aidil	|Playtesting           |
|03 - 10 - 2021|0.3 | Aidil	|Game Rilis            |
### Table Of Content
**Content Version History**
1. **Introduction**
<br>Purpose & Objective.</br>
2. **Technical Overview**
<br>Target System Requirement</br>
<br>Tools Used</br>
<br>Engines & Middleware</br>
<br>File Format</br>
<br>Technical Code</br>
3. **Technical Feature**
<br>Collect Per Second</br>
<br>Tap To Earn Gold</br>
<br>Upgrade Role / Level</br>
<br>Gold Tambahan Untuk Level Tertentu</br>
<br>Implementasi Firebase</br>
4. **Technical Design**
<br>Class Diagram</br>
<br>Activity Diagram</br>
5. **Administrative Data**
<br>Server</br>
<br>Database</br>
<br>Other</br>
6. **Reusable Codes**
<br></br> 
#### 1. Introduction
Incremental game merupakan sebuah game casual dimana player memiliki tujuan untuk mengumpulkan gold sebanyak mungkin untuk meningkatkan progressnya didalam game. Player dapat men-tap / menyentuh koin untuk menghasilkan gold lebih banyak agar dapat memperkaya player.
<br></br>

1.1 **Purpose & Objective**
<br>Game ini ditargetkan untuk pemain casual yang memainkan game di sela – sela aktifitas atau ketika pemain sedang bosan dan tidak tahu mau melakukan apa. Target utama dari game ini adalah mengumpulkan gold sebanyak mungkin dengan melakukan tap pada koin untuk mengupgrade ke role – role (unlock achievement) tertentu yang tersedia didalam game. Semakin tinggi role yang diraih, maka tambahan bonus gold per click / second juga akan semakin besar.</br>
<br></br>

1.2 **Project Scope**
<br>Pada game ini, di implementasikan fitur – fitur berikut :</br>
*  Fitur collect per second untuk tambahan gold player.
*  Tap To Earn gold
*  Upgrade role / level
*  Tambahan gold untuk setiap role yang diraih
*  Implementasi firebase (save local / cloud )
<br></br>
#### 2. Technical Overview
2.1. **Target System Requirement**
*  Platform / OS : Android 4.1 API Level
*  RAM : 512 MB
<br> </br>
<br> </br>
2.2. **Tool Used**
<br></br>

|   Users	|        Tool           |	Use        |
|---------------|-----------------------|------------------|
|Programmer	|Firebase SDK	        |Firebase SDK 8.3.0|
|Programmer	|Android JDK	        |OpenJDK 1.8.0_152 |
|Programmer	|Unity	                |Ver. 2018.3.3f1   |
|Programmer	|API Compatibility Level|.NET 4x           |
|Programmer	|Build System	        |Gradle            |

2.3. **Engines & Middleware**
<br></br>
Game dibuat dengan menggunakan game engine Unity 2D dan tidak diterapkan physic didalam game.
<br></br>
<br></br>
2.4. **File Format**
<br></br>
|Assets	 |.png	|Image | Used In Game |
---------|------|------|--------------|
|Script  |Code	|.cs   | Game Script  |
|Font	 |.tff	|Font  | Used In Game |

2.5. **Technical Code**
<br></br>

2.5.1. Technical Specification
|Platform	        |Android Mobile|
------------------------|--------------|
|Programming Languange	|C#            |
#### 3. Technical Feature
3.1. **Collect Per Second**
<br>Fitur collect per second adalah fitur penambahan gold per detik untuk player, semakin tinggi role achievement yang diperoleh player maka nilai penambahan gold per detik akan semakin besar. Problem yang ditemukan adalah fitur ini tidak berjalan sesuai dengan yang diharapkan.</br>
<br></br>

3.1.1. Implementasi fungsi pada Game Manager
<br>Penambahan fungsi CollectPerSecond dan Unscaled delta time pada method Update() untuk selalu mengeksekusi CollectPerSecond setiap detik.</br>
<br></br>

3.1.2. Membuat script baru untuk eksekusi fitur
<br>Penambahan berupa script baru yang digunakan sebagai pengeksekusi fitur Collect Per Second.</br>
<br></br>

3.1.3. Selected Implementation
<br>Implementasi fungsi CollectPerSecond pada method Update() di script Game Manager akan berguna sebagai pengeksekusi fitur penambahan gold setiap detik sehingga fitur dapat berjalan.</br>
<br></br>

3.2. **Tap To Earn Gold**
<br>Fitur tap to earn ini adalah fitur penambahan gold ketika player melakukan tap pada sprite coin yang ada didalam game. 1 kali tap akan dihitung penambahan gold sebanyak +2. Problem yang ditemukan adalah coin tidak bereaksi ketika di tap dan tidak ada penambahan gold.</br>
<br></br>

3.2.1. Implementasi RigidBody dan fungsi Tap to Collect
<br>Pada gameObject coin ditambahkan komponen RigidBody2D agar coin dapat bereaksi ketika di tap dan juga membuat script baru untuk menjalankan fungsi tap to collect.</br>
<br></br>

3.2.2. Membuat script baru untuk mengatur tap area
<br>Pada gameObject coin ditambahkan script baru yang mengatur batas tap area dari coin sehingga coin dapat berinteraksi dengan tap player dan menambahkan gold.</br>
<br></br>

3.2.3. Selected Implementation
<br>Penambahan komponen rigidbody2D pada gameObject Coin berguna agar coin dapat berinteraksi dengan sentuhan / tap player. Fungsi tap to collect berguna untuk penambahan gold sebanyak +2 ketika player melakukan tap pada gameObject coin.</br>
<br></br>

3.3. **Upgrade Role / Level**
<br>Fitur upgrade role / level ini adalah fitur peningkatan progress yang dijalani player. Dengan jumlah koin tertentu, player dapat melakukan upgrade ke role / level yang lebih tinggi. Tidak ditemukan problem pada proses pembuatan fitur ini.</br>
<br></br>

3.3.1. Penambahan kode pada beberapa script, button dan listeners
<br>Ditambahkan button dan listenersnya untuk pengeksekusi fitur upgrade level. Ada penambahan beberapa kode pada script ResourceController dan GameManager.</br>
<br></br>

3.3.2. Membuat script baru yang berfungsi sebagai pengeksekusi fitur
<br>Inherited script dari script GameManager yang berfungsi sebagai pengeksekusi fitur yang dibuat.</br>
<br></br>

3.3.3. Selected Implementation
<br>Penambahan button dan listeners berguna untuk player mengupgrade level dalam game. Penambahan beberapa kode pada beberapa script berguna untuk menjalankan eksekusi apabila player menekan button upgrade level tersebut.</br>
<br></br>

3.4. **Gold Tambahan Untuk Role Tertentu**
<br>Fitur role gold tambahan ini adalah fitur penambahan gold sesuai dengan role yang telah dicapai. Semakin tinggi role yang dicapai, maka tambahan gold yang didapat player juga akan semakin besar. Tidak ditemukan problem dalam proses pembuatan fitur ini.</br>
<br></br>

3.4.1. Penambahan kode pada beberapa script
<br>Ditambahkan kode baru pada script GameManager dan ResourceController yang digunakan sebagai eksekusi jumlah tambahan gold pada setiap role yang diraih.</br>
<br></br>

3.4.2. Membuat Inherited Script
<br>Inherited script dari script ResourceController yang berfungsi sebagai pengeksekusi fitur yang dibuat.</br>
<br></br>

3.4.3. Selected Implementation
<br>Dilakukan penambahan beberapa kode pada beberapa script karena berguna untuk menjalankan fungsi gold tambahan pada setiap jenis role tertentu yang telah diraih.</br>
<br></br>

3.5. **Implementasi Firebase**
<br>Fitur firebase ini adalah fitur untuk menyimpan semua data yang dilakukan didalam game, seperti game save dan analytic game report. Dalam proses implementasi, ditemukan problem pada aplikasi tidak bisa mengakses server cloud save.</br>
<br></br>

3.5.1. Melakukan Resolve
<br>Resolve berfungsi untuk merefresh dependacies pada unity.</br>
<br></br>

3.5.2. Membuat Force Resolve
<br>Force Resolve berfungsi untuk merefresh lengkap dependacies pada unity.</br>
<br></br>

3.5.3. Selected Implementation
<br>Ketika setelah melakukan force resolve, fungsi cloud save dapat berjalan normal dan data terekspor ke server firebase.</br>

#### 4. Technical Design
4.1. **Class Diagram**
![ClassDiagram](https://user-images.githubusercontent.com/90759395/136559690-a43761ea-eba9-43e4-aed5-7e6e14a3c86d.png)
<br></br>


4.2. **Activity Diagram**
<br></br>
![Activity Diagram](https://user-images.githubusercontent.com/90759395/136560564-b39b22ba-f9d8-45b1-93c9-82ec338a030d.png)
#### 5. Administrative Data
5.1. **Server**
|  Item	        |  Value	                           |  Note           |
----------------|------------------------------------------|-----------------|
|Host IP	|Tidak ada	                           |Tidak ada        |
|Domain Name	|aidil afandi-incremental-game.appspot.com |Storage Bucket   |
|Username	|aidilafandi83@gmail.com	           |Username Firebase|
------------------------------------------------------------------------------

5.2. **Database**
|Item	        |   Value	                             |    Note             |
----------------|--------------------------------------------|---------------------|
|Host IP	|Tidak ada	                             |   Tidak ada         |
||Domain Name	|aidilafandi-incremental-game.appspot.com    |   Storage Bucket    |
|Username	|aidilafandi83@gmail.com	             |   Username Firebase |
|DB Username	|Tidak ada	                             |   Tidak ada         |  
|DB Password	|Tidak ada	                             |   Tidak ada         |
------------------------------------------------------------------------------------
5.3. **Other**
|        Item	        |    Value	|    Note     |
------------------------|---------------|-------------|
|Google Store Account	|  Tidak ada	|  Tidak ada  |
|Apple Developer ID	|  Tidak ada	|  Tidak ada  |
|Username	        |  Tidak ada	|  Tidak ada  |
#### 6. Reusable Codes
Dalam project ini tidak ada Reusable Codes.