# Number of Islands

## Idea

Treat every `1` as land and every `0` as water. Scan the grid once. Each unvisited land cell belongs to a new island, and DFS marks the complete connected island as visited.

## Steps

1. Create a visited grid.
2. Scan every row and column.
3. When an unvisited land cell is found, increment the island count.
4. Use DFS in four directions to mark every connected land cell.
5. Return the count.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Grid
    participant DFS
    Caller->>Grid: scan all cells
    alt Unvisited land found
        Caller->>Caller: increment island count
        Caller->>DFS: visit connected land
        loop Four directions
            DFS->>Grid: visit unvisited adjacent land
        end
    end
    Caller-->>Grid: return island count
```

## Complexity

- Time: `O(m * n)`
- Space: `O(m * n)` in the worst case

