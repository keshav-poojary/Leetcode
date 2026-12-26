# Counting Bits

## Idea in simple words

Create an answer for every number from `0` to `n`. For each number, count its `1` bits using the same bit-by-bit method as “Number of 1 Bits.”

## Steps

1. Start an empty answer array.
2. For each number `i` from `0` through `n`, count its set bits.
3. Append that count to the answer.
4. Return the array.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Counter as Bit counter
    Caller->>Solution: countBits(n)
    loop For each i from 0 through n
        Solution->>Counter: count set bits in i
        loop While i has bits to check
            Counter->>Counter: inspect lowest bit and shift right
        end
        Counter-->>Solution: number of set bits
        Solution->>Solution: append count
    end
    Solution-->>Caller: answer array
```

## Complexity

- Time: `O(n log n)` for the current implementation, because it counts the bits of every number separately.
- Space: `O(n)` for the returned array.

## Faster idea

The problem's `O(n)` follow-up can be solved with `ans[i] = ans[i / 2] + (i % 2)`. The number `i / 2` is `i` shifted right once; the extra bit is `1` only when `i` is odd.
