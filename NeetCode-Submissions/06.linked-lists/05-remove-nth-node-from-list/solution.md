# Remove Nth Node From End of List

## Approach

The current implementation first counts the nodes. The node to remove is at zero-based position `length - n` from the front. If that position is zero, return `head->next`. Otherwise, walk to the node immediately before it and bypass the target node by updating its `next` pointer.

This uses two traversals. A dummy node plus two pointers separated by `n` nodes can solve the problem in one traversal.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant List as Linked list
    Caller->>Solution: removeNthFromEnd(head, n)
    Solution->>List: traverse and count nodes
    List-->>Solution: length
    Solution->>Solution: position = length - n
    alt Target is the head
        Solution->>List: return head.next
    else Target is after the head
        Solution->>List: walk to node before target
        Solution->>List: bypass target node
        Solution-->>Caller: original head
    end
```

## Complexity

- Time: `O(n)` across two traversals.
- Extra space: `O(1)`.
