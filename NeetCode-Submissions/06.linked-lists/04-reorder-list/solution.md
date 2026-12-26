# Reorder List

## Approach

The solution has three parts:

1. Find the middle with slow and fast pointers.
2. Reverse the list after the middle.
3. Alternate nodes from the first half and the reversed second half.

This rearranges links in place; node values are not changed.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant First as First half
    participant Second as Second half
    Caller->>Solution: reorderList(head)
    Solution->>First: find middle using slow/fast pointers
    First-->>Solution: middle node
    Solution->>Second: reverse nodes after middle
    Second-->>Solution: reversed second half
    Solution->>First: terminate first half at middle
    loop While either half has nodes
        Solution->>First: append next first-half node, if present
        Solution->>Second: append next second-half node, if present
    end
    Solution-->>Caller: list reordered in place
```

## Complexity

- Time: `O(n)`.
- Auxiliary space: `O(1)`, excluding the constant-size dummy node allocated by the implementation.
