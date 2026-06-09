# Graph

Graph merupakan salah satu struktur data non-linear yang terdiri dari sekumpulan simpul (vertex) dan hubungan antar simpul (edge). Struktur data graph digunakan untuk merepresentasikan berbagai permasalahan yang memiliki hubungan antar objek, seperti jaringan jalan, media sosial, jaringan komputer, sistem akademik, hingga aplikasi transportasi online.

Pada praktikum ini dilakukan implementasi beberapa representasi dan algoritma graph, yaitu:

- Adjacency Matrix

- Adjacency List

- Depth First Search (DFS)

- Breadth First Search (BFS)

- Dijkstra Shortest Path

## 1. Graph Menggunakan Adjacency Matrix
### Deskripsi Program

Program ini mengimplementasikan graph menggunakan representasi Adjacency Matrix. Setiap hubungan antar vertex disimpan dalam sebuah matriks dua dimensi berukuran V × V.

Jika terdapat hubungan antara vertex i dan j maka nilai matriks[i][j] bernilai 1, sedangkan jika tidak terdapat hubungan maka nilainya 0.

### Source Code
```cpp
#include <iostream>
using namespace std;

class Graph {
private:
    int matrix[100][100];
    int vertices;

public:

    Graph(int v) {
        vertices = v;
        for(int i = 0; i < v; i++)
            for(int j = 0; j < v; j++)
                matrix[i][j] = 0;
    }

    void addEdge(int u, int v) {
        matrix[u][v] = 1;
        matrix[v][u] = 1;
    }

    void display() {
        cout << "Adjacency Matrix" << endl;
        for(int i = 0; i < vertices; i++) {
            for(int j = 0; j < vertices; j++)
                cout << matrix[i][j] << " ";
            cout << endl;
        }
    }
};

int main() {
    Graph g(4);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(2, 3);
    g.display();

    return 0;
}
```

### Output Program
![](img/Screenshot%20from%202026-06-09%2017-09-54.png)

### Penjelasan Kode
#### Constructor Graph()

Constructor digunakan untuk membuat graph dengan jumlah vertex tertentu. Seluruh elemen matriks diinisialisasi menjadi 0 yang menandakan belum terdapat hubungan antar vertex.

#### addEdge()

Fungsi addEdge() digunakan untuk menambahkan edge antara dua vertex. Karena graph bersifat tidak berarah (undirected graph), maka hubungan dicatat pada kedua arah.

#### display()

Fungsi display() digunakan untuk menampilkan seluruh isi adjacency matrix sehingga hubungan antar vertex dapat terlihat secara visual.

## 2. Graph Menggunakan Adjacency List
### Deskripsi Program

Program ini mengimplementasikan graph menggunakan Adjacency List. Setiap vertex memiliki sebuah list yang berisi vertex-vertex yang terhubung dengannya.

Representasi ini lebih efisien dibanding adjacency matrix untuk graph yang memiliki jumlah edge relatif sedikit.

### Source Code
```cpp
#include <iostream>
#include <vector>
using namespace std;

class Graph {
private:
    int V;
    vector<vector<int>> adj;

public:
    Graph(int vertices) {
        V = vertices;
        adj.resize(V);
    }

    void addEdge(int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    void display() {
        for(int i = 0; i < V; i++) {
            cout << i << " -> ";
            for(int node : adj[i])
                cout << node << " ";
            cout << endl;
        }
    }
};

int main() {
    Graph g(4);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(2, 3);
    g.display();

    return 0;
}
```

### Output Program
![](img/Screenshot%20from%202026-06-09%2017-11-18.png)

### Penjelasan Kode
#### Constructor Graph()

Constructor menginisialisasi jumlah vertex dan membuat adjacency list untuk setiap vertex.

#### addEdge()

Fungsi ini digunakan untuk menambahkan hubungan antar vertex dengan memasukkan masing-masing vertex ke daftar tetangganya.

#### display()

Fungsi display() digunakan untuk menampilkan seluruh adjacency list sehingga hubungan antar vertex dapat terlihat lebih sederhana dan hemat memori.

## 3. Depth First Search (DFS)
### Deskripsi Program

Depth First Search (DFS) merupakan algoritma penelusuran graph yang mengunjungi simpul sedalam mungkin sebelum kembali ke simpul sebelumnya (backtracking).

DFS biasanya diimplementasikan menggunakan rekursi atau stack.

### Source Code
```cpp
#include <iostream>
#include <vector>
using namespace std;

class Graph {
private:
    int V;
    vector<vector<int>> adj;
    vector<bool> visited;

public:
    Graph(int vertices) {
        V = vertices;
        adj.resize(V);
        visited.resize(V, false);
    }

    void addEdge(int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    void DFS(int v) {
        visited[v] = true;
        cout << v << " ";

        for(int u : adj[v]) {
            if(!visited[u])
                DFS(u);
        }
    }
};

int main() {
    Graph g(5);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(2, 4);

    cout << "DFS: ";
    g.DFS(0);

    return 0;
}
```

### Output Program
![](img/Screenshot%20from%202026-06-09%2017-12-11.png)

### Penjelasan Kode
#### visited

Vector visited digunakan untuk mencatat vertex yang telah dikunjungi sehingga tidak terjadi pengulangan penelusuran.

#### DFS()

Fungsi DFS() bekerja secara rekursif. Vertex yang dikunjungi akan ditandai sebagai visited, kemudian seluruh tetangganya yang belum dikunjungi akan ditelusuri hingga mencapai simpul terdalam.

## 4. Breadth First Search (BFS)
### Deskripsi Program

Breadth First Search (BFS) merupakan algoritma penelusuran graph yang mengunjungi seluruh simpul pada level yang sama terlebih dahulu sebelum berpindah ke level berikutnya.

