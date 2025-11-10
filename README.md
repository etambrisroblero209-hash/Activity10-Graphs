# Activity10-Graphs

Task 1: 
A — B — C
|   |   |
D — E — F

Task 2: 
#include <iostream>
#include <queue>
#include <stack>
#include <vector>
using namespace std;

class Graph {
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

        cout << "BFS Traversal: ";
        while (!q.empty()) {
            int node = q.front();
            q.pop();
            cout << node << " ";

            for (int neighbor : adj[node]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push(neighbor);
                }
            }
        }
        cout << endl;
    }

    void DFS(int start) {
        vector<bool> visited(V, false);
        stack<int> s;

        s.push(start);
        cout << "DFS Traversal: ";

        while (!s.empty()) {
            int node = s.top();
            s.pop();

            if (!visited[node]) {
                cout << node << " ";
                visited[node] = true;
            }

            for (int neighbor : adj[node]) {
                if (!visited[neighbor])
                    s.push(neighbor);
            }
        }
        cout << endl;
    }
};

int main() {
    Graph g(6);
    g.addEdge(0, 1);
    g.addEdge(0, 3);
    g.addEdge(1, 2);
    g.addEdge(1, 4);
    g.addEdge(2, 5);
    g.addEdge(3, 4);
    g.addEdge(4, 5);

    g.BFS(0);
    g.DFS(0);

    return 0;
}

Task 3: 
| Algorithm | Time Complexity | Space Complexity | Approach                               |
| --------- | --------------- | ---------------- | ---------------------------------------|
| BFS       | O(V + E)            | O(V)         | Uses queue (level order traversal)     |
| DFS       | O(V + E)            | O(V)         | Uses stack/recursion (depth traversal) | 

Both traverse all vertices and edges once, but BFS is better for shortest paths in unweighted graphs, while DFS is better for exploring deep connections or recursion-based problems.

Video: https://youtu.be/Ux9Ezza2s8A


