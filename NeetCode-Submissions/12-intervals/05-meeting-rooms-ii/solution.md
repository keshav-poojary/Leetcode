# Meeting Rooms II

## Idea in simple words

Treat every meeting as two events: `+1` room needed when it starts and `-1` room freed when it ends. Sort events by time, keep a running number of rooms in use, and remember the largest number reached.

The code stores events in an ordered map, so events at the same time are combined. This allows one meeting to use a room as another meeting ends at that same time.

## Steps

1. Add `+1` at every meeting start.
2. Add `-1` at every meeting end.
3. Visit the event times in order and update the number of active meetings.
4. Return the largest active count.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Events as Time-to-room-change map
    Caller->>Solution: minMeetingRooms(start, end)
    loop For each meeting
        Solution->>Events: add +1 at its start time
        Solution->>Events: add -1 at its end time
    end
    loop For each event time in order
        Solution->>Events: read room-count change
        Events-->>Solution: change
        Solution->>Solution: update active rooms
        Solution->>Solution: update maximum rooms used
    end
    Solution-->>Caller: minimum rooms required
```

## Complexity

- Time: `O(n log n)` for ordered-map event updates and traversal.
- Space: `O(n)` for the event map.
