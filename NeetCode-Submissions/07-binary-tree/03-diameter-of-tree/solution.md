# Diameter of Binary Tree

## Idea in simple words

The diameter is the longest path between any two nodes. At each node, a path through that node has length:

`height(left subtree) + height(right subtree)`

The longest path might also be entirely inside the left or right subtree. The solution checks all three possibilities and returns the largest.

## Steps

1. Calculate the diameter of the left subtree.
2. Calculate the diameter of the right subtree.
3. Calculate the path through the current node using the heights of both children.
4. Return the largest of those three lengths.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Tree as Current subtree
    Caller->>Solution: diameterOfBinaryTree(root)
    alt Root is null
        Solution-->>Caller: 0
    else Root exists
        Solution->>Tree: calculate left-subtree diameter
        Tree-->>Solution: left diameter
        Solution->>Tree: calculate right-subtree diameter
        Tree-->>Solution: right diameter
        Solution->>Tree: calculate left and right heights
        Tree-->>Solution: child heights
        Solution->>Solution: return maximum of three path lengths
    end
```

## Complexity

- Time: `O(n^2)` in the worst case. The solution recalculates subtree heights for many nodes.
- Extra space: `O(h)` for recursive calls, where `h` is the tree height.

## Note

This solution is easy to follow but can be made `O(n)` by calculating each subtree's height and updating the diameter in the same recursive traversal.
