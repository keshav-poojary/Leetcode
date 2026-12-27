# Word Search

## Idea in simple words

Try every board cell as the first letter. If it matches, search its up, right, down, and left neighbors for the next letter. Mark a cell as visited while the current path uses it so it cannot be reused. When a path fails, unmark the cell so another path can try it.

## Steps

1. Try each cell that matches the first letter.
2. Check that the current cell is in bounds, unused, and matches the expected letter.
3. If it is the last letter, the word has been found.
4. Mark the cell visited and search its four neighbors for the next letter.
5. Unmark the cell before returning, allowing other paths to use it.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Board
    participant Visited
    Caller->>Solution: exist(board, word)
    loop For each possible starting cell
        Solution->>Board: check for first letter
        alt Cell matches
            Solution->>Board: check bounds and expected letter
            Solution->>Visited: make sure cell is unused
            alt Cell is the last required letter
                Solution-->>Caller: true
            else More letters remain
                Solution->>Visited: mark cell used
                Solution->>Solution: search four neighboring cells
                Solution->>Visited: unmark cell when search returns
            end
        end
    end
    Solution-->>Caller: false if no path matched
```

## Complexity

Let `m` and `n` be the board dimensions and `L` the word length.

- Time: `O(m * n * 4^L)` as a simple upper bound for trying paths from every cell.
- Space: `O(m * n)` for the visited matrix, plus `O(L)` recursion depth.

The current helper receives `word` by value, which copies it during recursion. Passing it by constant reference would avoid those copies.
