# Permutations

## Idea in simple words

A permutation is an ordering of every input number. Build one position at a time, choosing any number that has not been used yet. When all numbers are chosen, save that ordering.

## Steps

1. Start with an empty ordering and mark every number unused.
2. Try each unused number at the next position.
3. Mark it used and recursively fill the remaining positions.
4. When returning, remove it from the ordering and mark it unused again.
5. Save an ordering when it contains every number.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Search as Recursive search
    participant Used as Used-number flags
    participant Answer
    Caller->>Search: permute(nums)
    loop For each unused number
        Search->>Used: mark number used
        Search->>Search: add number and fill next position
        alt Ordering contains all numbers
            Search->>Answer: save permutation
        end
        Search->>Search: remove number from current ordering
        Search->>Used: mark number unused
    end
    Search-->>Caller: all permutations
```

## Complexity

- Time: `O(n * n!)`, because there are `n!` permutations and each saved result has `n` values.
- Extra space: `O(n)` for the current ordering, used flags, and recursion, not counting the returned results.
