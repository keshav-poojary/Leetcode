# Binary Search

## Lower-bound template

```cpp
int left = 0, right = n - 1;
while (left <= right) {
    int mid = left + (right - left) / 2;
    if (/* mid is answer */) {
        right = mid - 1;
    } else {
        left = mid + 1;
    }
}
```

Use `right = n` and `left < right` for first valid position.

## Binary search on the answer

Use when the predicate is monotonic:

```text
too small -> false false false true true true -> too large
```

Examples:

- Minimum eating speed.
- Minimum capacity.
- Koko eating bananas.
- Maximum valid distance or load.

## Crucial points

- Binary search is not only for sorted arrays.
- Search the answer range, not the input order.
- Use `long long` for sums, capacities, and distances.
- Always ensure `mid` is safely computed.
- Sorted rotations require checking which half is ordered.

**Common bugs:**

- Returning `mid` instead of the first/last valid boundary.
- Infinite loops with incorrect `left = mid` or `right = mid`.
- Forgetting to check duplicates in rotated arrays.
