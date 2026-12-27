# Kth Largest Element in a Stream

## Idea in simple words

Keep only the `k` largest values seen in a min heap. The root is always the kth largest value.

When a new value arrives, insert it and remove the root if the heap becomes larger than `k`.

## Steps

1. Store `k`.
2. Add every initial value using the `add` operation.
3. Insert a new value into the min heap.
4. Remove the smallest value if the heap size exceeds `k`.
5. Return the heap root.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Heap as Min heap
    Caller->>Heap: initialize with k and initial values
    loop For each add(value)
        Heap->>Heap: insert value
        alt Heap size exceeds k
            Heap->>Heap: remove smallest value
        end
        Heap-->>Caller: heap root
    end
```

## Complexity

- Constructor: `O(n log k)`
- `add`: `O(log k)`
- Space: `O(k)`

