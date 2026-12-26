# Maximum Depth of Binary Tree

## Idea in simple words

Use a queue to visit the tree one level at a time. Each time a level is finished, increase the depth counter. The number of levels visited is the maximum depth.

## Steps

1. If the root is null, the depth is `0`.
2. Put the root in a queue.
3. For each level, process exactly the nodes currently in the queue.
4. Add each node's children to the queue for the next level.
5. Increase the depth once after processing each level.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Queue
    Caller->>Solution: maxDepth(root)
    alt Root is null
        Solution-->>Caller: 0
    else Tree is not empty
        Solution->>Queue: enqueue root
        loop While queue is not empty
            Solution->>Solution: record current queue size as this level
            loop For each node in this level
                Solution->>Queue: dequeue node
                Solution->>Queue: enqueue its existing children
            end
            Solution->>Solution: depth = depth + 1
        end
        Solution-->>Caller: depth
    end
```

## Complexity

- Time: `O(n)`.
- Space: `O(n)` in the worst case for the queue.
