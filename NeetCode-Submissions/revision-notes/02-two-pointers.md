# Two Pointers

## Core invariant

The pointers represent candidates that cannot be skipped safely.

```cpp
int left = 0, right = n - 1;
while (left < right) {
    if (/* answer found */) {
        // process
    } else if (/* increase answer */) {
        left++;
    } else {
        right--;
    }
}
```

## When to use it

- Sorted array or string.
- Opposite-ended search.
- Pair/triple sum.
- Remove or reverse elements in-place.
- Container area or trapping water.

## Crucial points

- Three sum: sort first, skip duplicate left values and matched pairs.
- Container: move the pointer with the smaller height.
- Trapping rain: the answer is area from the smaller visible side.
- Pointers stop at valid values; update must preserve all required candidates.

**Common bug:** moving both pointers when only one side is responsible for an incorrect candidate.
