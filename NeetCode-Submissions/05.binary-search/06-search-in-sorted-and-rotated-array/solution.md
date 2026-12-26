# Search in Rotated Sorted Array

## Approach

At each binary-search step, at least one side of the midpoint is sorted. If the left side is sorted, check whether the target lies within its bounds; search that side if so, otherwise search the right side. If the right side is sorted, make the equivalent check there. The distinct-value constraint makes these comparisons unambiguous.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Rotated array
    Caller->>Solution: search(nums, target)
    Solution->>Solution: initialize low and high
    loop While low <= high
        Solution->>Solution: calculate midpoint
        Solution->>Numbers: read nums[low], nums[mid], nums[high]
        Numbers-->>Solution: boundary and midpoint values
        alt nums[mid] equals target
            Solution-->>Caller: mid
        else Left half is sorted and target is inside it
            Solution->>Solution: high = mid - 1
        else Left half is sorted and target is outside it
            Solution->>Solution: low = mid + 1
        else Right half is sorted and target is inside it
            Solution->>Solution: low = mid + 1
        else Right half is sorted and target is outside it
            Solution->>Solution: high = mid - 1
        end
    end
    Solution-->>Caller: -1
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
