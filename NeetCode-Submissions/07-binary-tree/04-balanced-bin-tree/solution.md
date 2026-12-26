# Balanced Binary Tree

## Idea in simple words

A tree is balanced if, at every node, the heights of its left and right subtrees differ by no more than one. The solution checks that rule at the current node, then checks both child subtrees.

## Steps

1. An empty subtree is balanced.
2. Calculate the heights of the current node's left and right subtrees.
3. If the difference is greater than one, return `false`.
4. Otherwise, check the left and right subtrees recursively.
5. The tree is balanced only if both are balanced.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Tree as Current subtree
    Caller->>Solution: isBalanced(root)
    alt Root is null
        Solution-->>Caller: true
    else Root exists
        Solution->>Tree: calculate left and right heights
        Tree-->>Solution: heights
        alt Height difference is greater than 1
            Solution-->>Caller: false
        else Height difference is at most 1
            Solution->>Tree: check left subtree
            Solution->>Tree: check right subtree
            Solution-->>Caller: true only if both are balanced
        end
    end
```

## Complexity

- Time: `O(n^2)` in the worst case because heights are recalculated at each node.
- Extra space: `O(h)` for recursion.

## Note

The current approach is simple but can be improved to `O(n)` by returning both the subtree height and whether it is balanced from one recursive call.
