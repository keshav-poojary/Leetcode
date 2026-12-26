# Subtree of Another Tree

## Idea in simple words

Try each node in the main tree as a possible starting point. At each node, use the same-tree check to see whether the tree below it exactly matches `subRoot`. If not, try the left and right child.

## Steps

1. If the main tree has no current node, it cannot contain the non-empty `subRoot`.
2. Compare the current main-tree subtree with `subRoot`.
3. If they match, return true.
4. Otherwise, search the left subtree and then the right subtree.
5. Return false if no starting node matches.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Main as Main tree
    participant Candidate as Candidate subtree
    Caller->>Solution: isSubtree(root, subRoot)
    alt Current main-tree node is null
        Solution-->>Caller: false
    else Current node exists
        Solution->>Candidate: compare current subtree with subRoot
        alt Trees are identical
            Solution-->>Caller: true
        else Trees differ
            Solution->>Main: search left subtree
            Solution->>Main: search right subtree if needed
            Solution-->>Caller: result of either search
        end
    end
```

## Complexity

Let `n` be the number of nodes in the main tree and `m` the number in `subRoot`.

- Time: `O(n * m)` in the worst case, because a same-tree comparison may happen at each main-tree node.
- Extra space: `O(h)` for recursion.
