# Reverse Nodes in k-Group

## Approach

Before reversing, look ahead `k` nodes. If fewer than `k` remain, return the segment unchanged. Otherwise, reverse exactly those `k` links, then recursively process the remainder and connect it to the original segment head, which is now its tail.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Segment as Current list segment
    Caller->>Solution: reverseKGroup(head, k)
    Solution->>Segment: check whether at least k nodes remain
    alt Fewer than k nodes remain
        Solution-->>Caller: unchanged segment head
    else Full group is available
        loop k nodes
            Solution->>Segment: save next, reverse current link, advance
        end
        Solution->>Solution: recursively reverse remaining groups
        Solution->>Segment: connect original group head to recursive result
        Solution-->>Caller: new group head
    end
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(n / k)` for recursive calls, up to `O(n)` when `k = 1`; this recursive implementation does not meet the `O(1)` extra-space follow-up.
