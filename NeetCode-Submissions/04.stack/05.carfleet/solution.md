# Car Fleet

## Approach

For each car, calculate its travel time to the target: `(target - position) / speed`. Sort cars by starting position from closest to the target to farthest. Scan in that order and keep the arrival times of fleets. A car behind the fleet ahead joins it if it arrives no later; if it would arrive later, it cannot catch up and forms a new fleet.

The implementation stores fleet arrival times in a stack. Each time is represented as `double` so comparisons preserve fractional travel times.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Cars as Position-time pairs
    participant Fleets as Fleet arrival-time stack
    Caller->>Solution: carFleet(target, position, speed)
    loop For each car
        Solution->>Solution: calculate time to target
        Solution->>Cars: store position and time
    end
    Solution->>Cars: sort by descending position
    loop For each car from front to back
        Solution->>Fleets: compare car arrival time to fleet ahead
        alt No fleet ahead or car arrives later
            Solution->>Fleets: push arrival time as a new fleet
        else Car arrives no later
            Solution->>Solution: merge into fleet ahead
        end
    end
    Solution->>Fleets: count fleet arrival times
    Fleets-->>Caller: number of fleets
```

## Complexity

- Time: `O(n log n)` for sorting.
- Space: `O(n)` for the position-time pairs and fleet stack.
