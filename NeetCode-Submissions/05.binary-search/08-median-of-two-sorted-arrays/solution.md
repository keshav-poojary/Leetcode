# Median of Two Sorted Arrays

## Current approach

The current `solution.cpp` copies both sorted arrays into a new vector, sorts the combined values, and selects the middle element (or averages the two middle elements when the length is even).

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Combined as Combined array
    Caller->>Solution: findMedianSortedArrays(nums1, nums2)
    loop For each value in nums1
        Solution->>Combined: append value
    end
    loop For each value in nums2
        Solution->>Combined: append value
    end
    Solution->>Combined: sort all values
    Solution->>Combined: read middle value(s)
    Combined-->>Solution: median value(s)
    Solution-->>Caller: median
```

## Complexity and requirement

- Current time: `O((m + n) log(m + n))`.
- Current extra space: `O(m + n)`.

This approach is correct for the stated constraints but does **not** meet the problem's required `O(log(m + n))` runtime. The standard optimized solution binary-searches a partition in the shorter array, choosing complementary cut positions in both arrays until the values on the left are no greater than the values on the right. It runs in `O(log(min(m, n)))` time with `O(1)` extra space.
