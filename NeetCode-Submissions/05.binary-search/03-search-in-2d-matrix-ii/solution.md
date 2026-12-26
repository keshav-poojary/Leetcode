# Search a 2D Matrix II

## Approach

Start at the top-right cell. If its value is the target, return `true`. If it is too large, move left: every value below it in that column is at least as large, so that column cannot contain the target. If it is too small, move down: every value to its left in that row is no larger, so that row cannot contain the target. Stop when the search leaves the matrix.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Matrix
    Caller->>Solution: searchMatrix(matrix, target)
    Solution->>Solution: row = 0, column = last column
    loop While row and column are in bounds
        Solution->>Matrix: read matrix[row][column]
        Matrix-->>Solution: value
        alt value equals target
            Solution-->>Caller: true
        else value is greater than target
            Solution->>Solution: move one column left
        else value is less than target
            Solution->>Solution: move one row down
        end
    end
    Solution-->>Caller: false
```

## Complexity

- Time: `O(m + n)`; each move removes one row or column from consideration.
- Extra space: `O(1)`.
