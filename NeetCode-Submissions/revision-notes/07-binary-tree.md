# Binary Trees

## Traversal templates

### DFS

```cpp
void dfs(TreeNode *root) {
    if (!root) return;
    // preorder / recursive work / postorder
}
```

### BFS

```cpp
queue<TreeNode *> q;
q.push(root);
while (!q.empty()) {
    int levelSize = q.size();
    for (int i = 0; i < levelSize; i++) {
        TreeNode *node = q.front();
        q.pop();
    }
}
```

## Recognition

- Preorder = root, left, right.
- Inorder = sorted values for a valid BST.
- Postorder = left, right, root.
- Level order = queue.
- Diameter/height = postorder and global variable.
- LCA = state from left/right/subtree.

## Critical points

- Check `null` before dereferencing.
- Tree height is usually edges, with a leaf height of `1` or `0` depending on conventions.
- Balanced height difference must be at most `1`.
- BST validation requires global bounds, not only parent comparison.
- Construction needs preorder for root and inorder for boundaries.
- Serialization must preserve null positions.

**Common bugs:**

- Using visited height as the answer instead of diameter.
- Returning `false` for one subtree without checking the other.
- Comparing only immediate child values for BST validity.
