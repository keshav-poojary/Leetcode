# Last Stone Weight

## Idea in simple words

Use a max heap to always find the two heaviest stones.

- If both stones have the same weight, both are destroyed.
- Otherwise, push the positive difference back into the heap.
- Continue until fewer than two stones remain.

## Steps

1. Insert every stone weight into a max heap.
2. Remove the two heaviest stones.
3. If their weights differ, insert their absolute difference.
4. Repeat until the heap contains zero or one stone.
5. Return the remaining stone weight, or `0`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Heap as Max heap
    Caller->>Heap: insert all stones
    loop Heap contains at least two stones
        Heap->>Heap: remove first heaviest stone
        Heap->>Heap: remove second heaviest stone
        alt Stones have different weights
            Heap->>Heap: insert absolute difference
        end
    end
    Heap-->>Caller: remaining stone or zero
```

## Complexity

- Time: `O(n log n)`
- Space: `O(n)`

