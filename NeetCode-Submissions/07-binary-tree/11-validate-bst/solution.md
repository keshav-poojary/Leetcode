# Validate Binary Search Tree

## Idea in simple words

Every node must fit between a lower and upper limit. At the root, there are no limits. When checking a left child, the current value becomes its upper limit. When checking a right child, the current value becomes its lower limit. This catches violations anywhere in a subtree, not just between parent and child.

## Steps

1. Start with bounds from negative infinity to positive infinity.
2. An empty subtree is valid.
3. Reject a node if its value is not strictly inside its bounds.
4. Check the left subtree with a smaller upper bound.
5. Check the right subtree with a larger lower bound.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Tree as Current subtree
    Caller->>Solution: isValidBST(root)
    Solution->>Solution: validate with lower and upper bounds
    alt Root is null
        Solution-->>Caller: true
    else Value is outside its bounds
        Solution-->>Caller: false
    else Value is within bounds
        Solution->>Tree: validate left with current value as upper bound
        Solution->>Tree: validate right with current value as lower bound
        Solution-->>Caller: true only if both subtrees are valid
    end
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(h)` for recursion.

## Portability note

The current implementation stores the initial `LLONG_MIN` and `LLONG_MAX` bounds in variables declared as `long`. On Windows, `long` is typically 32-bit, so use `long long` for those variables to safely handle the full `int` value range.
