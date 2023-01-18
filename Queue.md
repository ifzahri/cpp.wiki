# Queue

Queue adalah struktur data yang mirip dengan Stack. Perbedaan yang mencolok dibandingkan dengan Stack adalah menggunakan sistem FIFO (First In, First Out), dimana item atau elemen pertama yang ditambahkan ke dalam Queue akan menjadi item pertama yang dikeluarkan dari Antrian. Apabila menggunakan analogi, Queue dapat diibaratkan sebagai antrian pembeli untuk membeli makanan, dimana yang pertama mengantre akan menjadi yang pertama mendapatkan makanan.

Dalam istilah software, Queue adalah sebuah aturan atau koleksi elemen yang diatur secara linear atau barisan, seperti yang digambarkan sebagai berikut:
![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/07/queue.jpg)

Queue memiliki dua ujung, yaitu "front" dan "rear" dari queue. Apabila queue dalam keadaan kosong, maka kedua pointer akan diatur menjadi -1 (dan item pertama pada queue akan memiliki indeks 0). "rear" pointer adalah posisi dimana elemen dimasukkan ke dalam queue, operasi ini "**enqueue**". Sedangkan "front" pointer adalah tempat dimana elemen dihilangkan dari queue, operasi ini disebut "**dequeue**". 

Apabila sebuah queue[SIZE] memiliki nilai "rear" pointer sebesar SIZE-1, maka dapat dikatakan queue itu penuh. Apabila nilai dari "front" adalah NULL, maka queue itu kosong.

## Operasi dasar pada Queue
Operasi-operasi yang dapat dilakukan pada Queue adalah sebagai berikut:
1. Enqueue

Enqueue melakukan penambahan item atau elemen pada queue. Setiap penambahan item itu terjadi pada belakang queue. Enqueue memiliki algoritma sebagai berikut:
* Melakukan pengecekan pada queue apabila penuh
* Apabila queue penuh, tampilkan informasi "Queue Penuh" dan hentikan operasi.
* Apabila queue tidak penuh, lakukan increment pada "rear"
* Tambahkan elemen pada lokasi yang ditunjuk oleh "rear"
* Return success

2. Dequeue

Dequeue melakukan penghapusan item atau elemen pada queue. Setiap penghapusan item itu terjadi pada depan queue. Dequeue memiliki algoritma sebagai berikut:
* Melakukan pengecekan pada queue apabila kosong
* Apabila queue kosong, tampilkan informasi "Queue Kosong" dan hentikan operasi.
* Apabila queue tidak kosong, akses elemen yang ditunjuk oleh "front"
* Lakukan increment pada "front" ke elemen yang ditunjuk
* Return success

3. isEmpty

isEmpty akan melakukan pengecekan queue apabila queue dalam keadaan kosong

4. isFull

isFull akan melakukan pengecekan queue apabila queue dalam keadaan penuh

5. peek

peek akan mengambil nilai yang ada di depan queue namun tidak melakukan modifikasi pada nilai tersebut

Ilustrasi

![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/07/illustration-of-inserting-and-deletion.jpg)
![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/07/EnQueue-operation.jpg)
![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/07/add-element-2-to-the-queue.jpg)
![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/07/add-element-3.jpg)
![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/07/DeQueue-operation.jpg)

## Implementasi program
