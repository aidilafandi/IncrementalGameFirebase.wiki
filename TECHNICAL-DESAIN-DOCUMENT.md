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