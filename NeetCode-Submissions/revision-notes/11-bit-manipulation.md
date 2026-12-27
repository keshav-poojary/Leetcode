# Bit Manipulation

## Essential operations

```cpp
x & 1             // check least-significant bit
x >> 1            // divide by 2
x << 1            // multiply by 2
x & (x - 1)       // remove lowest set bit
x & -x            // isolate lowest set bit
1 << i            // ith bit
```

## Recognition

- Count set bits.
- Missing number.
- Duplicate detection.
- Sum without `+`.
- Reverse bits.
- Generate subsets with masks.

## Crucial identities

```text
x ^ x = 0
x ^ 0 = x
```

## Critical points

- `x & (x - 1) == 0` means exactly a power of two.
- Addition without `+` uses XOR for sum and AND shift for carry.
- Mask size should use `1u << i` for unsigned operations.
- Negative integer right shift is implementation-dependent in C++.
- Missing number can use XOR over `0..n`.
