# Find Minimum in Rotated Sorted Array II

## Problem interpretation

This folder has a `solution.cpp` but no `problem.md`. Its `findMin` implementation handles duplicate values, so this document describes the common “Find Minimum in Rotated Sorted Array II” variant, where duplicates are allowed.

## Approach

Keep a search interval and a running minimum. When the left, middle, and right values are equal, their ordering does not reveal which side contains the rotation point, so record the endpoint value and trim both ends by one. Otherwise, use the relative order of the endpoints and midpoint to identify a sorted portion or the side containing the minimum, record a candidate, and narrow the interval.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Rotated array with duplicates
    Caller->>Solution: findMin(nums)
    Solution->>Solution: initialize low, high, and best minimum
    loop While low <= high
        Solution->>Numbers: read values at low, mid, and high
        Numbers-->>Solution: endpoint and midpoint values
        alt All three values are equal
            Solution->>Solution: record endpoint candidate
            Solution->>Solution: increment low and decrement high
        else Current interval is sorted
            Solution->>Solution: record low candidate and narrow interval
        else Rotation point is to the right
            Solution->>Solution: record low candidate and move low right
        else Rotation point is to the left
            Solution->>Solution: record midpoint candidate and move high left
        end
    end
    Solution-->>Caller: minimum value
```

## Complexity

- Average time: `O(log n)`.
- Worst-case time: `O(n)` when duplicates prevent the search from discarding half the interval.
- Extra space: `O(1)`.
