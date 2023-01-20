# Tree

Binary Tree atau Binary Search Tree atau bisa disingkat Tree adalah salah satu struktur data yang fundamental dan lumrah digunakan di dalam ilmu komputer. Berbeda dengan linked list, array, stack, dan queue, Tree secarad esain memiliki desain yang tidak linear (tidak berbaris atau berurut). Tree sendiri merepresentasikan struktur yang hierarki, dimana elemen-elemen tersusun dalam beberapa tingkatan. Hal ini menjadikan urutan informasi pada Tree dapat diabaikan. 

Sebuah tree terdiri dari node dan 2 pointer, dua pointer ini sendiri merupakan child kiri dan child kanan dari node induk atau parent node. Untuk memudahkan pembelajaran pada materi ini, perlu dibaca dan dipahami beberapa istilah teknis yang tidak mungkin diterjemahkan ke bahasa indonesia secara baik dan relevan.

* Root

Root dari tree adalah node paling atas dari sebuah tree yang tidak memiliki parent node. Dalam satu buah sistem tree, hanya ada satu buah root
* Parent Node

Parent Node adalah pendahulu dari sebuah node
* Child Node

Child Node dapat diartikan sebagai cabang, atau peranakan, atau pewaris dari sebuah node
* Sibling

Sibling merupakan child node yang berasal dari parent node yang sama
* Edge

Edge adalah sebuah garis yang menghubungkan antara node
* Leaf

Leaf merupakan sebuah node yang tidak memiliki child node dan berada pada bagian paling bawah dari sebuah sistem tree. Leaf merupakan node terakhir dari sistem tree dan sebuah tree dapat memiliki leaf lebih dari satu
* Subtree

Subtree adalah sebuah sistem tree dimana satu parent node dipatok menjadi root di sistem tree yang sama
* Depth

Depth ialah jarak dari root ke sebuah node
* Height

Height adalah jarak yang ditempuh dari satu node ke Leaf (node paling bawah) pada sebuah tree
* Height of tree

Height of tree merupakan jarak maksimal yang ditempuh oleh node apapun. Nilai dari height of tree merupakan jarak dari root ke leaf
* Level

Level atau tingkatan adalah besaran kedalaman dari sebuah tree yang dihitung berdasarkan banyaknya barisan parent node yang ada secara vertikal
* Degree of node

Degree of node merupakan banyaknya children yang dimiliki

Berikut adalah diagram untuk memvisualisasikan sebuah keadaan tree yang melibatkan istilah di atas:
 
![Diagram](https://media.geeksforgeeks.org/wp-content/uploads/20221129094006/Treedatastructure.png)