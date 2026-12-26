# Count Good Nodes in Binary Tree

## Idea in simple words

A node is “good” if no value on the path from the root to that node is larger. During a preorder traversal, carry the largest value seen so far. Count the node if its value is at least that maximum, then pass the updated maximum to its children.

## Steps

1. Start at the root with the maximum set to the smallest integer.
2. If the current node is at least the maximum, count it.
3. Update the maximum for this path.
4. Visit the left and right children with that maximum.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Node as Current node
    Caller->>Solution: goodNodes(root)
    Solution->>Solution: start count at 0, maximum at INT_MIN
    Solution->>Solution: preorder(current node, count, maximum)
    alt Current node is null
        Solution-->>Solution: return
    else Current node exists
        Solution->>Node: compare value with path maximum
        alt Value is at least the maximum
            Solution->>Solution: increment good-node count
            Solution->>Solution: update path maximum
        end
        Solution->>Solution: visit left child with path maximum
        Solution->>Solution: visit right child with path maximum
    end
    Solution-->>Caller: count
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(h)` for recursion.
