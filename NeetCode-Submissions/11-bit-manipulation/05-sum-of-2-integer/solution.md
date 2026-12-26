# Sum of Two Integers

## Idea in simple words

XOR adds each bit without carrying. AND finds the bit positions where both numbers have a `1`; shifting that result left gives the carry positions. Repeat the two operations until there is no carry left.

## Steps

1. Find the carry with `(a & b) << 1`.
2. Add the current bits without carry using `a ^ b`.
3. Use that result as the new `a` and the carry as the new `b`.
4. Stop when `b` is zero; `a` is then the sum.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    Caller->>Solution: getSum(a, b)
    loop While b (carry) is not zero
        Solution->>Solution: carry = (a & b) << 1
        Solution->>Solution: a = a ^ b
        Solution->>Solution: b = carry
    end
    Solution-->>Caller: a
```

## Complexity

- Time: `O(1)` for fixed-width integers; at most a fixed number of bit positions are processed.
- Extra space: `O(1)`.
