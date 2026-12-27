# Subsets II

## Idea in simple words

The input can contain duplicate numbers, so different include/exclude choices can create the same subset. The current solution explores every choice, sorts each completed subset, and stores them in a set. The set removes duplicate subsets.

## Steps

1. For each input position, choose to include or exclude its value.
2. Save every completed subset.
3. Sort the values within each subset.
4. Insert the subsets into a set to keep only unique ones.
5. Copy the unique subsets into the result.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Search as Include/exclude search
    participant Subsets as Collected subsets
    participant Unique as Set of unique subsets
    Caller->>Search: subsetsWithDup(nums)
    loop For each input position
        Search->>Search: explore including the value
        Search->>Search: explore excluding the value
    end
    Search->>Subsets: save each completed subset
    loop For each collected subset
        Search->>Subsets: sort its values
        Search->>Unique: insert subset
    end
    Unique-->>Caller: unique subsets
```

## Complexity

- Time: `O(n^2 * 2^n)` in the worst case, including sorting each subset and comparing vectors during ordered-set insertion.
- Space: `O(n * 2^n)` for collected and unique subsets.

## Note

This implementation is easy to understand but generates duplicates before removing them. A common improvement is to sort the input first and skip equal values at the same recursion depth.
