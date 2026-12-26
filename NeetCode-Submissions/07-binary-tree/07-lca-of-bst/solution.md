# Lowest Common Ancestor

## Idea in simple words

The lowest common ancestor is the first node that lies on the paths to both target nodes. This implementation searches both child subtrees:

- If the current node is `p` or `q`, return it.
- If one target is found on each side, the current node is the answer.
- If only one side finds a target, pass that result upward.

Although this problem uses a BST, the current code does not use its ordering property; it works as a general binary-tree search.

## Steps

1. Return null if there is no current node.
2. Return the current node if it is either target.
3. Search the left and right subtrees.
4. If both searches return a node, return the current node.
5. Otherwise, return whichever side found a target.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Tree as Current subtree
    Caller->>Solution: lowestCommonAncestor(root, p, q)
    alt Root is null or is p or q
        Solution-->>Caller: null or root
    else Root is another node
        Solution->>Tree: search left subtree
        Tree-->>Solution: left result
        Solution->>Tree: search right subtree
        Tree-->>Solution: right result
        alt Both sides found a target
            Solution-->>Caller: current root is the ancestor
        else Only one side found a target
            Solution-->>Caller: return that side's result
        end
    end
```

## Complexity

- Time: `O(n)` because the implementation may inspect every node.
- Extra space: `O(h)` for recursion.

## BST note

The BST property can make this search `O(h)`: move left when both target values are smaller than the current value, move right when both are larger, and return the current node when the targets split across its value.
