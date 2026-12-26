# Invert Binary Tree

## Idea in simple words

At every node, swap its left and right children. Then do the same thing for both subtrees. An empty tree needs no work.

## Steps

1. If the current node is null, return.
2. Swap its left and right child pointers.
3. Recursively invert the new left and right subtrees.
4. Return the original root.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Node as Current tree node
    Caller->>Solution: invertTree(root)
    Solution->>Solution: invert(root)
    alt Node is null
        Solution-->>Caller: return
    else Node exists
        Solution->>Node: swap left and right children
        Solution->>Solution: invert new left subtree
        Solution->>Solution: invert new right subtree
        Solution-->>Caller: return original root
    end
```

## Complexity

- Time: `O(n)`, visiting every node once.
- Extra space: `O(h)` for recursion, where `h` is the tree height.