BFS menggunakan struktur data Queue.

### Source Code
```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

class Graph {

private:
    int V;
    vector<vector<int>> adj;

public:
    Graph(int vertices) {
        V = vertices;
        adj.resize(V);
    }

    void addEdge(int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    void BFS(int start) {
        vector<bool> visited(V, false);
        queue<int> q;

        visited[start] = true;
        q.push(start);

        while(!q.empty()) {
            int v = q.front();
            q.pop();

            cout << v << " ";

            for(int u : adj[v]) {
                if(!visited[u]) {
                    visited[u] = true;
                    q.push(u);
                }
            }
        }
    }
};

int main() {
    Graph g(5);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(2, 4);

    cout << "BFS: ";
    g.BFS(0);

    return 0;
}
```

### Output Program
![](img/Screenshot%20from%202026-06-09%2017-13-03.png)

### Penjelasan Kode

#### Queue

Queue digunakan untuk menyimpan vertex yang akan diproses berikutnya.

#### BFS()

Fungsi BFS() bekerja dengan mengambil vertex dari depan queue, kemudian memasukkan seluruh tetangganya yang belum dikunjungi ke dalam queue. Proses berlangsung hingga queue kosong.

## 5. Dijkstra Shortest Path
### Deskripsi Program

Algoritma Dijkstra digunakan untuk mencari jalur terpendek dari satu vertex sumber menuju seluruh vertex lainnya pada graph berbobot positif.

Algoritma ini merupakan salah satu algoritma yang paling banyak digunakan pada sistem navigasi modern.

### Source Code
```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

const int INF = 1000000;
vector<pair<int,int>> graph[100];

void dijkstra(int start, int V) {
    vector<int> dist(V, INF);

    priority_queue<
        pair<int,int>,
        vector<pair<int,int>>,
        greater<pair<int,int>>
    > pq;

    dist[start] = 0;
    pq.push({0, start});

    while(!pq.empty()) {
        int u = pq.top().second;
        pq.pop();

        for(auto edge : graph[u]) {
            int v = edge.first;
            int w = edge.second;

            if(dist[v] > dist[u] + w) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    cout << "Jarak Terpendek:" << endl;
    for(int i = 0; i < V; i++)
        cout << i << " : " << dist[i] << endl;
}
```

### Penjelasan Kode

#### graph[]

Adjacency list berbobot yang menyimpan pasangan vertex tujuan dan bobot edge.

#### dist

Vector dist digunakan untuk menyimpan jarak terpendek sementara dari vertex sumber menuju seluruh vertex lainnya.

#### Priority Queue

Priority queue digunakan untuk memilih vertex dengan jarak terkecil yang belum diproses.

#### dijkstra()

Algoritma akan terus memperbarui jarak menuju vertex lain hingga ditemukan jalur terpendek dari vertex sumber ke seluruh vertex dalam graph.

Kompleksitas algoritma:

O((V + E) log V)

## Implementasi Graph dalam Dunia Nyata
### 1. Google Maps dan Sistem Navigasi

Graph digunakan untuk merepresentasikan jaringan jalan.

    Vertex : Persimpangan atau kota

    Edge : Jalan

    Weight : Jarak atau waktu tempuh

Algoritma yang digunakan:

    Dijkstra

    A*

Tujuan:

    Menentukan rute tercepat

    Menentukan rute terpendek

    Menghindari kemacetan

    Menghitung estimasi waktu tiba

### 2. Media Sosial

Graph digunakan untuk merepresentasikan hubungan antar pengguna.

    Vertex : User

    Edge : Pertemanan atau follow

Penerapan:

    Friend Recommendation

    Community Detection

    Influencer Analysis

    Penyebaran Informasi Viral

### 3. Jaringan Komputer

Graph digunakan untuk memodelkan koneksi jaringan.

    Vertex : Router, switch, server

    Edge : Koneksi jaringan

Penerapan:

    Routing paket data

    Deteksi gangguan jaringan

    Optimasi jalur komunikasi

    Analisis topologi jaringan

### 4. Sistem Akademik

Graph dapat digunakan untuk memodelkan hubungan antar mata kuliah.

    Vertex : Mahasiswa atau mata kuliah

    Edge : Relasi pengambilan atau prasyarat

Penerapan:

    Analisis prasyarat mata kuliah

    Penjadwalan kuliah

    Penyusunan kurikulum

    Visualisasi hubungan antar mata kuliah

### 5. Ride-Hailing (Gojek dan Grab)
/
Graph digunakan untuk menentukan rute perjalanan dan lokasi driver.

    Vertex : Lokasi

    Edge : Jalan

    Weight : Jarak, waktu tempuh, biaya

Penerapan:

    Menentukan driver terdekat

    Menentukan rute tercepat

    Menghitung estimasi biaya

    Menghitung estimasi waktu penjemputan


## Kesimpulan

Graph merupakan struktur data yang sangat penting karena mampu merepresentasikan hubungan antar objek secara fleksibel. Representasi graph dapat dilakukan menggunakan Adjacency Matrix maupun Adjacency List sesuai kebutuhan aplikasi. Algoritma DFS dan BFS digunakan untuk melakukan penelusuran graph, sedangkan algoritma Dijkstra digunakan untuk mencari jalur terpendek pada graph berbobot.

Konsep graph banyak diterapkan dalam berbagai sistem modern seperti Google Maps, media sosial, jaringan komputer, sistem akademik, serta layanan transportasi online seperti Gojek dan Grab. Oleh karena itu, pemahaman mengenai graph dan algoritma yang terkait menjadi salah satu materi penting dalam pembelajaran Struktur Data.

 