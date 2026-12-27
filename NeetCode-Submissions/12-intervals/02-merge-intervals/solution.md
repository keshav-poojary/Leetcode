# Merge Intervals

## Idea in simple words

Sort the intervals by their start time. Then scan from left to right. If the next interval starts before or at the end of the last result interval, merge them by extending that end. Otherwise, start a new result interval.

Intervals that touch at one endpoint are merged because the code checks `next start <= current end`.

## Steps

1. Sort intervals by start time.
2. Add the first interval to the result.
3. For each next interval:
   - If it overlaps the last result interval, extend the last end if needed.
   - Otherwise, append it as a new interval.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Intervals
    participant Result
    Caller->>Solution: merge(intervals)
    Solution->>Intervals: sort by start time
    Solution->>Result: add first interval
    loop For each remaining interval
        Solution->>Intervals: read next interval
        alt Next start <= last result end
            Solution->>Result: extend last end to the larger end
        else No overlap
            Solution->>Result: append interval
        end
    end
    Solution-->>Caller: merged intervals
```

## Complexity

- Time: `O(n log n)` for sorting.
- Space: `O(n)` for the result.

Sorting is done directly on the input vector, so its order is changed.
