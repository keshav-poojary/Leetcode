# Non-overlapping Intervals

## Idea in simple words

Sort intervals by their ending time. Keep the interval that ends earliest, because it leaves the most room for later intervals. If the next interval starts before the kept interval ends, they overlap, so remove the next interval. Otherwise, keep it and update the ending time.

Intervals that only touch are allowed, so a start equal to the previous end is not an overlap.

## Steps

1. Sort all intervals by end time.
2. Keep the first interval's end as the current end.
3. For each remaining interval:
   - If its start is less than the current end, count it as removed.
   - Otherwise, keep it and update the current end.
4. Return the number removed.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Intervals
    Caller->>Solution: eraseOverlapIntervals(intervals)
    Solution->>Intervals: sort by end time
    Solution->>Solution: keep first interval and remember its end
    loop For each remaining interval
        Solution->>Intervals: read next interval
        alt Start is before current kept end
            Solution->>Solution: count this interval as removed
        else Start is at or after current kept end
            Solution->>Solution: keep interval and update current end
        end
    end
    Solution-->>Caller: number of removals
```

## Complexity

- Time: `O(n log n)` for sorting.
- Space: `O(n)` for the temporary interval pairs.
