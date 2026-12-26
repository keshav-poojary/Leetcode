# Find the Duplicate Number

## Current approach

The current `solution.cpp` scans the array and stores values in a `std::set`. If a value is already present, it returns that value; otherwise, it inserts it and continues.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Seen as Ordered set
    Caller->>Solution: findDuplicate(nums)
    loop For each value x
        Solution->>Seen: search for x
        alt x is already present
            Seen-->>Solution: found
            Solution-->>Caller: x
        else x is new
            Seen-->>Solution: not found
            Solution->>Seen: insert x
        end
    end
```

## Complexity and requirement

- Current time: `O(n log n)` with `std::set`.
- Current extra space: `O(n)`.

This does **not** meet the problem's constant-extra-space requirement. Floyd's cycle detection treats each array value as the next index: use `nums[i]` as the successor of index `i`, find the cycle, then find its entry. That approach takes `O(n)` time and `O(1)` extra space without modifying the array.
