# Linked List Cycle

## Approach

Use Floyd's tortoise-and-hare algorithm. Move `slow` forward by one node and `fast` by two. If they meet, the list contains a cycle. If `fast` or `fast->next` becomes null, the list ends and has no cycle.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant List as Linked list
    Caller->>Solution: hasCycle(head)
    Solution->>Solution: slow = head, fast = head
    loop While fast and fast.next exist
        Solution->>List: move slow one node
        Solution->>List: move fast two nodes
        alt slow equals fast
            Solution-->>Caller: true
        end
    end
    Solution-->>Caller: false
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
