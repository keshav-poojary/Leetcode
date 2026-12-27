# Minimum Spanning Tree

## Idea

Prim's algorithm grows a minimum spanning tree from one starting vertex.

A min heap stores the cheapest edge known to an unvisited vertex. Each selected vertex is permanently added to the tree.

## Steps

1. Build an undirected weighted adjacency list.
2. Mark all vertices unvisited.
3. Push `{0, 0}` into the min heap.
4. Pop the smallest edge.
5. Skip the vertex if it is already visited.
6. Add its weight to the result.
7. Push all edges from the selected vertex to unvisited vertices.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Heap
    participant Graph
    Caller->>Heap: push starting vertex
    loop Heap is not empty
        Heap-->>Caller: pop minimum edge
        alt Vertex is unvisited
            Caller->>Caller: add edge weight
            Caller->>Graph: mark vertex visited
            Caller->>Heap: push edges to unvisited vertices
        end
    end
```

## Complexity

- Time: `O(E log V)`
- Space: `O(V + E)`

