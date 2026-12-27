# Graphs

## Grid graph

For rows and columns, use four directions:

```cpp
int dr[] = {-1, 0, 1, 0};
int dc[] = {0, 1, 0, -1};
```

Use visited state or mutate the grid.

## DFS vs BFS

| Use | Because |
|---|---|
| DFS | count components, area, connectivity, backtracking |
| BFS | shortest distance, levels, spreading process |

## Topological sort

Use for prerequisites and alien dictionary ordering.

```cpp
queue<int> q;
// add every node with indegree zero
while (!q.empty()) {
    int u = q.front();
    q.pop();
    for (int v : graph[u]) {
        if (--indegree[v] == 0) q.push(v);
    }
}
```

If processed count is less than node count, the graph contains a cycle.

## Shortest weighted path

Use Dijkstra for nonnegative edge weights. Store `{distance, node}` in a min heap.

```cpp
if (dist[v] > dist[u] + weight) {
    dist[v] = dist[u] + weight;
    pq.push({dist[v], v});
}
```

## MST

- Prim: grow one tree using a min heap.
- Kruskal: sort edges and connect components.
- Both require connected weighted undirected graphs.

## Union-Find

Use for dynamic connectivity, redundant edges, and connected components.

```cpp
find(u) == find(v)
```

means the nodes are already in the same component.

## Crucial points

- Clone graph: original-to-clone map prevents cycles.
- Multi-source BFS: initialize all sources in the queue.
- Grid reverse reachability: start from oceans/boundaries.
- Surrounded regions: preserve boundary-connected regions.
- Alien dictionary: first differing character creates the edge.
- K stops: state must include both node and remaining/used stops.

**Complexities:**

- Grid DFS/BFS: `O(m * n)`
- Generic DFS/BFS: `O(V + E)`
- Dijkstra: `O(E log V)`
- Prim: `O(E log V)`
