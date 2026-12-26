# Find Minimum in Rotated Sorted Array

## Approach

Maintain the current search interval and a running minimum. If the interval from `low` through `mid` is sorted, its smallest value is at `low`; record it and continue searching to the right for the rotation point. Otherwise, the minimum lies at `mid` or to its left; record `nums[mid]` and search the left side.

The input contains unique values, as required by this problem.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Rotated array
    Caller->>Solution: findMin(nums)
    Solution->>Solution: initialize low, high, and best minimum
    loop While low <= high
        Solution->>Solution: calculate midpoint
        Solution->>Numbers: compare nums[low] and nums[mid]
        Numbers-->>Solution: values
        alt Left half is sorted
            Solution->>Solution: update minimum with nums[low]
            Solution->>Solution: low = mid + 1
        else Minimum is in the left half
            Solution->>Solution: update minimum with nums[mid]
            Solution->>Solution: high = mid - 1
        end
    end
    Solution-->>Caller: minimum value
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
