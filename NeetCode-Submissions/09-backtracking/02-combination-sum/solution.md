# Combination Sum

## Idea in simple words

At each candidate, either use it or skip it. If you use it, stay on the same candidate because it may be used again. If you skip it, move to the next candidate. Save a combination once its remaining target reaches zero.

Candidates are positive, so choosing one reduces the remaining target and eventually ends that branch.

## Steps

1. If the remaining target is zero, save the current combination.
2. If all candidates have been considered, stop this branch.
3. If the current candidate fits, include it and search again at the same index.
4. Backtrack, then search without that candidate by moving to the next index.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Search as Recursive search
    participant Answer
    Caller->>Search: combinationSum(candidates, target)
    alt Remaining target is zero
        Search->>Answer: save current combination
    else No candidates remain
        Search-->>Caller: return from this branch
    else Candidate remains
        alt Candidate is no larger than remaining target
            Search->>Search: include candidate and recurse at same index
            Search->>Search: remove candidate when returning
        end
        Search->>Search: skip candidate and recurse at next index
    end
    Search-->>Caller: all valid combinations
```

## Complexity

The number of valid combinations can grow exponentially with the target, so runtime depends on how many candidate choices and results there are. The recursion depth is at most `target / smallest candidate`.

Space is used for the current combination, recursion, and returned combinations.
