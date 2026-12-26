# Binary Tree Right Side View

## Idea in simple words

Do a level-order traversal with a queue. The last node processed at each level is the node visible from the right, so add its value to the answer.

## Steps

1. If the root is null, return an empty list.
2. Put the root in a queue.
3. For each level, remember how many nodes are in the queue.
4. Process that many nodes, adding their children for the next level.
5. Add the value of the last processed node in the level to the answer.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Queue
    Caller->>Solution: rightSideView(root)
    alt Root is null
        Solution-->>Caller: empty list
    else Root exists
        Solution->>Queue: enqueue root
        loop For each level
            Solution->>Solution: save number of nodes in this level
            loop Process each node in the level
                Solution->>Queue: dequeue next node
                Queue-->>Solution: node
                alt Node is last in this level
                    Solution->>Solution: append node value to answer
                end
                Solution->>Queue: enqueue existing children
            end
        end
        Solution-->>Caller: rightmost value from each level
    end
```

## Complexity

- Time: `O(n)`.
- Space: `O(n)` for the queue and answer.
