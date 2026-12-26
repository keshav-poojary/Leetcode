# Number of 1 Bits

## Idea in simple words

The last binary digit tells us whether the number is odd or even. Use `n & 1` to check that bit, count it if it is `1`, then shift `n` right to examine the next bit.

## Steps

1. Start the count at zero.
2. Check the last bit with `n & 1`.
3. Add one to the count when that bit is set.
4. Shift right by one bit and repeat until no bits remain.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Bits as Number bits
    Caller->>Solution: hammingWeight(n)
    loop While n is not zero
        Solution->>Bits: check lowest bit with n & 1
        Bits-->>Solution: 0 or 1
        Solution->>Solution: add bit to count
        Solution->>Bits: shift n right by one
    end
    Solution-->>Caller: count of set bits
```

## Complexity

- Time: `O(log n)` for positive `n` (at most 31 checks for the stated input range).
- Extra space: `O(1)`.
