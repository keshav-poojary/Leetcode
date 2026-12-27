# Subsets

## Idea in simple words

For every number, make two choices: leave it out or include it. When all numbers have been considered, save the choices as one subset.

## Steps

1. Start at the first number with an empty subset.
2. Recursively explore the choice to exclude the current number.
3. Add the number and explore the choice to include it.
4. When there are no numbers left, add the current subset to the answer.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Search as Recursive search
    participant Answer
    Caller->>Search: subsets(nums, index 0, empty subset)
    alt All numbers have been considered
        Search->>Answer: save current subset
    else A number remains
        Search->>Search: explore without current number
        Search->>Search: explore with current number
    end
    Search-->>Caller: all subsets
```

## Complexity

- Time: `O(n * 2^n)` including copying each subset into the answer.
- Space: `O(n)` recursion depth, plus `O(n * 2^n)` for all returned subsets.
