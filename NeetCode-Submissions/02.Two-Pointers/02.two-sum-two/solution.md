# Two Sum II - Input Array Is Sorted

## Approach

Initialize one pointer at each end of the sorted array. If the values sum to the target, return their 1-indexed positions. If the sum is too large, move the right pointer left to reduce it. If the sum is too small, move the left pointer right to increase it. The sorted order ensures these moves discard only pairs that cannot be the answer.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Sorted array
    Caller->>Solution: twoSum(numbers, target)
    Solution->>Solution: left = 0, right = last index
    loop While left < right
        Solution->>Numbers: read numbers[left] and numbers[right]
        Numbers-->>Solution: left value and right value
        Solution->>Solution: calculate sum
        alt sum equals target
            Solution-->>Caller: [left + 1, right + 1]
        else sum is greater than target
            Solution->>Solution: decrement right
        else sum is less than target
            Solution->>Solution: increment left
        end
    end
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
