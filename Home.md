# Struktur Data

Wiki ini berisi data dan informasi mengenai mapel Struktur Data

## Linked List
Linked list adalah struktur data yang disususn secara linear. Tidak seperti array, elemen dari linked list tidak disimpan dalam lokasi yang kontinu, melainkan elemen tersebut dihubungkan menggunakan pointers. 
![Contoh Linked List](https://media.geeksforgeeks.org/wp-content/uploads/20220816144425/LLdrawio.png)

Linked list terdiri dari beebrapa struktur, yang mana tidak seharusnya bergantung pada memori. Setiap struktur terdiri dari elemen dan pointer ke struktur yang berisi sebuah suksesor, atau pointer berikutnya.

## Jenis Linked List
* Simple Linked List
Jenis ini dapat bergerak melalui list yang dibuat secara searah yang mengarahkan ke pointer berikutnya dari setiap node ke node lainnya. Namun, pointer yang ada pada node terakhir akan menghasilkan NULL. Jenis ini dapat dikatakan sebagai "**Singly Linked List**"
* Doubly Linked List
Pergerakan yang ada pafa jenis ini dapat bergerak secara dua arah (maju dan mundur)
* Circular Linked List
Pada jenis ini, node terakhir pada list berisi link kepada node pertama pada list tersebut.
* Doubly Circular Linked List
Doubly Circular adalah Circulaar Linked List yang bisa bergerak secara dua arah. Pada jenis ini, pointernya terdiri dari node setelahnya dan sebelumnya.
* Header Linked List
Linked List ini memiliki header node pada awal list.

## Bentuk dan operasi dasar pada Linked List
Linked List terdiri dari pointer kepada node pertama dari list. Node pertama memiliki isitlah head dari linked list. Apabila linked list kosong, maka value dari head adalah NULL.
Setiap ndoe pada list terdiri dari dua bagian
1. Data Item (tempat menyimpan data (char, string, integer)
2. Pointer/Reference di node berikutnya (untuk menghubungkan node ke node lainnya) atau alamat ke node lainnya.

Linked List pada C
```C
struct Node {
    int data;
    struct Node* next;
};
```

Linked List pada C++
```C++
class Node {
public:
    int data;
    Node* next;
};
```

Berikut adalah contoh program simple linked list menggunakan tiga node (C++)
```C++
#include<bits/stdc++.h>
using namespace std;

class Node
{
private:
    
public:
    int data;
    Node* next;
};

void printList(Node* n)
{
    while (n != NULL) {
        cout<<n->data<<" ";
        n = n->next;
    }
}

int main(int argc, char const *argv[])
{
    Node* head = NULL;
    Node* second = NULL;
    Node* third = NULL;
    
    head = new Node();
    second = new Node();
    third = new Node();
    
    head->data = 1;
    head->next = second;
    
    second->data = 2;
    second->next = third;
    
    third->data = 3;
    third->next = NULL;

    printList(head);

    return 0;
}
```