# Kth Largest Element in an Array

## Idea in simple words

Maintain a min heap containing the `k` largest values found so far.

The smallest of those values is at the root, so it represents the kth largest value in the array.

## Steps

1. Insert the first `k` values into a min heap.
2. Process each remaining value.
3. If the value is larger than the root, remove the root and insert the value.
4. Return the heap root.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Heap as Min heap
    Caller->>Heap: insert first k values
    loop For each remaining value
        alt Value is greater than heap root
            Heap->>Heap: remove root
            Heap->>Heap: insert value
        end
    end
    Heap-->>Caller: kth largest value
```

## Complexity

- Time: `O(n log k)`
- Space: `O(k)`

