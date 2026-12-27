# Insert Interval

## Idea in simple words

The existing intervals are already sorted and do not overlap. Copy intervals that end before the new interval starts. Then combine every interval that overlaps the new one. Finally, copy the intervals that come after it.

The problem counts intervals that share an endpoint as overlapping, so the merge check uses `start <= new end`.

## Steps

1. Copy intervals whose end is before `newInterval` starts.
2. Expand the new interval to include every overlapping interval.
3. Add the merged interval to the result.
4. Copy all remaining intervals.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Intervals as Sorted intervals
    participant Result
    Caller->>Solution: insert(intervals, newInterval)
    loop Copy intervals ending before new start
        Solution->>Intervals: read next interval
        Intervals-->>Solution: interval
        Solution->>Result: append unchanged interval
    end
    loop Merge intervals starting no later than merged end
        Solution->>Intervals: read next interval
        Intervals-->>Solution: interval
        Solution->>Solution: expand merged start and end
    end
    Solution->>Result: append merged interval
    Solution->>Result: append all remaining intervals
    Solution-->>Caller: updated intervals
```

## Complexity

- Time: `O(n)`.
- Space: `O(n)` for the returned list.
