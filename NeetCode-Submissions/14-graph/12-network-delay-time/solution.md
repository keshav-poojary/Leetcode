# Network Delay Time

## Idea

This solution uses Dijkstra-style relaxation over a weighted directed graph. It finds the minimum signal time for every node.

The answer is the maximum minimum time. It is `-1` if any node cannot be reached.

## Steps

1. Build the directed weighted adjacency list.
2. Initialize every node distance to infinity.
3. Set the source distance to `0`.
4. Process nodes from a queue.
5. Relax every outgoing edge.
6. Requeue a neighbor when a shorter path is found.
7. Find the maximum reachable distance.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Graph
    participant Queue
    Caller->>Graph: build weighted graph
    Caller->>Queue: add source
    loop Queue is not empty
        Queue-->>Caller: remove node
        loop For each outgoing edge
            Caller->>Graph: calculate shorter distance
            alt Distance decreases
                Caller->>Queue: update and enqueue neighbor
            end
        end
    end
    Caller-->>Caller: maximum distance or -1
```

## Complexity

- Time: This queue-based relaxation can be `O(V * E)` in the worst case
- Space: `O(V + E)`

