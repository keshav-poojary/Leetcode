# LRU Cache

## Approach

The cache uses a doubly linked list to track recency and a map from key to node:

- The node after `head` is the most recently used.
- The node before `tail` is the least recently used.
- `get` moves a found node to the front.
- `put` inserts or updates a node at the front; if capacity is exceeded, it evicts the node before `tail`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Cache
    participant Index as Key-to-node map
    participant List as Recency list
    Caller->>Cache: get(key)
    Cache->>Index: look up key
    alt Key is absent
        Cache-->>Caller: -1
    else Key exists
        Index-->>Cache: node
        Cache->>List: unlink node and move it to front
        Cache-->>Caller: node value
    end
    Caller->>Cache: put(key, value)
    alt Key already exists
        Cache->>Index: find and remove old mapping
        Cache->>List: unlink old node
        Cache->>List: insert updated node at front
    else Cache is full
        Cache->>List: remove least-recent node
        Cache->>Index: erase evicted key
        Cache->>List: insert new node at front
    else Cache has room
        Cache->>List: insert new node at front
    end
    Cache->>Index: map key to front node
```

## Complexity and implementation notes

- Current `get` and `put`: `O(log c)` because the implementation uses `std::map`, where `c` is the cache capacity. Replacing it with `std::unordered_map` gives average `O(1)` lookups.
- Space: `O(c)`.
- The current implementation allocates nodes with `new` but does not delete nodes when updating or evicting them, so those operations leak the removed nodes.
