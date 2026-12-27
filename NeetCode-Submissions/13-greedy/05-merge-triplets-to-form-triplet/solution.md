# Merge Triplets to Form Target Triplet

## Idea in simple words

Ignore any triplet with a value greater than the target in any position. Since merging uses the maximum value in each position, that oversized value could never be reduced to the target.

Among the remaining triplets, check whether we can find the target's first, second, and third values. They may come from different triplets; merging takes the maximum in each position.

## Steps

1. Start three flags as false, one for each target position.
2. For each triplet, skip it if any value is greater than the matching target value.
3. For a usable triplet, mark each position that exactly matches the target.
4. Return true only if all three flags are true.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Triplets
    participant Flags as Target-position flags
    Caller->>Solution: mergeTriplets(triplets, target)
    loop For each triplet
        Solution->>Triplets: read triplet
        alt Any value exceeds matching target value
            Solution->>Solution: ignore triplet
        else Triplet can contribute
            Solution->>Flags: mark positions equal to target
        end
    end
    Solution->>Flags: check all three positions
    Flags-->>Solution: complete or incomplete
    Solution-->>Caller: true only if all positions were found
```

## Complexity

- Time: `O(n)`, since every triplet has exactly three values.
- Extra space: `O(1)`.
