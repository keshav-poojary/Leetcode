# Spiral Matrix

## Idea in simple words

Keep four boundaries around the part of the matrix that has not been visited yet: top row, bottom row, left column, and right column. Read around the outside edge, move the boundaries inward, and repeat until every cell has been added.

The solution also checks the number of collected values before each direction. This prevents adding a cell twice when the remaining area is a single row or column.

## Steps

1. Read the top row from left to right; move the top boundary down.
2. Read the right column from top to bottom; move the right boundary left.
3. Read the bottom row from right to left; move the bottom boundary up.
4. Read the left column from bottom to top; move the left boundary right.
5. Repeat while cells remain.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Matrix
    participant Answer
    Caller->>Solution: spiralOrder(matrix)
    loop While unvisited cells remain
        Solution->>Matrix: read top row left to right
        Matrix-->>Answer: append values
        Solution->>Solution: move top boundary inward
        Solution->>Matrix: read right column top to bottom
        Matrix-->>Answer: append remaining values
        Solution->>Solution: move right boundary inward
        Solution->>Matrix: read bottom row right to left if needed
        Matrix-->>Answer: append remaining values
        Solution->>Solution: move bottom boundary inward
        Solution->>Matrix: read left column bottom to top if needed
        Matrix-->>Answer: append remaining values
        Solution->>Solution: move left boundary inward
    end
    Solution-->>Caller: spiral-order values
```

## Complexity

- Time: `O(m * n)`, visiting each cell once.
- Space: `O(m * n)` for the returned answer.
