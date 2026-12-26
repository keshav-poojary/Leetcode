# Construct Binary Tree from Inorder and Postorder Traversal

## Idea in simple words

Postorder lists the root last. Read it backwards to get the root first. Inorder tells us which values are in the root's left and right subtrees. Since postorder is read backwards, build the right subtree before the left.

## Steps

1. Take the last unused value from postorder and make it the root.
2. Find that value in the current inorder range.
3. Recursively build the right subtree.
4. Recursively build the left subtree.
5. Stop when the inorder range is empty or no postorder values remain.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Postorder
    participant Inorder
    Caller->>Solution: buildTree(inorder, postorder)
    Solution->>Postorder: read value from end
    Postorder-->>Solution: root value
    Solution->>Inorder: find root position in current range
    Inorder-->>Solution: split position
    Solution->>Solution: build right subtree first
    Solution->>Solution: build left subtree next
    Solution-->>Caller: constructed root
```

## Complexity

- Time: `O(n^2)` in the current implementation because it scans the inorder range for each root.
- Extra space: `O(n)` for the tree and recursive calls.

## Note

A map from inorder values to their indices can reduce construction time to average `O(n)`.
