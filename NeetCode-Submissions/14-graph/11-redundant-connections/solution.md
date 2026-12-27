# Redundant Connection

## Idea

Process edges in input order. Add an edge only if it does not complete a cycle. Before permanently accepting an edge, temporarily add it and check whether both endpoints are already connected.

The first edge that creates a cycle is the answer.

## Steps

1. Start with an empty adjacency list.
2. Process each edge.
3. Temporarily add both directions.
4. BFS from one endpoint.
5. If a cycle is found, return the edge.
6. Otherwise remove the temporary edge and retain it permanently.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Graph
    participant BFS
    loop For each edge
        Caller->>Graph: temporarily add edge
        Caller->>BFS: check for cycle
        alt Cycle found
            BFS-->>Caller: redundant edge
        else No cycle
            Caller->>Graph: keep edge
            Caller->>Graph: remove temporary copy
        end
    end
```

## Complexity

- Time: `O(n * (n + e))` approximately `O(n^2)` for this submission
- Space: `O(n + e)`

