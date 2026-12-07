# <h1 align="center">Laporan Praktikum Modul 10 - tree(Bagian Pertama)</h1>
<p align="center">Naufal Hanif Saputra - 109082500209</p>

## Dasar Teori
rekursif berarti suatu proses pengulangan sesuatu dengan cara kesamaan-diri atau suatu proses yang memanggil dirinya sendiri


## Unguided 

### 1. BsTree.h

#ifndef BSTREE_H
#define BSTREE_H

#define Nil NULL

typedef int infotype;

struct Node {
    infotype info;
    Node *left;
    Node *right;
};

typedef Node* address;

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);

void printInorder(address root);
void printPreorder(address root);
void printPostorder(address root);

int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);

#endif

##### Output 1
![Screenshot Output Unguided 1_1](https://github.com/hanifsaputra1530-hub/laprak_strukdat-10/blob/main/Screenshot%202026-12-07%20235058.png)

File bstree.h merupakan file header yang digunakan untuk mendeklarasikan struktur data dan fungsi-fungsi pada program Binary Search Tree (BST). Di dalamnya terdapat struct Node yang memiliki tiga bagian, yaitu info untuk menyimpan data, left untuk menunjuk ke anak kiri, dan right untuk menunjuk ke anak kanan. Selain itu, terdapat typedef untuk mempermudah penggunaan tipe data dan pointer. File ini juga berisi deklarasi beberapa fungsi, seperti alokasi untuk membuat node baru, insertNode untuk memasukkan data, findNode untuk mencari data, serta printInorder, printPreorder, dan printPostorder untuk menampilkan isi tree. Terdapat juga fungsi hitungJumlahNode untuk menghitung jumlah node, hitungTotalInfo untuk menjumlahkan seluruh nilai, dan hitungKedalaman untuk menghitung kedalaman tree. Secara keseluruhan, file bstree.h berfungsi sebagai tempat deklarasi agar program lebih rapi dan mudah dikelola.

### 2. BsTree.cpp

#include <iostream>
#include "bstree.h"

using namespace std;

address alokasi(infotype x) {
    address baru = new Node;

    baru->info = x;
    baru->left = Nil;
    baru->right = Nil;

    return baru;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    }
    else if (x < root->info) {
        insertNode(root->left, x);
    }
    else if (x > root->info) {
        insertNode(root->right, x);
    }
}

address findNode(infotype x, address root) {
    if (root == Nil) {
        return Nil;
    }
    else if (root->info == x) {
        return root;
    }
    else if (x < root->info) {
        return findNode(x, root->left);
    }
    else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }

    return 1 + hitungJumlahNode(root->left)
             + hitungJumlahNode(root->right);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }

    start = start + root->info;
    start = hitungTotalInfo(root->left, start);
    start = hitungTotalInfo(root->right, start);

    return start;
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    }

    int kiri = hitungKedalaman(root->left, start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);

    if (kiri > kanan) {
        return kiri;
    }
    else {
        return kanan;
    }
}

##### Output 2
![Screenshot Output Unguided 2_1](https://github.com/hanifsaputra1530-hub/laprak_strukdat-10/blob/main/Screenshot%202026-12-07%20235058.png)

File bstree.cpp merupakan file yang berisi implementasi fungsi-fungsi dari bstree.h. Fungsi alokasi digunakan untuk membuat node baru, sedangkan insertNode digunakan untuk memasukkan data sesuai aturan Binary Search Tree. Fungsi findNode digunakan untuk mencari data di dalam tree. Selanjutnya, terdapat fungsi printInorder, printPreorder, dan printPostorder untuk menampilkan data dengan urutan yang berbeda. Kemudian fungsi hitungJumlahNode digunakan untuk menghitung jumlah node, hitungTotalInfo untuk menjumlahkan seluruh nilai, dan hitungKedalaman untuk menghitung kedalaman maksimum tree. Sebagian besar fungsi menggunakan konsep rekursif agar dapat memeriksa setiap node. Secara keseluruhan, file ini berfungsi untuk menjalankan operasi Binary Search Tree, mulai dari memasukkan data, mencari data, menampilkan isi tree, hingga melakukan perhitungan.

### 3. Main.cpp

#include <iostream>
#include "bstree.h"

using namespace std;

int main() {

    address root = Nil;

    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 7);
    insertNode(root, 2);
    insertNode(root, 5);
    insertNode(root, 1);
    insertNode(root, 3);

    cout << "=== PROGRAM BINARY SEARCH TREE ===" << endl;

    cout << "\nInorder   : ";
    printInorder(root);

    cout << "\nPreorder  : ";
    printPreorder(root);

    cout << "\nPostorder : ";
    printPostorder(root);

    cout << "\n\nJumlah Node : "
         << hitungJumlahNode(root);

    cout << "\nTotal Nilai : "
         << hitungTotalInfo(root, 0);

    cout << "\nKedalaman   : "
         << hitungKedalaman(root, 0);

    cout << endl;

    return 0;
}

##### Output 3
![Screenshot Output Unguided 3_1](https://github.com/hanifsaputra1530-hub/laprak_strukdat-10/blob/main/Screenshot%202026-12-07%20235058.png)

File main.cpp merupakan file utama yang digunakan untuk menjalankan program Binary Search Tree (BST). Pada bagian awal terdapat #include <iostream> untuk menampilkan output dan #include "bstree.h" untuk memanggil deklarasi fungsi yang sudah dibuat. Variabel root digunakan sebagai akar tree dengan nilai awal Nil. Selanjutnya, fungsi insertNode digunakan untuk memasukkan beberapa data, yaitu 6, 4, 7, 2, 5, 1, dan 3 ke dalam tree sesuai aturan Binary Search Tree. Setelah data dimasukkan, program menampilkan isi tree menggunakan fungsi printInorder, printPreorder, dan printPostorder dengan urutan penampilan yang berbeda. Kemudian, fungsi hitungJumlahNode digunakan untuk menghitung jumlah seluruh node, hitungTotalInfo untuk menjumlahkan semua nilai, dan hitungKedalaman untuk menghitung kedalaman tree. Terakhir, return 0 menandakan bahwa program telah selesai dijalankan dengan baik. Secara keseluruhan, file main.cpp berfungsi untuk menjalankan dan menampilkan hasil dari operasi Binary Search Tree.

## Kesimpulan
File bstree.h berfungsi untuk mendeklarasikan struktur data dan fungsi yang digunakan, bstree.cpp berisi implementasi dari fungsi-fungsi tersebut, sedangkan main.cpp digunakan untuk menjalankan program dan menampilkan hasilnya. Melalui program ini, kita dapat mempelajari cara memasukkan data ke dalam tree, mencari data, menampilkan data menggunakan traversal Inorder, Preorder, dan Postorder, serta menghitung jumlah node, total nilai, dan kedalaman tree. Dengan demikian, program ini membantu memahami konsep dasar Binary Search Tree dan penerapan rekursi

## Referensi
[1] Triase. (2020). Diktat Edisi Revisi : STRUKTUR DATA. Medan: UNIVERSTAS ISLAM NEGERI SUMATERA UTARA MEDAN. 
<br>[2] Indahyati, Uce., Rahmawati Yunianita. (2020). "BUKU AJAR ALGORITMA DAN PEMROGRAMAN DALAM BAHASA C++". Sidoarjo: Umsida Press. Diakses pada 10 Maret 2024 melalui https://doi.org/10.21070/2020/978-623-6833-67-4.
