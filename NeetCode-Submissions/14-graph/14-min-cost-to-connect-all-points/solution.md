# Min Cost to Connect Points

## Idea

This is Prim's minimum spanning tree with Manhattan distance as edge weight. Every pair of points can be connected, so the graph is complete.

The heap keeps the minimum known distance from the growing tree to every unvisited point.

## Steps

1. Start at point `0` with cost `0`.
2. Pop the minimum edge.
3. Skip points already in the tree.
4. Add the edge cost.
5. Mark the point visited.
6. Calculate Manhattan distance from this point to every unvisited point.
7. Push each candidate distance into the heap.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Heap
    participant Points
    Caller->>Heap: start from point 0
    loop Heap is not empty
        Heap-->>Caller: pop minimum distance
        alt Point is unvisited
            Caller->>Caller: add cost
            Caller->>Points: mark point visited
            loop For every unvisited point
                Caller->>Heap: push Manhattan distance
            end
        end
    end
```

## Complexity

- Time: `O(n^2 log n)`
- Space: `O(n)`

