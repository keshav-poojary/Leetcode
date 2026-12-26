# Set Matrix Zeroes

## Idea in simple words

First remember which rows and columns contain a zero. Only after that first scan, go through the matrix again and set a cell to zero if its row or column was marked.

The separate markers matter: changing cells during the first scan could create new zeros and incorrectly mark extra rows or columns.

## Steps

1. Create one marker for each row and each column.
2. Scan the matrix and mark the row and column of every original zero.
3. Scan the matrix again.
4. Set a cell to zero when its row marker or column marker is set.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Matrix
    participant Markers as Row and column markers
    Caller->>Solution: setZeroes(matrix)
    loop First scan over every cell
        Solution->>Matrix: check cell value
        alt Cell is zero
            Solution->>Markers: mark its row and column
        end
    end
    loop Second scan over every cell
        Solution->>Markers: check row and column marks
        alt Row or column is marked
            Solution->>Matrix: set cell to zero
        end
    end
    Solution-->>Caller: updated matrix
```

## Complexity

- Time: `O(m * n)`.
- Extra space: `O(m + n)` for the row and column markers.

## Note

This solution is in place but does not use constant extra space. The follow-up can be solved by using the first row and first column of the matrix as the markers.
