# Missing Number

## Idea in simple words

The array should contain every number from `0` to `n`, except one. Find the sum of that complete range, subtract the sum of the values that are present, and the difference is the missing number.

## Steps

1. Calculate `0 + 1 + ... + n`.
2. Calculate the sum of all array values.
3. Subtract the array sum from the expected sum.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Input array
    Caller->>Solution: missingNumber(nums)
    loop For each value from 0 through n
        Solution->>Solution: add value to expected sum
    end
    loop For each array element
        Solution->>Numbers: read value
        Numbers-->>Solution: value
        Solution->>Solution: add value to actual sum
    end
    Solution->>Solution: expected sum - actual sum
    Solution-->>Caller: missing number
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.

The constraints keep the expected sum within the range of a 32-bit signed integer.
