# Sliding Window Maximum

## Approach

Keep a deque of array indices in decreasing order of their values. Before adding an index, remove smaller or equal values from the back because they cannot be the maximum while the new value remains in the window. Remove expired indices from the front. The value at the front is the maximum of the current window.

The source initializes the deque with the first `k` elements and then processes each remaining index, adding one maximum for each window.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Input array
    participant DQ as Decreasing deque of indices
    Caller->>Solution: maxSlidingWindow(nums, k)
    loop For each index in first window
        Solution->>DQ: remove back indices with value <= current value
        Solution->>DQ: append current index
    end
    Solution->>DQ: read front index
    DQ-->>Solution: index of first window maximum
    Solution->>Numbers: read value at maximum index
    Solution->>Solution: append first window maximum
    loop For each remaining index i
        Solution->>DQ: remove front indices outside current window
        Solution->>DQ: remove back indices with value <= nums[i]
        Solution->>DQ: append i
        Solution->>DQ: read front index
        DQ-->>Solution: index of current maximum
        Solution->>Numbers: read value at maximum index
        Solution->>Solution: append current maximum
    end
    Solution-->>Caller: maxima for all windows
```

## Complexity

- Time: `O(n)`, since each index is added and removed at most once.
- Extra space: `O(k)` for the deque, excluding the output.
