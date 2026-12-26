# Rotate Image

## Idea in simple words

Rotate the square matrix clockwise in two steps:

1. Transpose it: swap values across the main diagonal.
2. Reverse every row.

For example, the transpose changes rows into columns; reversing those rows completes the clockwise rotation.

## Steps

1. For each cell below the diagonal, swap `matrix[i][j]` with `matrix[j][i]`.
2. Reverse each row from left to right.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Matrix
    Caller->>Solution: rotate(matrix)
    loop For each cell below main diagonal
        Solution->>Matrix: swap matrix[i][j] with matrix[j][i]
    end
    loop For each row
        Solution->>Matrix: reverse row values
    end
    Solution-->>Caller: matrix rotated in place
```

## Complexity

- Time: `O(n^2)`.
- Extra space: `O(1)`; the matrix is changed in place.
