# Meeting Rooms

## Idea in simple words

Sort meetings by their start time. If a meeting starts before the previous meeting ends, the two meetings overlap and one person cannot attend both. If every meeting starts at or after the previous end, all meetings can be attended.

## Steps

1. Sort meetings by start time.
2. Remember the end time of the first meeting.
3. Compare each next start with the end of the previous meeting.
4. Return false on an overlap; otherwise update the previous end.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Meetings
    Caller->>Solution: canAttend(meetings)
    Solution->>Meetings: sort by start time
    Solution->>Solution: remember first meeting end
    loop For each remaining meeting
        Solution->>Meetings: read next meeting
        alt Start is before previous end
            Solution-->>Caller: false
        else Start is at or after previous end
            Solution->>Solution: remember this meeting end
        end
    end
    Solution-->>Caller: true
```

## Complexity

- Time: `O(n log n)` for sorting.
- Space: `O(n)` for the temporary list of meeting pairs.

A meeting can start exactly when the previous one ends.
