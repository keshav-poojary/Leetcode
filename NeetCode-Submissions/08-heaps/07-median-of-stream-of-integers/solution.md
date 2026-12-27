# Find Median from Data Stream

## Idea in simple words

Split values into two halves:

- A max heap stores the smaller half.
- A min heap stores the larger half.

Keep the heap sizes balanced. The median is the top of the larger heap, the top of the smaller heap, or the average of both tops.

## Steps

1. If the number is smaller than the max heap root, insert it into the max heap.
2. Otherwise, insert it into the min heap.
3. Balance the heaps so their sizes differ by at most one.
4. If both heaps have equal size, return the average of their roots.
5. Otherwise, return the root of the larger heap.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Small as Max heap
    participant Large as Min heap
    Caller->>Small: add number to correct heap
    Small-->>Large: rebalance if needed
    Large-->>Small: rebalance if needed
    alt Heap sizes are equal
        Small-->>Caller: smaller-half root
        Large-->>Caller: larger-half root
        Caller->>Caller: return their average
    else Small heap is larger
        Small-->>Caller: return max heap root
    else Large heap is larger
        Large-->>Caller: return min heap root
    end
```

## Complexity

- `addNum`: `O(log n)`
- `findMedian`: `O(1)`
- Space: `O(n)`
