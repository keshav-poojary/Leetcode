# Same Tree

## Idea in simple words

Two trees are the same only if their shapes match and each pair of matching nodes has the same value. Compare the roots, then compare the left children and right children in the same way.

## Steps

1. If both nodes are null, this pair matches.
2. If exactly one node is null, the trees differ.
3. If their values differ, the trees differ.
4. Recursively compare the left subtrees and the right subtrees.
5. Return true only if both comparisons are true.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant P as Node in tree p
    participant Q as Node in tree q
    Caller->>Solution: isSameTree(p, q)
    alt Both nodes are null
        Solution-->>Caller: true
    else Exactly one node is null
        Solution-->>Caller: false
    else Values differ
        Solution-->>Caller: false
    else Nodes match
        Solution->>Solution: compare left children
        Solution->>Solution: compare right children
        Solution-->>Caller: true only if both comparisons match
    end
```

## Complexity

- Time: `O(n)` for the nodes compared.
- Extra space: `O(h)` for recursive calls.
