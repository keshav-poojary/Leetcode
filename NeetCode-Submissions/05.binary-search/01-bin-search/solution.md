# Binary Search

## Approach

Keep an inclusive search interval `[low, high]` in the sorted array. Inspect its midpoint. If it equals the target, return its index. If it is too small, discard the left half; if it is too large, discard the right half. Return `-1` when the interval becomes empty.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Sorted array
    Caller->>Solution: search(nums, target)
    Solution->>Solution: low = 0, high = last index
    loop While low <= high
        Solution->>Solution: calculate midpoint
        Solution->>Numbers: read nums[mid]
        Numbers-->>Solution: midpoint value
        alt midpoint value equals target
            Solution-->>Caller: mid
        else midpoint value is greater than target
            Solution->>Solution: high = mid - 1
        else midpoint value is less than target
            Solution->>Solution: low = mid + 1
        end
    end
    Solution-->>Caller: -1
```

## Complexity

- Expected binary-search time: `O(log n)`.
- Extra space: `O(1)`.

## Current implementation caveat

The current `solution.cpp` increments or decrements the bound by one (`low++` / `high--`) instead of moving it past `mid`. It can still find a value, but it does not discard half the interval and can take `O(n)` time, so it does not meet the problem's required logarithmic runtime.
