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
Purpose & Objective.
2. **Technical Overview**
Target System Requirement,
Tools Used,
Engines & Middleware,
File Format,
Technical Code.
3. **Technical Feature**
Collect Per Second,
Tap To Earn Gold,
Upgrade Role / Level,
Gold Tambahan Untuk Level Tertentu,
Implementasi Firebase.
4. **Technical Design**
Class Diagram,
Activity Diagram.
5. **Administrative Data**
Server,
Database,
Other,
6. **Reusable Codes** 
#### 1. Introduction
</h1>Incremental game merupakan sebuah game casual dimana player memiliki tujuan untuk mengumpulkan gold sebanyak mungkin untuk meningkatkan progressnya didalam game. Player dapat men-tap / menyentuh koin untuk menghasilkan gold lebih banyak agar dapat memperkaya player.

***

1.1. **Purpose & Objective**
Game ini ditargetkan untuk pemain casual yang memainkan game di sela – sela aktifitas atau ketika pemain sedang bosan dan tidak tahu mau melakukan apa. Target utama dari game ini adalah mengumpulkan gold sebanyak mungkin dengan melakukan tap pada koin untuk mengupgrade ke role – role (unlock achievement) tertentu yang tersedia didalam game. Semakin tinggi role yang diraih, maka tambahan bonus gold per click / second juga akan semakin besar.

***
1.2. **Project Scope**
Pada game ini, di implementasikan fitur – fitur berikut :

*  Fitur collect per second untuk tambahan gold player.
*  Tap To Earn gold
*  Upgrade role / level
*  Tambahan gold untuk setiap role yang diraih
*  Implementasi firebase (save local / cloud )