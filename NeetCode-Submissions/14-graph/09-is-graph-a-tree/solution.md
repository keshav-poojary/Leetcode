# Graph Valid Tree

## Idea

A graph is a tree if it is:

- Connected
- Cycle-free

For an undirected graph, use BFS to detect cycles while tracking each node's parent.

## Steps

1. Build an undirected adjacency list.
2. BFS from node `0`.
3. Track each node's parent.
4. If an already visited neighbor is not the current node's parent, a cycle exists.
5. After BFS, check whether every node was visited.
6. Return true only when the graph is both acyclic and connected.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Graph
    participant BFS
    Caller->>Graph: build adjacency list
    Caller->>BFS: start at node 0
    loop BFS not empty
        BFS-->>Caller: remove current node
        loop For each neighbor
            alt Neighbor unvisited
                Caller->>BFS: visit with current parent
            else Neighbor differs from parent
                Caller-->>Caller: detect cycle
            end
        end
    end
    Caller->>Caller: verify every node was visited
```

## Complexity

- Time: `O(V + E)`
- Space: `O(V + E)`

