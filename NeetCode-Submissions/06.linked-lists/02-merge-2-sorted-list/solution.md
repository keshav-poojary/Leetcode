# Merge Two Sorted Lists

## Approach

Use a dummy node to simplify constructing the result. Compare the current nodes of both sorted lists, link the smaller node to the result, and advance that list. When one list ends, link the remaining nodes from the other list. The original nodes are reused.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant L1 as List 1
    participant L2 as List 2
    participant Result as Merged list
    Caller->>Solution: mergeTwoLists(list1, list2)
    Solution->>Result: create dummy head
    loop While both lists have nodes
        Solution->>L1: read current value
        Solution->>L2: read current value
        alt List 1 value is smaller or equal
            Solution->>Result: link List 1 node and advance List 1
        else List 2 value is smaller
            Solution->>Result: link List 2 node and advance List 2
        end
    end
    Solution->>Result: link remaining nodes
    Solution-->>Caller: dummy.next
```

## Complexity

- Time: `O(n + m)`.
- Extra space: `O(1)`; the existing nodes are spliced together.
