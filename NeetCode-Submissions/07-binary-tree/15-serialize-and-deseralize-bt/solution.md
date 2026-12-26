# Serialize and Deserialize Binary Tree

## Idea in simple words

Serialization turns the tree into text. This solution writes nodes in preorder (node, left, right) and writes `#` for every missing child. Those null markers preserve the tree's shape.

Deserialization reads the values in the same order. A number creates a node, then the next values describe its left and right children. A `#` means that child is empty.

## Steps

**Serialize**

1. If a node is null, append `#,`.
2. Otherwise append its value and a comma.
3. Serialize its left subtree, then its right subtree.

**Deserialize**

1. Split the string into comma-separated tokens.
2. Read the next token.
3. For `#`, return null; otherwise create a node.
4. Recursively read its left and right subtrees.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Codec
    participant Tree as Binary tree
    participant Text as Token string
    Caller->>Codec: serialize(root)
    Codec->>Tree: visit root, left, right
    alt Node is null
        Codec->>Text: append #
    else Node exists
        Codec->>Text: append node value
        Codec->>Tree: serialize left child
        Codec->>Tree: serialize right child
    end
    Codec-->>Caller: serialized text
    Caller->>Codec: deserialize(text)
    Codec->>Text: split into tokens
    loop Read tokens in preorder
        Codec->>Text: consume next token
        alt Token is #
            Codec->>Codec: return null child
        else Token is a number
            Codec->>Tree: create node and read its children
        end
    end
    Codec-->>Caller: reconstructed root
```

## Complexity

- Deserialization time: `O(n)` for `n` nodes and tokens.
- Serialization visits `O(n)` nodes, but the current `s = s + ...` concatenations can repeatedly copy the text and take `O(n^2)` time in the worst case. Appending directly to the string avoids that repeated copying.
- Space: `O(n)` for serialized text, tokens, and the reconstructed tree, plus recursion.
