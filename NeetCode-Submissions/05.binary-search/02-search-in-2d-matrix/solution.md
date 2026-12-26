# Search a 2D Matrix

## Approach

Because each row follows the previous row in sorted order, treat the matrix as one sorted array of `rows * columns` elements. Binary-search a virtual index `mid`. Convert that index to a matrix coordinate with:

- `row = mid / columns`
- `column = mid % columns`

Compare that value with the target and discard the appropriate half of the virtual array.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Matrix
    Caller->>Solution: searchMatrix(matrix, target)
    Solution->>Solution: start = 0, end = rows * columns - 1
    loop While start <= end
        Solution->>Solution: mid = midpoint(start, end)
        Solution->>Solution: row = mid / columns, column = mid % columns
        Solution->>Matrix: read matrix[row][column]
        Matrix-->>Solution: value
        alt value equals target
            Solution-->>Caller: true
        else value is greater than target
            Solution->>Solution: end = mid - 1
        else value is less than target
            Solution->>Solution: start = mid + 1
        end
    end
    Solution-->>Caller: false
```

## Complexity

- Time: `O(log(m * n))`.
- Extra space: `O(1)`.
