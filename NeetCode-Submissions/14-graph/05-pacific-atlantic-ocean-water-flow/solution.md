# Pacific Atlantic Water Flow

## Idea

Instead of flowing outward from every cell, start from both oceans and reverse the search. A cell is reachable if rain can flow from it to an ocean.

Mark cells reachable from the Pacific and Atlantic by moving only to equal or higher heights.

## Steps

1. Create one reachable grid for each ocean.
2. Mark Pacific's top row and left column.
3. Mark Atlantic's bottom row and right column.
4. DFS from Pacific cells through neighbors with equal or greater height.
5. Repeat from Atlantic cells.
6. Return cells marked by both searches.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Pacific
    participant Atlantic
    participant Grid
    Caller->>Pacific: mark ocean boundary
    Caller->>Atlantic: mark ocean boundary
    Caller->>Grid: DFS from Pacific boundary
    Grid-->>Pacific: mark reachable nondecreasing cells
    Caller->>Grid: DFS from Atlantic boundary
    Grid-->>Atlantic: mark reachable nondecreasing cells
    Caller->>Caller: find intersection
```

## Complexity

- Time: `O(m * n)`
- Space: `O(m * n)`

