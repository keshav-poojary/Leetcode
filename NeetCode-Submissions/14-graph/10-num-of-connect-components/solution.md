# Number of Connected Components

## Idea

Build the undirected adjacency list, then BFS from every unvisited vertex. One BFS traversal represents one connected component.

## Steps

1. Build an undirected adjacency list.
2. Create a visited array.
3. Scan every vertex.
4. When an unvisited vertex is found, increment the component count.
5. Run BFS to mark its entire component.
6. Return the count.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Graph
    participant BFS
    Caller->>Graph: build adjacency list
    Caller->>Graph: scan vertices
    alt Vertex is unvisited
        Caller->>Caller: increment component count
        Caller->>BFS: traverse component
        loop Four or graph neighbors
            BFS->>Graph: mark visited neighbors
        end
    end
```

## Complexity

- Time: `O(V + E)`
- Space: `O(V + E)`

