# Binary Tree Level Order Traversal

## Idea in simple words

Use a queue so nodes are visited from left to right, one level at a time. Save the queue's size before processing a level; that tells you exactly how many nodes belong in that level's result.

## Steps

1. If the root is null, return an empty result.
2. Put the root in a queue.
3. Save the current queue size and process that many nodes.
4. Add each node's value to the current level and enqueue its children.
5. Add the finished level to the result and repeat.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Queue
    Caller->>Solution: levelOrder(root)
    alt Root is null
        Solution-->>Caller: empty list
    else Root exists
        Solution->>Queue: enqueue root
        loop While queue is not empty
            Solution->>Solution: save queue size for this level
            loop Process saved number of nodes
                Solution->>Queue: dequeue next node
                Queue-->>Solution: node
                Solution->>Solution: add node value to current level
                Solution->>Queue: enqueue existing children
            end
            Solution->>Solution: append level to answer
        end
        Solution-->>Caller: all levels from top to bottom
    end
```

## Complexity

- Time: `O(n)`.
- Space: `O(n)` for the queue and returned values.
