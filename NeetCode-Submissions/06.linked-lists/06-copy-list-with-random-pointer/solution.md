# Copy List with Random Pointer

## Approach

Interleave a new node after each original node. This makes the clone of any original node directly accessible through `original->next`.

1. Create and interleave all clone nodes.
2. Set each clone's random pointer to `original->random->next`, if the original has a random pointer.
3. Separate the interleaved chain into the original list and the copied list.

The returned list contains new nodes; its `next` and `random` links point only to cloned nodes.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Original as Original list
    participant Clone as Cloned list
    Caller->>Solution: copyRandomList(head)
    loop For each original node
        Solution->>Original: insert a clone immediately after the node
        Original-->>Solution: original -> clone -> next original
    end
    loop For each original node
        Solution->>Original: read original random target
        Solution->>Clone: set clone.random to target.next, if target exists
    end
    loop For each interleaved pair
        Solution->>Original: restore original next link
        Solution->>Clone: connect clone to next clone
    end
    Solution-->>Caller: head of cloned list
```

## Complexity

- Time: `O(n)`.
- Auxiliary space: `O(1)` beyond the `n` newly allocated clone nodes.
