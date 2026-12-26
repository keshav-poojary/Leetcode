# Reverse Linked List

## Approach

Walk through the list with `curr`, keeping `prev` as the head of the already-reversed portion. Save `curr->next` before changing the link, point `curr->next` to `prev`, then advance both pointers. When `curr` reaches null, `prev` is the new head.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Nodes as List nodes
    Caller->>Solution: reverseList(head)
    Solution->>Solution: prev = null, curr = head
    loop While curr is not null
        Solution->>Nodes: save curr.next
        Nodes-->>Solution: next node
        Solution->>Nodes: set curr.next = prev
        Solution->>Solution: prev = curr, curr = saved next
    end
    Solution-->>Caller: prev (new head)
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
