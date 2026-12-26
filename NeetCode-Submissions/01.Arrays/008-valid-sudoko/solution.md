# Valid Sudoku

## Approach

Scan each of the 81 cells. Ignore empty cells (`.`). For each digit, build three membership keys: digit plus row, digit plus column, and digit plus 3-by-3 box coordinates. If any key was already recorded, that digit violates a Sudoku rule and the board is invalid. Otherwise, record all three keys.

The box coordinates are `(row / 3, column / 3)`. This checks validity only; it does not attempt to solve the puzzle.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Seen as Constraint-key set
    Caller->>Solution: isValidSudoku(board)
    loop For each cell (row, column)
        alt Cell is empty
            Solution->>Solution: continue
        else Cell contains digit d
            Solution->>Solution: form row, column, and box keys
            Solution->>Seen: check all three keys
            alt Any key already exists
                Seen-->>Solution: duplicate constraint
                Solution-->>Caller: false
            else No key exists
                Seen-->>Solution: all clear
                Solution->>Seen: insert all three keys
            end
        end
    end
    Solution-->>Caller: true
```

## Complexity

- Time: `O(1)` for a fixed 9-by-9 board (more generally `O(r * c)`).
- Space: `O(1)` for the fixed board size (more generally `O(r * c)`).
