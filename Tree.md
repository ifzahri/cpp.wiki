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

![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/08/pictorial-representation-of-a-binary-tree.png)

## Jenis-jenis Tree

1. Full Tree

![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/08/a-full-binary-tree.png)

Full tree terjadi apabila sebuah node hanya memiliki 2 atau 0 child node, atau yang berarti seluruh parent node di tree tersebut memiliki child node yang lengkap, yaitu 2 buah, kecuali leaf node. Apabila L merupakan jumlah leaf node dan l merupakan jumlah node selain leaf node, didapatkan L = l+1

2. Complete Tree

![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/08/Complete-binary-tree.png)

Complete tree terjadi dimana seluruh level terisi kecuali level terakhir, seperti yang digambarkan di atas

3. Perfect Tree

![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/08/Perfect-binary-tree.png)

Perfect tree merupakan tree yang terdiri dari seluruh node memiliki dua children node dan seluruh leaf node berada dalam level yang sama. Perfect tree yang memiliki height h memiliki banyak node sebesar 2<sup>h</sup>-1

4. Degenerate Tree

![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/08/A-degenerate-tree.png)

Degenerate tree adalah tree yang dalam keadaan seluruh parnet node hanya memiliki satu child. Apabila dilihat dari cara kerja dan performa, dapat dikatakan bahwa degenerate tree adalah sebuah linked list

5. Balanced Tree

![Diagram](https://www.softwaretestinghelp.com/wp-content/qa/uploads/2019/08/Balanced-binary-tree.png)

Balanced tree adalah tree yang depth dari dua buah subtree di node yang sama, memiliki perbedaan level yang tidak lebih dari 1. 

## Representasi tree

Representasi dasar dari sebuah tree pada kode C++ dapat dilihat melalui kode dan diagram berikut ini
```C++
struct node
{
 int data;
 struct node *left;
 struct node *right;
};
```
![Diagram](https://cdn.programiz.com/sites/tutorial2program/files/binary-tree-representation_0.png)

Pada dasarnya, tree pada umumnya direpresentasikan sebagai pohon yang terbalik. Tree dimulai dari root, yang berisi key value asli. Root memiliki dua child node, yang setiap child node juga bisa memiliki masing-masing child node sendiri. Struktur ideal dari tree ini adalah sebuah tree yang seimbang, dimana child node dari root memiliki banyak child node yang sama, baik child kiri dengan child kanan. Tree yang seimbang memungkinkan untuk data yang dimasukkan maupun yang diambil dari tree diproses dengan cepat.

Apabila dibentuk menjadi array, setiap node akan diurutkan berdasarkan level dan posisi node. Node diurutkan dari atas kebawah, dan mendahulukan dari kiri ke kanan. Setiap ruang kosong pada level tersebut juga dihitung.

![Diagram](https://www.tutorialride.com/images/data-structures/binary-tree-using-array.jpeg) 
![Diagram](https://www.tutorialride.com/images/data-structures/location-number-array-tree.jpeg)

## Operasi pada tree
