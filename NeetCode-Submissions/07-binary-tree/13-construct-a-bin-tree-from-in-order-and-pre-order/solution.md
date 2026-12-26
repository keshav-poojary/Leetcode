# Construct Binary Tree from Preorder and Inorder Traversal

## Idea in simple words

Preorder tells us the root first. Inorder tells us which values belong to the root's left and right subtrees. Build the root from the next preorder value, find it in inorder, then recursively build its left and right sides.

## Steps

1. Take the next value from preorder and make it the root.
2. Find that value in inorder.
3. Values to its left in inorder form the left subtree.
4. Values to its right form the right subtree.
5. Repeat for each subtree.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Preorder
    participant Inorder
    Caller->>Solution: buildTree(preorder, inorder)
    Solution->>Preorder: read next value
    Preorder-->>Solution: root value
    Solution->>Inorder: find root position in current range
    Inorder-->>Solution: split position
    Solution->>Solution: build left subtree from left inorder range
    Solution->>Solution: build right subtree from right inorder range
    Solution-->>Caller: constructed root
```

## Complexity

- Time: `O(n^2)` in the current implementation because it searches inorder for each root.
- Extra space: `O(n)` for the tree and recursive calls.

## Note

Storing each inorder value's index in a hash map avoids repeated scans and brings the construction time to average `O(n)`.
