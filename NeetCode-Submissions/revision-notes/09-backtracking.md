# Backtracking

## Template

```cpp
void dfs(state, index) {
    if (/* complete */) {
        answer.push_back(state);
        return;
    }

    for (choice : choices) {
        if (/* choice is invalid */) continue;
        state.push(choice);
        dfs(nextState, nextIndex);
        state.pop();
    }
}
```

## Recognize

- Generate subsets.
- Generate combinations.
- Generate permutations.
- Choose candidates with reuse or no reuse.
- Fill a grid/board/parentheses.

## Uniqueness rules

| Type | Rule |
|---|---|
| Subsets | Include/exclude or start index |
| Combinations | Fixed `start` index |
| Permutations | Use `used` boolean |
| Duplicates | Sort and skip consecutive unused duplicates |

## Crucial points

- Include the index in the call for combinations.
- Use a `used` array for permutations.
- Undo every state change before the next choice.
- Combination sum: reuse by keeping the same index.
- Word search: mark and restore the visited board cell.

**Common bug:** adding a valid answer in the wrong branch, not at the base case.
