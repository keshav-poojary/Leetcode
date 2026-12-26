# Two Sum

## Approach

Walk through the array once while storing each previously seen number and its index in a map. For the current value `x`, compute `target - x`. If that complement is already in the map, return the saved index and the current index. Otherwise, record `x` and continue.

The lookup happens before insertion, so an element is never paired with itself. This is the map-based approach used by `solution.cpp`; because it uses `std::map`, each lookup and insertion is `O(log n)`. An unordered map gives average `O(n)` total time.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Seen as Value-to-index map
    Caller->>Solution: twoSum(nums, target)
    loop For each index i and value x
        Solution->>Solution: complement = target - x
        Solution->>Seen: find(complement)
        alt complement exists
            Seen-->>Solution: saved index j
            Solution-->>Caller: [j, i]
        else complement not found
            Seen-->>Solution: not found
            Solution->>Seen: store x -> i
        end
    end
```

## Complexity

- Time: `O(n log n)` with `std::map`; average `O(n)` with `std::unordered_map`.
- Space: `O(n)`.
