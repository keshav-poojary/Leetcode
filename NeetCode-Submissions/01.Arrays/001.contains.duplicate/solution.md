# Contains Duplicate

## Approach

Scan the numbers from left to right and keep the values already seen in an ordered set. Before inserting each value, check whether it is already present. If it is, a duplicate exists; otherwise, finish the scan and return `false`.

This matches `solution.cpp`. A hash set is an alternative when average `O(n)` time is preferred; the current `std::set` implementation takes `O(n log n)`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Seen as Ordered set
    Caller->>Solution: containsDuplicate(nums)
    loop For each value x
        Solution->>Seen: find(x)
        alt x is already present
            Seen-->>Solution: found
            Solution-->>Caller: true
        else x is new
            Seen-->>Solution: not found
            Solution->>Seen: insert(x)
        end
    end
    Solution-->>Caller: false
```

## Complexity

- Time: `O(n log n)` with `std::set`.
- Space: `O(n)`.
