# Kth Smallest Element in a BST

## Idea in simple words

An in-order traversal visits a BST's values from smallest to largest: left subtree, node, then right subtree. The current solution saves that ordered list and returns the value at position `k - 1`.

## Steps

1. Traverse the left subtree.
2. Add the current node's value to a vector.
3. Traverse the right subtree.
4. Return the vector element at index `k - 1`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Tree as BST
    participant Values as In-order values
    Caller->>Solution: kthSmallest(root, k)
    Solution->>Tree: traverse left subtree
    Solution->>Values: append current node value
    Solution->>Tree: traverse right subtree
    Solution->>Values: read value at index k - 1
    Values-->>Caller: kth smallest value
```

## Complexity

- Time: `O(n)` because the implementation visits every node.
- Extra space: `O(n)` for the vector, plus `O(h)` recursion space.

## Note

An in-order traversal can stop as soon as it visits the kth node, avoiding storage of all values.
