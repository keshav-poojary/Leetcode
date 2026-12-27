# Surrounded Regions

## Idea

An `O` cannot be captured if it is connected to the grid boundary. Preserve all boundary-connected `O` cells, then convert every remaining `O` to `X`.

## Steps

1. Mark every `O` on the boundary as visited.
2. DFS or BFS from each boundary `O`.
3. Mark all boundary-connected `O` cells.
4. Scan the board.
5. Convert unvisited `O` cells to `X`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Board
    participant DFS
    Caller->>Board: find boundary O cells
    Caller->>DFS: visit boundary O
    loop Four directions
        DFS->>Board: visit connected O cells
    end
    Caller->>Board: scan every cell
    alt O is not visited
        Caller->>Board: change O to X
    end
```

## Complexity

- Time: `O(m * n)`
- Space: `O(m * n)` including the visited grid

