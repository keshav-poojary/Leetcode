# Max Area of Island

## Idea

Each island is a connected group of `1` cells. DFS through every unvisited land cell, count the cells in that island, and update the maximum area.

`currArea` starts at `1` for the current cell. Each recursive call returns the area of a connected branch, which is added to the parent's area.

## Steps

1. Create a visited grid.
2. Scan the grid for unvisited land.
3. Run DFS from that cell.
4. Count the current cell plus every reachable land cell.
5. Update the maximum area.
6. Return the maximum.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Grid
    participant DFS
    Caller->>Grid: scan for land
    Caller->>DFS: start with area 1
    loop Four directions
        DFS->>Grid: find adjacent land
        Grid-->>DFS: return child area
        DFS->>DFS: add child area
    end
    DFS-->>Caller: island area
    Caller->>Caller: update maximum
```

## Complexity

- Time: `O(m * n)`
- Space: `O(m * n)` in the worst case

