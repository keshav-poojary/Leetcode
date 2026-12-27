# Maximum Subarray

## Idea in simple words

Keep a running sum for the current subarray and the largest sum seen so far. If the running sum becomes negative, discard it: adding a negative sum to any later subarray would only make that subarray smaller.

The answer is updated before resetting the running sum, so an array containing only negative values still returns its largest element.

## Steps

1. Add the current number to the running sum.
2. Update the best sum.
3. If the running sum is negative, reset it to zero.
4. Continue through the array.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Input array
    Caller->>Solution: maxSubArray(nums)
    loop For each number
        Solution->>Numbers: read current number
        Numbers-->>Solution: value
        Solution->>Solution: add value to current sum
        Solution->>Solution: update best sum
        alt Current sum is negative
            Solution->>Solution: reset current sum to zero
        end
    end
    Solution-->>Caller: largest subarray sum
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
