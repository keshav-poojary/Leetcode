# Rotting Oranges

## Idea

Every rotten orange starts a multi-source BFS. All neighboring fresh oranges rot one minute later, so the queue level represents elapsed time.

## Steps

1. Scan the grid.
2. Add every initially rotten orange to the queue with time `0`.
3. Process all current rotten oranges.
4. Rot fresh neighbors and add them to the queue with `time + 1`.
5. Track the maximum time.
6. Scan again to find fresh oranges that were never reached.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Grid
    participant Queue
    Caller->>Queue: add every rotten orange
    loop Queue is not empty
        Queue-->>Caller: remove orange and time
        loop Four directions
            Caller->>Grid: check adjacent fresh orange
            Grid-->>Caller: unvisited fresh orange
            Caller->>Queue: add at time + 1
        end
    end
    Caller->>Grid: find unreachable fresh oranges
```

## Complexity

- Time: `O(m * n)`
- Space: `O(m * n)`

