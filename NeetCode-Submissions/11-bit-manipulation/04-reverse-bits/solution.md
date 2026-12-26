# Reverse Bits

## Idea in simple words

Read all 32 bits from the input, starting with its lowest bit. Place each bit into the result at the opposite end: the input's first bit becomes the result's last bit, and so on.

## Steps

1. Start the result at zero.
2. Repeat 32 times.
3. Read the input's lowest bit with `n & 1`.
4. If it is set, add the corresponding power of two to the result.
5. Shift the input right to prepare for the next bit.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Input as Input bits
    participant Result as Reversed bits
    Caller->>Solution: reverseBits(n)
    loop For bit positions 31 down to 0
        Solution->>Input: inspect lowest remaining bit
        Input-->>Solution: 0 or 1
        alt Bit is 1
            Solution->>Result: set corresponding reversed bit
        end
        Solution->>Input: shift input right by one
    end
    Solution-->>Caller: reversed 32-bit value
```

## Complexity

- Time: `O(32)`, which is constant time.
- Extra space: `O(1)`.

## Implementation note

The current code uses `pow(2, i)` and returns `int`. A reversed result can have its highest bit set, which may not fit in a signed `int`. A fixed-width unsigned 32-bit value with shifts and bitwise OR is safer and avoids floating-point arithmetic.
