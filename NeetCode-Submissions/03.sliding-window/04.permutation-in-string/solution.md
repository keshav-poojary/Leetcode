# Permutation in String

## Approach

A substring is a permutation of `s1` exactly when it has the same character counts and the same length. Build a 26-entry frequency array for `s1` and for the first length-`s1` window of `s2`. Then slide that fixed-size window one position at a time: decrement the character leaving the window and increment the character entering it. If the frequency arrays match, `s2` contains a permutation.

This is the linear-time sliding-window approach for the problem's lowercase-English-letter constraint.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant S1 as Pattern frequencies
    participant S2 as Current window frequencies
    Caller->>Solution: checkInclusion(s1, s2)
    alt s1 is longer than s2
        Solution-->>Caller: false
    else A permutation could fit
        Solution->>S1: count characters in s1
        Solution->>S2: count first window of length s1
        Solution->>Solution: compare frequency counts
        alt Counts match
            Solution-->>Caller: true
        else Counts differ
            loop For each next window
                Solution->>S2: remove outgoing character count
                Solution->>S2: add incoming character count
                Solution->>Solution: compare frequency counts
                alt Counts match
                    Solution-->>Caller: true
                end
            end
            Solution-->>Caller: false
        end
    end
```

## Complexity

- Time: `O(|s1| + |s2|)` with fixed-size frequency arrays.
- Extra space: `O(1)` because the arrays have 26 entries.

## Current implementation caveat

The current `solution.cpp` contains two definitions of `class Solution`, so the file cannot be compiled as one translation unit. Its first version uses `i = i++` as the loop increment, which does not reliably advance the loop index. The second version rebuilds a frequency map for every candidate window instead of sliding it. Use a single `Solution` implementation with incremental window counts.
