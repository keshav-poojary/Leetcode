# K Closest Points to Origin

## Idea in simple words

Keep the `k` closest points in a max heap. The heap root is the farthest point among the current `k` closest candidates.

For a point `(x, y)`, compare `x * x + y * y` instead of the actual Euclidean distance.

## Steps

1. Create a max heap ordered by squared distance.
2. Insert the first `k` points.
3. For each remaining point, compare its squared distance with the root.
4. Replace the root when the new point is closer.
5. Return the points remaining in the heap.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Heap as Max heap
    Caller->>Heap: insert first k points
    loop For each remaining point
        alt Squared distance is smaller than root
            Heap->>Heap: remove farthest point
            Heap->>Heap: insert current point
        end
    end
    Heap-->>Caller: k closest points
```

## Complexity

- Time: `O(n log k)`
- Space: `O(k)` for the heap and result

